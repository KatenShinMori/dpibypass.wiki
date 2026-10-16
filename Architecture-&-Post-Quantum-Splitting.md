[← Wiki Home](Home) • [Zero-DNS, DoH & Hosts Sync →](Zero-DNS-DoH-&-Hosts-Sync) | [🇹🇷 Türkçe Sürüm](Mimari-ve-Post-Quantum-Bolme)

# Architecture & Post-Quantum Splitting Deep Dive

This document provides an in-depth technical analysis of the packet-level evasion mechanisms implemented in `dpibypass`, focusing on the pure Go kernel harness, Windows Large Send Offload (LSO) buffer mechanics, Post-Quantum TLS 1.3 multi-packet fragmentation, out-of-order segmentation, and middlebox state poisoning.

---

## 1. Pure Go WinDivert ABI Harness (Zero CGO)

Many Windows packet-capture applications rely on C/C++ or CGO bindings to interface with `WinDivert.dll`. `dpibypass` avoids CGO completely, utilizing Go standard library `syscall` mechanics and strictly aligned Windows x64 ABI structures.

### Why Zero CGO Matters
* **No MinGW/GCC Toolchain Dependency:** The entire binary compiles using standard `go build`, guaranteeing reproducible builds and minimal binary size (~8 MB).
* **Direct Goroutine Integration:** Packet interception loops run within Go's native runtime, allowing efficient concurrency, atomic metric collection, and structured cancellation via Go `context.Context`.
* **Zero Runtime Overhead:** Syscalls invoke WinDivert's entry points (`WinDivertOpen`, `WinDivertRecv`, `WinDivertSend`, `WinDivertClose`, `WinDivertSetParam`) directly via `syscall.LazyProc` (`internal/divert/divert_windows.go`).

### WinDivert Interception Architecture
The kernel driver `WinDivert64.sys` installs a Windows Filtering Platform (WFP) callout. In `internal/divert/types_windows.go`, the production filter string is defined:

```go
FilterOutboundProduction = "outbound and !impostor and !loopback and ((ip and tcp and (ip.DstAddr == 195.175.254.2 or ((ip.DstAddr != 1.1.1.1 and ip.DstAddr != 1.0.0.1 and ip.DstAddr != 8.8.8.8 and ip.DstAddr != 8.8.4.4) and (tcp.DstPort == 80 or tcp.DstPort == 443) and tcp.PayloadLength > 0))) or (ipv6 and tcp and (tcp.DstPort == 80 or tcp.DstPort == 443) and (tcp.Syn or tcp.PayloadLength > 0)) or (udp and udp.DstPort == 443))"
```

### 64 KiB LSO / TSO Buffer Management
Modern network interface cards (NICs) utilize **Large Send Offload (LSO)** or **TCP Segmentation Offload (TSO)**. The Windows TCP stack does not fragment outbound data into MTU-sized packets immediately; instead, it hands packet bursts up to **65,535 bytes** (64 KiB) directly down to the WFP layer before the NIC hardware performs segmentation.

If a capture harness allocates only standard 1500-byte MTU buffers, `WinDivertRecv` fails with `ERROR_INSUFFICIENT_BUFFER` (Windows error code `0x7A`), causing packet drops and connection hangs.

`dpibypass` resolves this by allocating **65,535-byte receive buffers** per processing goroutine:
```go
const MaxPacketSize = 65535

buffer := make([]byte, MaxPacketSize)
recvLen, err := divert.Recv(handle, buffer, &addr)
```
When an LSO packet contains a TLS ClientHello, `dpibypass` processes and subsegments it cleanly into bounded units before injecting it back onto the wire.

---

## 2. The Post-Quantum TLS 1.3 Challenge (`X25519MLKEM768`)

### The Handshake Size Explosion
Modern web browsers and Chromium-based Electron applications (including the Discord desktop client) enable hybrid post-quantum key exchange algorithms by default—most notably **`X25519MLKEM768`** (combining classical X25519 with Module Lattice-based ML-KEM-768 / Kyber).

```text
Classical TLS 1.3 ClientHello (X25519 only):
+--------------------------------------------------------+
| TLS Record Header (5B) | Handshake (approx. 512 bytes) |  <= Total: ~517 bytes
+--------------------------------------------------------+
Fits cleanly inside a single TCP segment (MTU 1500).

Post-Quantum TLS 1.3 ClientHello (X25519MLKEM768):
+------------------------------------------------------------------------------------+
| TLS Record (5B) | Extensions + Kyber Key Share (1,184B) | Handshake: ~1,900+ bytes |
+------------------------------------------------------------------------------------+
EXCEEDS standard Ethernet MSS (1460 bytes)!
```

### Pre-Segmentation into Packet 1 and Packet 2
Because the ClientHello payload exceeds the Maximum Segment Size (MSS ~1460 bytes), the Windows TCP stack segments the single TLS record into **two sequential TCP packets** before transmitting them onto the wire:

* **Packet 1 (~1440 bytes):** Contains the 5-byte TLS Record Header (`0x16 0x03 0x01/0x03`), Handshake Header (`0x01` ClientHello), Session ID, Cipher Suites, and the beginning of the TLS Extensions block (including the bulky post-quantum key share).
* **Packet 2 (~400–600 bytes):** Contains the remainder of the TLS Extensions block.

### The Extension Permutation Trap
Under RFC 8446 and Chromium's TLS fingerprint randomization, extension ordering is shuffled. Frequently, the **`server_name` (SNI)** extension lands at the **end** of the Extensions list—which places the plain-text domain name (e.g., `discord.com`) entirely inside **Packet 2**.

```text
Packet 1: [IP/TCP Headers] [0x16 0x03 0x01 ... KeyShare (ML-KEM-768) ...] (NO SNI!)
Packet 2: [IP/TCP Headers] [... ServerName Extension: "discord.com" ...] (RAW PAYLOAD - NO TLS HEADER!)
```

### Why Naive DPI Bypasses Fail
Traditional DPI bypass tools inspect only packets that begin with the TLS Handshake signature (`0x16 0x03 0x01`). When inspecting Packet 2, naive tools see only arbitrary payload bytes without a TLS record prefix, classify it as "bulk data," and let it pass through unsegmented.

The ISP middlebox reassembles the two TCP segments in its state table, extracts the unsegmented SNI from Packet 2, and immediately injects an ISP RST or drops the flow!

---

## 3. TCP Sequence Continuation Tracking (`pqPacketTracker`)

To defeat this, `dpibypass` implements stateful TCP sequence continuation tracking in `internal/divert/harness.go`.

### Sequence Continuation Flow

```text
       Windows TCP Stack                          dpibypass Harness                      ISP Middlebox
              |                                           |                                    |
(Packet 1)    |--- TCP [Seq: 1000, Len: 1440] ----------->|                                    |
              |    TLS Handshake Declared: 1920B          |                                    |
              |    1920 > 1440 -> Multi-Packet Detected!   |                                    |
              |    Record: NextSeq = 1000 + 1440 = 2440   |                                    |
              |    pqTracker.Record(flow, 2440)           |                                    |
              |                                           |--- Fake Pkt (TTL 4) -------------->| (Middlebox poisoned)
              |                                           |--- Packet 1 (Pass-through) ------->|
              |                                           |                                    |
(Packet 2)    |--- TCP [Seq: 2440, Len: 480] ------------>|                                    |
              |    MatchAndRemove(flow, 2440) == TRUE     |                                    |
              |    tlsparse.FindContinuationSNI(payload)  |                                    |
              |    Found SNI: "discord.com"               |                                    |
              |    Split at 'sni-mid'                     |                                    |
              |                                           |--- Fake Pkt 2 (TTL 4) ------------>|
              |                                           |--- Segment 2B (Out-of-order) ----->| (Middlebox desynced)
              |                                           |--- Segment 2A -------------------->|
```

### The Tracker Implementation
When Packet 1 is intercepted:
```go
declaredRecLen := 5 + int(binary.BigEndian.Uint16(payload[3:5]))
if declaredRecLen > len(payload) && h.pqTracker != nil {
    if flowKey, ok := ExtractIPv4TCPFlowKey(packet); ok {
        nextSeq := flowKey.SeqNum + uint32(len(payload))
        h.pqTracker.Record(flowKey.SrcIP, flowKey.DstIP, flowKey.SrcPort, flowKey.DstPort, nextSeq)
    }
}
```

When subsequent packets arrive on destination port 443, the harness checks before the fast-path inspector:
```go
if dstPort == 443 && h.pqTracker.MatchAndRemove(srcIP, dstIP, srcPort, dstPort, seqNum) {
    return h.handlePacket2Fragmentation(packet, addr, ihl+tcpDataOffset, sender)
}
```
If the 4-tuple and `SeqNum` match `nextSeq`, `dpibypass` routes the packet directly to `handlePacket2Fragmentation`, guaranteeing that Packet 2 receives desynchronization and splitting.

---

## 4. `sni-mid` Out-of-Order Segmentation

Once the packet containing the SNI (whether Packet 1 or Packet 2) is intercepted, `dpibypass` parses the exact offset of the SNI hostname using `internal/tlsparse`.

### Continuation SNI Parsing
`tlsparse.FindContinuationSNI(payload)` scans the continuation segment for the TLS Extension type `0x0000` (Server Name Indication). When located, it determines the midpoint of the hostname string:

```text
Hostname:   "d  i  s  c  o  r  d  .  c  o  m"
Offset:     [0][1][2][3][4][5][6][7][8][9][10]
Split Point:             ^ (sni-mid split here)
Segment 1:  ... "disco"
Segment 2:  "rd.com" ...
```

### Out-of-Order Injection
`packetlab.SplitIPv4TCPPacket(packet, splitOffset)` splits the original IP packet into two valid TCP segments, adjusting IP Total Length, TCP Sequence Numbers, and recomputing RFC 791 and RFC 793 checksums.

The harness transmits **Segment 2 BEFORE Segment 1**:
1. **Send Segment 2** (higher TCP sequence number containing `"rd.com"`).
2. *(Optional inter-packet delay: 1–2 ms)*.
3. **Send Segment 1** (lower TCP sequence number containing `"disco"`).

### Why Out-of-Order Segmentation Bypasses DPI
* **No Linear Stream Extraction:** DPI middleboxes operate under strict wire-rate throughput constraints (often handling 100+ Gbps per rack). They cannot allocate infinite reassembly buffers for every flow.
* **Failure to Match Signatures:** When Segment 2 arrives first, the middlebox inspects the payload, fails to match any valid TLS ClientHello header or full domain name, and skips deep inspection.
* **Destination Host Reassembly:** The real destination server (e.g. Cloudflare edge terminating Discord) maintains standard TCP stream reassembly buffers conforming to RFC 793, holding Segment 2 in its receive queue until Segment 1 arrives, then reassembling the complete stream seamlessly.

---

## 5. MTU Clamping (`MaxSegmentPayload = 1400`)

When splitting or modifying TCP packets, the resulting fragments must not exceed the path MTU. Standard Ethernet MTU is 1500 bytes, but PPPoE connections (common in Turkey across Türk Telekom and Turkcell Superonline) introduce an 8-byte PPPoE header, reducing MTU to 1492. Tunnel interfaces (WireGuard/VPNs) reduce MTU further (1420–1440 bytes).

If a segment exceeds the path MTU with the Don't Fragment (DF) bit set, the router drops the packet and emits an ICMP Destination Unreachable / Fragmentation Needed message.

To prevent fragmentation drops, `dpibypass` enforces strict MTU bounds:
```go
const MaxSegmentPayload = 1400

seg2List, _ := packetlab.SubsegmentIPv4TCPPacket(seg2, packetlab.MaxSegmentPayload)
seg1List, _ := packetlab.SubsegmentIPv4TCPPacket(seg1, packetlab.MaxSegmentPayload)
```
Any segment whose payload exceeds 1400 bytes is automatically subsegmented into multiple compliant TCP segments before transmission.

---

## 6. Low-TTL Middlebox Desync (Fake Packet Poisoning)

For ISP middleboxes equipped with stateful reassembly buffers that can reconstruct out-of-order packets, `dpibypass` combines segmentation with **Low-TTL Fake Packet Poisoning**.

```text
Client                              ISP Middlebox (Hop 4)                      Server (Hop 12)
  |                                          |                                        |
  |--- Fake ClientHello (TTL=4) ------------>| [Poison State Table]                   |
  |    (SNI: "www.example.com")              |                                        |
  |                                          X (TTL drops to 0 -> Packet DROPPED!)    |
  |                                                                                   |
  |--- Real Segment 2 (TTL=64, Seq 1050) --->| [Ignored as retransmit/garbage] ------>|
  |--- Real Segment 1 (TTL=64, Seq 1000) --->| [Ignored] ---------------------------->|
  |                                                                                   |
  |                                                               [Reassembles Stream]|
  |                                                               [TLS 1.3 Established]
```

### Fake Packet Synthesis Details
Using `packetlab.SynthesizeFakeIPv4TCPPacket`:
1. **Identical 4-Tuple:** Uses the exact Source IP, Destination IP, Source Port, and Destination Port of the real connection.
2. **Identical TCP Sequence Number:** Uses the exact sequence number of the real segment being desynchronized.
3. **Benign Payload:** Injects a synthesized TLS ClientHello with a harmless SNI (e.g., `www.example.com`).
4. **Low Hop Count (TTL):** Sets the IPv4 TTL field to a small number (typically `3` or `4`).

The fake packet reaches the ISP middlebox located at hop 3 or 4, satisfies its inspection engine with a harmless domain, and then expires (TTL=0) at the next intermediate router before ever reaching the real destination server. When the real segments arrive with valid TTL (64), the server completes the handshake cleanly.

### Evasion Profiles
* **`ttl`:** Low-TTL fake packet injection followed by out-of-order real segments.
* **`wrong-chksum`:** Fake packet generated with an invalid RFC 793 TCP checksum. Middleboxes that do not verify checksums accept the fake packet; the destination OS drops it on arrival.
* **`both`:** Combines low-TTL with a bad checksum for multi-layered evasion.
* **`multi-ttl`:** Injects two consecutive fake packets at different TTLs (e.g. TTL 4 and TTL 3) to protect against Equal-Cost Multi-Path (ECMP) route shifts.

---

[← Wiki Home](Home) • [Zero-DNS, DoH & Hosts Sync →](Zero-DNS-DoH-&-Hosts-Sync) | [🇹🇷 Türkçe Sürüm](Mimari-ve-Post-Quantum-Bolme)


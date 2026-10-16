# Zero-DNS, DoH & Windows Hosts Sync Deep Dive

This document details how `dpibypass` neutralizes DNS tampering, prevents ISP sinkhole hijacking, integrates with the Windows Filtering Platform (WFP) alongside third-party antivirus software, and maintains clean domain resolution for restricted services.

---

## 1. The DNS Tampering Landscape in Turkey

In Turkey, ISP-level restrictions for domains such as Discord and Roblox rely heavily on a combination of **transparent UDP port 53 interception** and **DNS sinkhole injection**.

```text
Standard DNS Query:
[Client] --- UDP:53 "discord.com" ---> [ISP Gateway] (Hijacks Query) ---> [ISP Sinkhole Server]
                                                                                |
[Client] <--- Injected Response: 195.175.254.2 (Türk Telekom / BTK Sinkhole) ---+
```

### The Problem: Chromium HostCache Poisoning
Modern desktop applications—including the Discord desktop client (built on Electron/Chromium)—maintain an internal, in-memory **HostCache**. 

If Discord launches while the system DNS resolver is poisoned:
1. Discord queries `updates.discord.com` and receives `195.175.254.2`.
2. The IP address is stored in Chromium's internal HostCache.
3. Even if a VPN or DPI bypass is started *afterwards*, Discord continues attempting to connect to `195.175.254.2` until the application process is completely killed.
4. The client becomes permanently stuck on **"Checking for updates..."** or **"Connecting..."**.

---

## 2. Zero-DNS Bootstrap DoH Client

To eliminate the dependency on local DNS resolvers (which might be poisoned or intercepted before the bypass engine initializes), `dpibypass` implements a **Zero-DNS Bootstrap DoH Client** in `internal/dnsdoh`.

### Hardcoded Anycast HTTPS Endpoints
Rather than querying standard system resolvers to find the IP of `cloudflare-dns.com` or `dns.google`, the DoH client connects directly to hardcoded Anycast IPv4 addresses over HTTPS:
* **Cloudflare:** `https://1.1.1.1/dns-query` and `https://1.0.0.1/dns-query` (Host: `cloudflare-dns.com`)
* **Google:** `https://8.8.8.8/dns-query` and `https://8.8.4.4/dns-query` (Host: `dns.google`)

```go
// Transport configured with direct Anycast IP dialers
transport := &http.Transport{
    DialContext: func(ctx context.Context, network, addr string) (net.Conn, error) {
        // Dial Anycast IPs directly without triggering OS DNS lookups
        return dialer.DialContext(ctx, "tcp", "1.1.1.1:443")
    },
    TLSClientConfig: &tls.Config{
        ServerName: "cloudflare-dns.com", // Preserves TLS Certificate Verification
    },
}
```

This guarantees that:
1. Zero unencrypted UDP port 53 packets are emitted during bootstrap.
2. TLS certificate validation remains strictly intact (preventing MITM attacks).
3. Live, clean IPv4 records are fetched even if all local DNS servers are compromised.

---

## 3. Automated Windows `hosts` Synchronization

While `dpibypass` intercepts live UDP port 53 packets, the most resilient defense against Chromium HostCache poisoning on Windows is the system `hosts` file (`C:\Windows\System32\drivers\etc\hosts`).

On Windows, the WinSock resolver (`GetAddrInfoW`) consults the `hosts` file **before** dispatching any network DNS queries. By writing clean IPs directly into the `hosts` file, Chromium and Discord resolve target domains instantly with zero network round-trips.

### Managed Section Demarcation
In `internal/dnsdoh/hosts_sync.go`, `dpibypass` manages a designated section delineated by unambiguous markers:

```text
# BEGIN DPIBYPASS MANAGED HOSTS
162.159.135.232 discord.com
162.159.135.232 updates.discord.com
162.159.135.232 gateway.discord.gg
162.159.130.233 cdn.discordapp.com
128.116.114.3 www.roblox.com
# END DPIBYPASS MANAGED HOSTS
```

### Safety & Preservation Guarantees
1. **Pre-Modification Backup:** Before modifying the system `hosts` file for the first time, `dpibypass` creates a clean backup at:
   `C:\Windows\System32\drivers\etc\hosts.dpibypass.bak`
2. **User Entry Preservation:** Any existing, user-defined entries outside the `# BEGIN / # END` markers are strictly preserved.
3. **Atomic File Write:** Writes are staged to a temporary file (`hosts.tmp.*`) and renamed atomically to prevent file corruption in case of unexpected termination.
4. **Clean Recovery:** Running `dpibypass recover` or `stop-and-recover.bat` strips the managed block and flushes the Windows DNS cache (`ipconfig /flushdns`).

---

## 4. Kaspersky & Antivirus WFP `impostor` Capture

A common failure mode for Windows packet capture engines is interference from third-party antivirus suites (such as Kaspersky Internet Security, ESET, or Bitdefender).

### The Windows Filtering Platform Callout Problem
Security suites install WFP callout drivers that intercept DNS queries (UDP 53) to inspect or filter them. When the antivirus finishes inspecting a packet, it re-injects the packet back into the network stack.

In WinDivert, any packet re-injected by another WFP callout driver is tagged with the **`Impostor`** flag (`impostor == true`).

```text
[Browser] --- DNS Query ---> [Kaspersky WFP Driver] (Inspects packet)
                                     |
                                     v
                       Re-injects into network stack
                                     |
                                     v
                       WinDivert Driver (Flag: Impostor=TRUE)
```

If a WinDivert filter string uses standard filtering:
```text
outbound and !impostor and udp.DstPort == 53   <-- BUG!
```
The packet is ignored by WinDivert because `impostor` is true! As a result, the DNS query bypasses the local DoH bridge, reaches the ISP middlebox, and gets poisoned.

### The `dpibypass` Solution
In `internal/divert/types_windows.go`, `FilterOutboundWithDNS` explicitly exempts UDP port 53 from the `!impostor` requirement:

```text
outbound and !loopback and ((udp and udp.DstPort == 53) or (!impostor and ((ip and tcp and ...))))
```

By structuring the boolean logic so that `(udp and udp.DstPort == 53)` matches regardless of the `impostor` flag, `dpibypass` reliably intercepts DNS queries even when security suites like Kaspersky re-inject them.

---

## 5. Inbound TCP `RST+ACK` Sinkhole Killer (`195.175.254.2`)

Even with DoH and `hosts` file sync, existing applications or background processes may have stale connections open to the ISP sinkhole IP (`195.175.254.2`).

When a client attempts to connect to `195.175.254.2`:
* The connection either hangs waiting for a timeout (30–60 seconds).
* Or it displays an ISP blocking landing page.

`dpibypass` implements an active **Sinkhole Killer** in `internal/divert/harness.go`:

```text
[Discord / Client] --- TCP SYN to 195.175.254.2 ---> [WinDivert Engine]
                                                           |
                                 1. Drop outbound packet   |
                                 2. Trigger rate-limited DNS flush
                                 3. Synthesize Inbound TCP RST+ACK
                                                           v
[Discord / Client] <--- Inbound TCP RST+ACK (from 195.175.254.2)
       |
Socket receives instant WSAECONNRESET!
Forces application to trigger immediate DNS re-resolution via DoH/hosts.
```

### Packet Synthesis: `SynthesizeInboundTCPRSTPacket`
In `internal/packetlab/ipv4_tcp.go`:
```go
func SynthesizeInboundTCPRSTPacket(origPacket []byte) ([]byte, error) {
    // 1. Swap Source and Destination IPs
    srcIP := origPacket[16:20] // 195.175.254.2 becomes Source
    dstIP := origPacket[12:16] // Client IP becomes Destination

    // 2. Swap Source and Destination Ports
    srcPort := origPacket[ihl+2 : ihl+4]
    dstPort := origPacket[ihl : ihl+2]

    // 3. Set TCP Flags to RST | ACK
    // 4. Calculate AckNum = origSeq + payloadLen (or + 1 for SYN)
    // 5. Inject with Outbound = false (Inbound to local stack)
}
```

The application immediately receives an OS connection reset error (`WSAECONNRESET`), causing it to discard the stale socket and re-query domain resolution—which then resolves cleanly to Discord's official edge servers.

---

## 6. IPv6 Happy Eyeballs Fallback (RFC 8305)

Many Turkish residential ISPs have partial, broken, or heavily throttled IPv6 deployments. Dual-stack clients implementing RFC 8305 ("Happy Eyeballs") attempt IPv6 connections concurrently with IPv4.

If an ISP routes IPv6 traffic through unbypassed middleboxes or drops IPv6 packets silently, connections experience 250–300 ms delays or outright connection failures.

`dpibypass` accelerates IPv4 fallback via two coordinated actions:

1. **IPv6 DNS `NODATA` Synthesis:** When an intercepted DNS query asks for an `AAAA` (IPv6) record for a target domain, the engine responds immediately with an empty `NODATA` response.
2. **Outbound IPv6 TCP SYN Suppression:** In `FilterOutboundProduction`, outbound IPv6 TCP SYN packets on ports 80 and 443 are captured and dropped (`ActionDropIPv6TCP`).

The client operating system's Happy Eyeballs algorithm immediately falls back to the protected IPv4 wire path without user-perceptible delay.

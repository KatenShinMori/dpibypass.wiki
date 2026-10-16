# dpibypass — Technical Documentation Wiki

Welcome to the official technical documentation wiki for **dpibypass**, a pure Go wire-level Deep Packet Inspection (DPI) evasion engine and resilient DNS bridge designed specifically for Windows x64.

---

## Wiki Documentation Index

Explore the comprehensive technical guides below:

1. **[Architecture & Post-Quantum Splitting](Architecture-&-Post-Quantum-Splitting)**
   * Pure Go WinDivert ABI harness (zero CGO / standard syscall interface).
   * 64 KiB buffer management for Windows Large Send Offload (LSO/TSO).
   * Multi-packet `X25519MLKEM768` Post-Quantum TLS 1.3 ClientHello handling.
   * Packet 2 TCP sequence continuation tracking (`pqPacketTracker`).
   * `sni-mid` out-of-order TCP segmentation and MTU `<= 1400` clamping.
   * Low-TTL middlebox poisoning (fake dummy packet synthesis).

2. **[Zero-DNS, DoH & Hosts Sync](Zero-DNS-DoH-&-Hosts-Sync)**
   * Zero-DNS bootstrap DoH resolver using direct Anycast HTTPS (`1.1.1.1` / `8.8.8.8`).
   * Automated atomic `# BEGIN DPIBYPASS MANAGED HOSTS` synchronization with backup.
   * Kaspersky & third-party antivirus WFP `impostor` UDP-53 capture.
   * Inbound TCP `RST+ACK` sinkhole killer (`195.175.254.2`) and rate-limited DNS flusher.
   * IPv6 Happy Eyeballs fallback (RFC 8305) via IPv6 TCP SYN suppression and DNS NODATA.

3. **[ISP Tuning Guide (TR & EN)](ISP-Tuning-Guide-(TR-&-EN))**
   * Detailed breakdown for Turkish ISPs: Türk Telekom, Turkcell Superonline, Vodafone Net, Türksat Kablonet, and TurkNet.
   * Automated profile benchmarking with `.\test-live.ps1` (evaluating all 8 evasion profiles).
   * Automated packet tuning with `dpibypass.exe tune --domains discord.com,www.roblox.com --apply`.
   * Complete Turkish language guide (Türkçe Detaylı Yapılandırma Rehberi).

4. **[Anti-Cheat & Troubleshooting Guide](Anti-Cheat-&-Troubleshooting)**
   * Embedded loopback WebUI (`http://127.0.0.1:8787`) with CSRF & DNS-rebinding defense.
   * Anti-Cheat Safe Mode (`Pause / Resume Driver` toggle) for Easy Anti-Cheat, BattlEye, and Vanguard.
   * Unified 3-phase crash recovery (`stop-and-recover.bat` & `dpibypass recover`).
   * Troubleshooting common issues (Chromium HostCache poisoning, driver load errors, AV false positives).

---

## 1-Click Launcher Suite

The project includes pre-configured, auto-elevating batch scripts and PowerShell automation tools located in the root repository folder:

| Launcher Script | Purpose & Operational Flow |
|---|---|
| **`launch-discord.bat`** | **Automated Discord Launcher & HostCache Shield.**<br>1. Auto-elevates to Administrator.<br>2. Terminates any stuck `Discord.exe` or `Update.exe` processes.<br>3. Starts `dpibypass.exe run` in the background with WebUI.<br>4. Flushes the Windows DNS cache and verifies clean IP resolution for Discord domains.<br>5. Aborts launch if ISP sinkhole (`195.175.254.2`) is detected to prevent Chromium HostCache poisoning.<br>6. Launches Discord desktop client cleanly. |
| **`start-bypass.bat`** | **Stand-alone Wire Engine & WebUI Launcher.**<br>1. Auto-elevates to Administrator.<br>2. Stops any lingering `dpibypass` processes and unloads previous driver instances.<br>3. Flushes OS DNS cache.<br>4. Starts `dpibypass run --config config.json --webui 127.0.0.1:8787`.<br>5. Opens the interactive console and embedded WebUI dashboard. |
| **`stop-and-recover.bat`** | **1-Click System Recovery & Driver Cleanup.**<br>1. Auto-elevates to Administrator.<br>2. Terminates running `dpibypass.exe` instances.<br>3. Executes `dpibypass.exe recover` to restore system proxy settings, cleanly unload `WinDivert64.sys`, remove the managed `hosts` file block, and flush the Windows DNS resolver cache. |
| **`test-live.ps1`** | **Automated Multi-Profile Benchmark & Diagnostics.**<br>1. Validates `WinDivert64.sys` Authenticode digital signature.<br>2. Runs a baseline connectivity probe against target domains.<br>3. Evaluates 8 discrete wire evasion profiles (Split + TTL 3/4/5/6, Bad Checksum, Combined, Multi-TTL) with live curl requests.<br>4. Generates a comprehensive summary report (`live-test-report.txt`). |

---

## High-Level Architecture Flow

```text
+-----------------------------------------------------------------------------------+
|                            Client Application Layer                               |
|        (Discord Desktop / Chromium Electron / Roblox / Web Browser)               |
+-----------------------------------------------------------------------------------+
                                         |
                                         | 1. Connects to clean IP via hosts sync
                                         v
+-----------------------------------------------------------------------------------+
|                         Windows TCP/IP Network Stack                              |
|           (Large Send Offload / Post-Quantum TLS 1.3 ClientHello Packets)         |
+-----------------------------------------------------------------------------------+
                                         |
                                         | WinDivert Kernel Hook (!impostor, TCP 80/443, UDP 53)
                                         v
+-----------------------------------------------------------------------------------+
|                        dpibypass Wire Processing Engine                           |
|                                                                                   |
|  [Fast-Path Filter] ------> Non-target traffic passed with 0 allocations          |
|                                                                                   |
|  [UDP-53 DNS Interceptor] -> DoH Anycast (1.1.1.1 / 8.8.8.8) + Impostor Capture   |
|                                                                                   |
|  [Sinkhole Killer] -------> Intercepts 195.175.254.2 -> Inbound TCP RST+ACK       |
|                                                                                   |
|  [Post-Quantum Tracker] --> Matches Packet 2 seq continuation (X25519MLKEM768)   |
|                                                                                   |
|  [Desync Engine] ---------> Synthesize Low-TTL Fake Packet (TTL 3/4)              |
|                                 + Out-of-Order Segment 2 before Segment 1         |
|                                 + MTU Clamping (<= 1400 bytes)                    |
+-----------------------------------------------------------------------------------+
                                         |
                                         | Injected back onto wire via WinDivertSend
                                         v
+-----------------------------------------------------------------------------------+
|                         ISP Deep Packet Inspection (DPI)                          |
|         (Middlebox receives fake packet -> State desynchronized / poisoned)       |
+-----------------------------------------------------------------------------------+
                                         |
                                         | Real out-of-order fragments arrive cleanly
                                         v
+-----------------------------------------------------------------------------------+
|                       Target Destination Server (Remote)                          |
|         (Reassembles TCP segments -> Completes valid TLS 1.3 Handshake)           |
+-----------------------------------------------------------------------------------+
```

---

## Quick Start & Prerequisites

### System Requirements
* **Operating System:** Windows 10 or Windows 11 (64-bit `amd64` architecture only).
* **Privileges:** Administrator elevation (required to open kernel packet handles and modify `C:\Windows\System32\drivers\etc\hosts`).
* **Driver Files:** Microsoft-signed `WinDivert.dll` and `WinDivert64.sys` (version 2.2.2) present in the executable working directory.

### Quick Run
1. Ensure `dpibypass.exe`, `WinDivert.dll`, `WinDivert64.sys`, and `config.json` are in the same directory.
2. Double-click **`launch-discord.bat`** (or **`start-bypass.bat`**).
3. Open `http://127.0.0.1:8787` in your browser to inspect real-time packet metrics.

---

**Explore the Technical Documentation:**
* [1. Architecture & Post-Quantum Splitting](Architecture-&-Post-Quantum-Splitting)
* [2. Zero-DNS, DoH & Hosts Sync](Zero-DNS-DoH-&-Hosts-Sync)
* [3. ISP Tuning Guide (TR & EN)](ISP-Tuning-Guide-(TR-&-EN))
* [4. Anti-Cheat & Troubleshooting Guide](Anti-Cheat-&-Troubleshooting)


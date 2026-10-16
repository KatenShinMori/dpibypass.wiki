[← ISP Tuning Guide (TR & EN)](ISP-Tuning-Guide-(TR-&-EN)) • [Wiki Home](Home) | [🇹🇷 Türkçe Sürüm](Anti-Cheat-ve-Sorun-Giderme)

# Anti-Cheat & Troubleshooting Guide

This guide covers kernel anti-cheat compatibility, how to use the embedded WebUI's Anti-Cheat Safe Mode (`Pause / Resume Driver`), unified system recovery procedures via `stop-and-recover.bat`, and solutions for common operational issues.

---

## 1. Kernel Anti-Cheat Systems & WinDivert

Modern competitive multiplayer games employ kernel-mode anti-cheat systems—such as **Easy Anti-Cheat (EAC)**, **BattlEye (BE)**, **Riot Vanguard**, and **Call of Duty Ricochet**.

### Why Conflicts Occur
* **Kernel Handle & Driver Inspection:** Anti-cheat drivers scan loaded kernel modules and inspect system processes for open handles to packet filtering drivers.
* **Heuristic Blocklists:** Because packet injection drivers (such as WinDivert) can theoretically be abused for unauthorized network manipulation in games, anti-cheat watchdogs may prevent a protected game from launching if `WinDivert64.sys` is currently loaded into kernel memory.

### The Solution: Anti-Cheat Safe Mode
Rather than requiring users to uninstall `dpibypass` or reboot Windows, `dpibypass` provides an instantaneous **Anti-Cheat Safe Mode** accessible via the embedded WebUI or HTTP API.

---

## 2. WebUI Driver Pause/Resume Feature

The engine hosts a local dashboard on `http://127.0.0.1:8787` (started via `start-bypass.bat` or `dpibypass run --webui 127.0.0.1:8787`).

### Security Architecture of the WebUI
* **Strict Loopback Binding:** Rejects any non-loopback interface; binds exclusively to `127.0.0.1`.
* **DNS-Rebinding Protection:** Validates the HTTP `Host` header against `127.0.0.1` and `localhost`. Any external domain name triggers an instant `403 Forbidden`.
* **CSRF Defense:** State-modifying endpoints (`/api/driver/pause` and `/api/driver/resume`) require HTTP `POST`, reject cross-site `Origin` or `Referer` headers, and enforce `Sec-Fetch-Site` validation.

### How `Pause Driver` Works Under the Hood
When you click **"Pause Driver"** on the WebUI (or send `POST http://127.0.0.1:8787/api/driver/pause`):

```text
[User / WebUI] ---> POST /api/driver/pause ---> [dpibypass Engine]
                                                       |
                                 1. Sets paused state = TRUE
                                 2. Closes WinDivert handle (CloseHandle)
                                 3. Invokes StopDriverService() (sc stop WinDivert)
                                                       |
                                                       v
                       [WinDivert64.sys completely UNLOADED from Windows Kernel]
```

1. The WinDivert handle is closed immediately.
2. The Windows Service Control Manager (SCM) unloads `WinDivert64.sys` from kernel space.
3. When EAC, BattlEye, or Vanguard scans running drivers, **zero WinDivert driver modules or handles exist in kernel memory**.
4. You launch and play your protected game without interference or risk of false flags.

### How `Resume Driver` Restores Interception
When you finish gaming, click **"Resume Driver"** (or send `POST http://127.0.0.1:8787/api/driver/resume`):
1. `dpibypass` re-registers and re-opens the WinDivert handle.
2. Packet interception, out-of-order splitting, and DoH routing resume instantly.
3. There is no need to restart `dpibypass.exe` or reopen console windows.

---

## 3. Unified System Recovery (`stop-and-recover.bat`)

If your computer experienced an unexpected shutdown, crash, or you want to completely revert all network modifications made by `dpibypass`, use the unified recovery tool.

### 1-Click Recovery Script
Double-click **`stop-and-recover.bat`** in the project folder. It auto-elevates to Administrator and invokes:
```text
dpibypass.exe recover
```

### The 3-Phase Recovery Sequence
In `cmd/dpibypass/main.go`, `recover` performs a systematic, non-destructive 3-phase restoration:

```text
=== dpibypass Unified Crash Recovery & Status ===

[1/3] Windows Internet Settings (System Proxy):
  Proxy State     : Clean
  Action          : Restores original Windows system proxy settings from backup.

[2/3] WinDivert Kernel Driver & Service State:
  Service State   : RUNNING -> STOPPED
  Action          : Calls sc.exe stop WinDivert and deletes the temporary driver service.

[3/3] Windows Hosts File Managed Block:
  Hosts Status    : Lingering managed block DETECTED
  Action          : Strips # BEGIN / # END DPIBYPASS MANAGED HOSTS block atomically.
                    Flushes OS DNS cache (ipconfig /flushdns).

Recovery operation complete.
```

### Recovery Command-Line Flags
* `dpibypass recover --status` (or `--check-only`): Audits the system and reports lingering drivers, proxy drift, or hosts file entries without applying any changes.
* `dpibypass recover --force`: Forces proxy and hosts restoration even if external modifications were detected since activation.

---

## 4. Comprehensive Troubleshooting Matrix

### Issue 1: "Administrative privileges required / Elevation error"
* **Symptom:** Console displays `[ERROR] WinDivertOpen failed: Access is denied (code 5)`.
* **Cause:** Opening raw packet diversion handles via WinDivert requires Windows Administrator privileges.
* **Resolution:** Right-click `start-bypass.bat` or `launch-discord.bat` and select **"Run as Administrator"**. If running manually from PowerShell, open an elevated prompt (`Start-Process powershell -Verb RunAs`).

---

### Issue 2: Discord Stuck on "Checking for updates..." or "Connecting..."
* **Symptom:** Discord desktop client opens but loops indefinitely on the update screen.
* **Cause:** **Chromium HostCache Poisoning.** Prior to starting the bypass, Discord tried to resolve `updates.discord.com` and received the ISP sinkhole IP (`195.175.254.2`), which Chromium permanently caches in memory.
* **Resolution:**
  1. Always use **`launch-discord.bat`**.
  2. `launch-discord.bat` automatically terminates existing `Discord.exe` and `Update.exe` processes, starts `dpibypass`, flushes the Windows DNS cache, verifies clean IP resolution, and then launches Discord.

---

### Issue 3: Antivirus Flagging `WinDivert64.sys` (False Positive)
* **Symptom:** Antivirus software (Windows Defender, Avast, etc.) flags `WinDivert.dll` or `WinDivert64.sys` as `PUA:Win32/PacketFilter` or `HackTool`.
* **Cause:** WinDivert is a legitimate, open-source Windows packet diversion driver used in diagnostic, proxy, and bypass applications. Because of its raw packet capabilities, heuristic antivirus scanners flag it generically.
* **Verification:** Check the digital signature of `WinDivert64.sys`:
  ```powershell
  Get-AuthenticodeSignature .\WinDivert64.sys
  ```
  The signature status should report **`Valid`** (signed by Basil00 / Microsoft WHQL).
* **Resolution:** Add the `dpibypass` folder to your antivirus exclusion list.

---

### Issue 4: "WinDivertOpen failed: The driver was blocked from loading (code 1275 / 0x4FB)"
* **Symptom:** Driver fails to load with error code 1275 or 0x4FB.
* **Cause:** Windows 11 "Memory Integrity" (HVCI) or "Vulnerable Driver Blocklist" enabled in Windows Security settings.
* **Resolution:**
  1. Open Windows Security -> **Device Security** -> **Core isolation details**.
  2. If Microsoft Vulnerable Driver Blocklist is blocking older WinDivert builds, ensure you are using the official, signed **WinDivert 2.2.2-A** release.
  3. Verify `WinDivert64.sys` matches the SHA-256 hash provided on the official repository.

---

### Issue 5: Port 8787 Conflict
* **Symptom:** `dpibypass run` errors with `listen tcp 127.0.0.1:8787: bind: address already in use`.
* **Cause:** Another process or a lingering `dpibypass` instance is already bound to port 8787.
* **Resolution:**
  Run `stop-and-recover.bat` or terminate the lingering process:
  ```powershell
  Get-Process -Name "dpibypass" | Stop-Process -Force
  ```
  Alternatively, specify a custom WebUI port:
  ```powershell
  .\dpibypass.exe run --webui 127.0.0.1:8989
  ```

---

### Issue 6: Roblox HTTP 403 or Infinite Reconnection Loop
* **Symptom:** Roblox client fails to join game servers or displays connection errors.
* **Cause:** Roblox uses multiple domains for matchmaking, asset downloads, and telemetry (`www.roblox.com`, `api.roblox.com`, `setup.rbxcdn.com`).
* **Resolution:**
  Ensure `hosts_sync` in `config.json` includes Roblox endpoints:
  ```json
  "hosts_sync": {
    "domains": [
      "www.roblox.com",
      "api.roblox.com",
      "setup.rbxcdn.com",
      "roblox.com"
    ]
  }
  ```
  Run `dpibypass recover` and restart `start-bypass.bat` to re-sync the hosts file cleanly.

---

[← ISP Tuning Guide (TR & EN)](ISP-Tuning-Guide-(TR-&-EN)) • [Wiki Home](Home) | [🇹🇷 Türkçe Sürüm](Anti-Cheat-ve-Sorun-Giderme)


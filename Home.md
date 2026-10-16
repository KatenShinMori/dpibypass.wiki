# dpibypass — Resmi Teknik Wiki ve Kullanım Rehberi

> 🇹🇷 **Türkçe Dokümantasyon (Varsayılan)** | 🇬🇧 [English Documentation Summary](#english-documentation-summary)

**dpibypass**, Windows x64 işletim sistemleri için saf Go (Zero CGO) ile sıfırdan geliştirilmiş, tel düzeyinde (wire-level) Derin Paket İnceleme (DPI) atlatma motoru ve yerleşik **Şeffaf DoH Köprüsü** (DNS-over-HTTPS) çözümleyicisidir. 

Bu resmi wiki; **Çekirdek Ağ Sürücüsü** mimarisini, Kuantum-Sonrası (Post-Quantum) TLS 1.3 paket bölme tekniğini, Türkiye'deki internet servis sağlayıcılarına (Türk Telekom, Superonline, Vodafone, Kablonet, TurkNet) özel optimizasyonları ve anti-cheat uyumluluk mekanizmalarını detaylandırmaktadır.

---

## 🇹🇷 Türkçe Dokümantasyon Dizini

Aşağıdaki teknik rehberlerden dilediğinizi inceleyebilirsiniz:

1. **[Mimari ve Post-Quantum Bölme](Mimari-ve-Post-Quantum-Bolme)**
   * Saf Go WinDivert ABI mekanizması (standart Windows x64 syscall arayüzü, CGO / MinGW bağımlılığı yok).
   * **Çekirdek Ağ Sürücüsü** ve 64 KiB LSO / TSO (Large Send Offload) arabellek yönetimi.
   * Chromium ve Discord `X25519MLKEM768` Hibrit Kuantum-Sonrası TLS 1.3 el sıkışması analizi.
   * Paket 2 TCP sıra devamlılığı takibi (`pqPacketTracker`).
   * `sni-mid` **Sırasız Bölümleme** (out-of-order TCP segmentation) ve MTU `<= 1400` bayt sınırlaması (clamping).
   * Düşük TTL (Hop Count) ile **Sahte Paket Enjeksiyonu** (fake packet injection middlebox poisoning).

2. **[Sıfır-DNS, DoH ve Hosts Senkronizasyonu](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu)**
   * Sıfır-DNS (Zero-DNS) doğrudan Anycast IP **Şeffaf DoH Köprüsü** (`1.1.1.1` / `8.8.8.8`).
   * Otomatik atomik `# BEGIN / # END DPIBYPASS MANAGED HOSTS` senkronizasyonu ve `.bak` yedekleme.
   * Kaspersky ve üçüncü parti antivirüs WFP `impostor` UDP-53 çağrılarının yakalanması.
   * Türk Telekom `195.175.254.2` sinkhole IP'sine karşı gelen TCP `RST+ACK` koruyucusu.
   * RFC 8305 Happy Eyeballs gecikmelerini önleyen IPv6 TCP SYN engelleme ve DNS NODATA sentezi.

3. **[ISS Ayarlama Rehberi](ISS-Ayarlama-Rehberi)**
   * Türk Telekom, Turkcell Superonline, Vodafone Net, Türksat Kablonet ve TurkNet için detaylı sansür topolojisi.
   * `.\test-live.ps1` ile 8 farklı tel düzeyi atlatma profilinin canlı otomatik kıyaslaması (benchmark).
   * `.\dpibypass.exe tune --domains discord.com,www.roblox.com --apply` ile otomatik TTL tespiti ve kalibrasyonu.
   * Adım adım ISS optimizasyon ve profil seçim kılavuzu.

4. **[Anti-Cheat ve Sorun Giderme](Anti-Cheat-ve-Sorun-Giderme)**
   * Gömülü yerel WebUI (`http://127.0.0.1:8787`) üzerinden **Hile Koruması Güvenli Modu** (`Pause / Resume Driver`).
   * Easy Anti-Cheat (EAC), BattlEye (BE) ve Riot Vanguard uyumluluğu.
   * Tek tıkla 3 aşamalı birleşik sistem kurtarma (`stop-and-recover.bat` & `dpibypass recover`).
   * Chromium HostCache zehirlenmesi, sürücü yükleme engelleri ve sık karşılaşılan sorunların çözümü.

---

## Tek Tıkla Başlatıcı Paketi (1-Click Launchers)

Proje ana dizininde, doğrudan Yönetici yetkisine yükselen hazır `.bat` ve PowerShell betikleri yer almaktadır:

| Başlatıcı Dosya | Görevi ve Çalışma Akışı |
|---|---|
| **`launch-discord.bat`** | **Otomatik Discord Başlatıcı & HostCache Kalkanı.**<br>1. Otomatik olarak Yönetici haklarına yükselir.<br>2. Bellekte takılı kalmış `Discord.exe` ve `Update.exe` süreçlerini güvenle sonlandırır.<br>3. `dpibypass.exe run` motorunu arka planda WebUI ile başlatır.<br>4. Windows DNS önbelleğini temizler ve Discord alan adlarının temiz IP çözümlemesini doğrular.<br>5. Chromium HostCache zehirlenmesini önlemek için ISS sinkhole IP'si (`195.175.254.2`) tespit edilirse Discord açılışını durdurur.<br>6. Discord masaüstü istemcisini temiz şekilde başlatır. |
| **`start-bypass.bat`** | **Bağımsız Paket Motoru ve WebUI Başlatıcı.**<br>1. Otomatik olarak Yönetici haklarına yükselir.<br>2. Önceki `dpibypass` süreçlerini ve sürücü kancalarını durdurup temizler.<br>3. İşletim sistemi DNS önbelleğini temizler.<br>4. `dpibypass run --config config.json --webui 127.0.0.1:8787` komutunu yürütür.<br>5. Etkileşimli konsolu ve yerel WebUI kontrol panelini kullanıma sunar. |
| **`stop-and-recover.bat`** | **Tek Tıkla Sistem Kurtarma ve Sürücü Temizliği.**<br>1. Otomatik olarak Yönetici haklarına yükselir.<br>2. Çalışan `dpibypass.exe` süreçlerini sonlandırır.<br>3. `dpibypass.exe recover` komutunu çalıştırarak sistem proxy ayarlarını sıfırlar, `WinDivert64.sys` **Çekirdek Ağ Sürücüsünü** bellekten tahliye eder, `hosts` dosyasındaki yönetilen bloğu temizler ve Windows DNS önbelleğini boşaltır. |
| **`test-live.ps1`** | **Otomatik Çoklu Profil Kıyaslama ve Tanılama Aracı.**<br>1. `WinDivert64.sys` Authenticode dijital imzasını doğrular.<br>2. Hedef alan adlarına temel bağlantı kontrolü (baseline probe) uygular.<br>3. 8 farklı tel düzeyi atlatma profilini (**Sahte Paket Enjeksiyonu** + TTL 3/4/5/6, Bozuk Checksum, Kombine, Çoklu TTL) canlı isteklerle test eder.<br>4. Kapsamlı bir özet raporu (`live-test-report.txt`) üretir. |

---

## Üst Düzey Paket Akış Mimarisi

```text
+-----------------------------------------------------------------------------------+
|                            İstemci Uygulama Katmanı                               |
|        (Discord Desktop / Chromium Electron / Roblox / Web Tarayıcı)              |
+-----------------------------------------------------------------------------------+
                                         |
                                         | 1. hosts eşitlemesi ile doğrudan temiz IP'ye bağlanır
                                         v
+-----------------------------------------------------------------------------------+
|                         Windows TCP/IP Ağ Yığını                                  |
|           (Large Send Offload / Kuantum-Sonrası TLS 1.3 ClientHello Paketleri)     |
+-----------------------------------------------------------------------------------+
                                         |
                                         | WinDivert Çekirdek Ağ Sürücüsü Kancası (!impostor, TCP 80/443, UDP 53)
                                         v
+-----------------------------------------------------------------------------------+
|                        dpibypass Tel Düzeyi İşleme Motoru                         |
|                                                                                   |
|  [Hızlı Filtre] -----------> Hedef dışı trafik 0 bellek tahsisiyle doğrudan geçer |
|                                                                                   |
|  [Şeffaf DoH Köprüsü] -----> Anycast DoH (1.1.1.1 / 8.8.8.8) + Impostor Yakalama  |
|                                                                                   |
|  [Sinkhole Koruyucu] ------> 195.175.254.2 yakalanır -> Gelen TCP RST+ACK basılır |
|                                                                                   |
|  [Post-Quantum Takipçisi] -> Paket 2 sıra devamlılığı eşleştirilir (ML-KEM-768)   |
|                                                                                   |
|  [Desenkronizasyon Motoru]-> Düşük TTL Sahte Paket Enjeksiyonu (TTL 3/4)          |
|                                 + Sırasız Bölümleme (Segment 2 Segment 1'den Önce)|
|                                 + MTU Sınırlama (<= 1400 bayt)                    |
+-----------------------------------------------------------------------------------+
                                         |
                                         | WinDivertSend ile yeniden ağa basılır
                                         v
+-----------------------------------------------------------------------------------+
|                         ISS Derin Paket İnceleme (DPI)                            |
|        (DPI kutusu sahte paketi alır -> Durum tablosu zehirlenir / desenkronize) |
+-----------------------------------------------------------------------------------+
                                         |
                                         | Gerçek sırasız parçalar kayıpsız geçer
                                         v
+-----------------------------------------------------------------------------------+
|                       Hedef Sunucu (Discord / Cloudflare Edge)                    |
|         (TCP segmentlerini RFC 793 ile birleştirir -> TLS 1.3 kurulur)            |
+-----------------------------------------------------------------------------------+
```

---

## Sistem Gereksinimleri ve Hızlı Başlangıç

### Sistem Gereksinimleri
* **İşletim Sistemi:** Windows 10 veya Windows 11 (yalnızca 64-bit `amd64` mimarisi).
* **Yetkiler:** Yönetici Hakları (Çekirdek paket tanıtıcısı açmak ve `C:\Windows\System32\drivers\etc\hosts` dosyasını güncellemek için zorunludur).
* **Sürücü Dosyaları:** Microsoft WHQL imzalı `WinDivert.dll` ve `WinDivert64.sys` **Çekirdek Ağ Sürücüsü** (sürüm 2.2.2) dosyalarının çalıştırılabilir dosya ile aynı dizinde bulunması gerekir.

### Hızlı Çalıştırma
1. `dpibypass.exe`, `WinDivert.dll`, `WinDivert64.sys` ve `config.json` dosyalarının aynı klasörde olduğundan emin olun.
2. **`launch-discord.bat`** (veya **`start-bypass.bat`**) dosyasına çift tıklayın.
3. Tarayıcınızda `http://127.0.0.1:8787` adresini açarak anlık paket metriklerini izleyin.

---

<a id="english-documentation-summary" name="english-documentation-summary"></a>

## 🇬🇧 English Documentation Summary

Welcome to the technical documentation wiki for **dpibypass**, an open-source, pure Go wire-level Deep Packet Inspection (DPI) evasion engine and resilient DNS bridge designed specifically for Windows x64.

### 1-Click Launchers Suite (Executive Summary)

| Script | Purpose & Workflow |
|---|---|
| **`launch-discord.bat`** | **Automated Discord Launcher & HostCache Shield.** Auto-elevates to Administrator, terminates lingering Discord/Update processes, launches `dpibypass` with loopback WebUI, flushes Windows DNS cache, verifies clean IP resolution, shields against ISP sinkholes (`195.175.254.2`), and launches Discord cleanly. |
| **`start-bypass.bat`** | **Standalone Engine & WebUI Launcher.** Auto-elevates to Administrator, stops stale processes/hooks, flushes DNS cache, executes `dpibypass run --config config.json --webui 127.0.0.1:8787`, and provides an interactive status console. |
| **`stop-and-recover.bat`** | **1-Click Crash Recovery & Driver Cleanup.** Auto-elevates to Administrator, terminates active engine processes, invokes `dpibypass recover` to restore original proxy settings, unloads `WinDivert64.sys` kernel driver, wipes `# BEGIN DPIBYPASS MANAGED HOSTS`, and flushes DNS. |
| **`test-live.ps1`** | **Automated Multi-Profile Benchmark Tool.** Verifies driver Authenticode signatures, establishes baseline connectivity, tests 8 discrete evasion profiles (Split + TTL 3/4/5/6, Bad Checksum, Combined, Multi-TTL) against live endpoints, and generates `live-test-report.txt`. |

### System Requirements & Quick Start

* **OS:** Windows 10 or Windows 11 (64-bit `amd64` exclusively).
* **Permissions:** Administrator privileges (required for opening the raw WinDivert handle and atomic `hosts` updates).
* **Bundled Drivers:** WHQL-signed `WinDivert.dll` and `WinDivert64.sys` (version 2.2.2).
* **Quick Start:** Double-click **`launch-discord.bat`** (or `start-bypass.bat`), then navigate to `http://127.0.0.1:8787` to observe live traffic metrics.

### English Technical Documentation Index:
* [1. Architecture & Post-Quantum Splitting](Architecture-&-Post-Quantum-Splitting)
  * Pure Go WinDivert ABI harness (zero CGO / standard syscall interface).
  * 64 KiB buffer management for Windows Large Send Offload (LSO/TSO).
  * Multi-packet `X25519MLKEM768` Post-Quantum TLS 1.3 ClientHello handling.
  * Packet 2 TCP sequence continuation tracking (`pqPacketTracker`).
  * `sni-mid` out-of-order TCP segmentation and MTU `<= 1400` clamping.
  * Low-TTL middlebox poisoning (fake dummy packet synthesis).
* [2. Zero-DNS, DoH & Hosts Sync](Zero-DNS-DoH-&-Hosts-Sync)
  * Zero-DNS bootstrap DoH resolver using direct Anycast HTTPS (`1.1.1.1` / `8.8.8.8`).
  * Automated atomic `# BEGIN DPIBYPASS MANAGED HOSTS` synchronization with backup.
  * Kaspersky & third-party antivirus WFP `impostor` UDP-53 capture.
  * Inbound TCP `RST+ACK` sinkhole killer (`195.175.254.2`) and rate-limited DNS flusher.
  * IPv6 Happy Eyeballs fallback (RFC 8305) via IPv6 TCP SYN suppression and DNS NODATA.
* [3. ISP Tuning Guide (TR & EN)](ISP-Tuning-Guide-(TR-&-EN))
  * Middlebox topologies for Turkish ISPs: Türk Telekom, Turkcell Superonline, Vodafone Net, Türksat Kablonet, and TurkNet.
  * Automated multi-profile benchmark with `.\test-live.ps1`.
  * Automated hop-count tuning via `.\dpibypass.exe tune --domains discord.com,www.roblox.com --apply`.
* [4. Anti-Cheat & Troubleshooting Guide](Anti-Cheat-&-Troubleshooting)
  * Embedded loopback WebUI (`http://127.0.0.1:8787`) with CSRF & DNS-rebinding defense.
  * Anti-Cheat Safe Mode (`Pause / Resume Driver` toggle) for Easy Anti-Cheat, BattlEye, and Vanguard.
  * Unified 3-phase crash recovery (`stop-and-recover.bat` & `dpibypass recover`).
  * Comprehensive troubleshooting matrix for common network and driver conditions.

---

[↑ Başa Dön / Back to Top](#dpibypass--resmi-teknik-wiki-ve-kullanm-rehberi) • **🇹🇷 Türkçe:** [Mimari](Mimari-ve-Post-Quantum-Bolme) • [Sıfır-DNS](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu) • [ISS Rehberi](ISS-Ayarlama-Rehberi) • [Anti-Cheat](Anti-Cheat-ve-Sorun-Giderme) | **🇬🇧 English:** [Architecture](Architecture-&-Post-Quantum-Splitting) • [Zero-DNS](Zero-DNS-DoH-&-Hosts-Sync) • [ISP Guide](ISP-Tuning-Guide-(TR-&-EN)) • [Anti-Cheat](Anti-Cheat-&-Troubleshooting)

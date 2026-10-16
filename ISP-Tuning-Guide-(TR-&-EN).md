[← Zero-DNS, DoH & Hosts Sync](Zero-DNS-DoH-&-Hosts-Sync) • [Wiki Home](Home) • [Anti-Cheat & Troubleshooting →](Anti-Cheat-&-Troubleshooting) | [🇹🇷 Türkçe Sürüm](ISS-Ayarlama-Rehberi)

# ISP Tuning Guide / ISS Yapılandırma Rehberi (TR & EN)

This guide provides technical tuning profiles, diagnostics procedures, and live benchmark instructions for major Turkish Internet Service Providers (ISPs), including **Türk Telekom**, **Turkcell Superonline**, **Vodafone Net**, **Türksat Kablonet**, and **TurkNet**.

*Bu rehber; Türk Telekom, Turkcell Superonline, Vodafone Net, Türksat Kablonet ve TurkNet kullanıcıları için teknik optimizasyon profillerini, canlı test adımlarını ve otomatik TTL ayarlama yönergelerini içermektedir.*

---

## 1. Turkish ISP Middlebox Topologies / ISS Altyapı Özellikleri

DPI middleboxes and censorship appliances operate differently across providers. Below is a summary of observed network behaviors and recommended settings:

| ISP / Servis Sağlayıcı | Middlebox Distance | Primary Censorship Vectors | Recommended Profile / Settings |
|---|---|---|---|
| **Türk Telekom** (Fiber / VDSL) | 3 to 4 Hops | • Aggressive DNS poisoning (`195.175.254.2`)<br>• Stateful TLS SNI middlebox inspection<br>• Post-Quantum multi-packet inspection | **`fake_mode: "ttl"`**, **`fake_ttl: 4`**<br>`split_offset: "sni-mid"`<br>`hosts_sync: enabled`<br>`drop_quic: true` |
| **Turkcell Superonline** (Fiber / FTTH) | 4 to 5 Hops | • Carrier-Grade NAT (CGNAT) aggregation<br>• Transparent UDP port 53 hijacking<br>• Deep stateful SNI inspection | **`fake_mode: "ttl"`**, **`fake_ttl: 4`** or **`5`**<br>`split_offset: "sni-mid"`<br>`hosts_sync: enabled` |
| **Vodafone Net** (VDSL / Fiber) | 3 to 5 Hops | • Transparent DNS interception<br>• IPv6 routing delays / leaks<br>• Aggressive QUIC / UDP 443 handshake drops | **`fake_mode: "both"`** (TTL + Bad Checksum)<br>`fake_ttl: 4`<br>`drop_quic: true`<br>`ipv6_suppression: enabled` |
| **Türksat Kablonet** (DOCSIS / Fiber) | 4 to 6 Hops | • Centralized gateway filtering<br>• Out-of-order reassembly vulnerability | **`fake_mode: "ttl"`**, **`fake_ttl: 4`**<br>`split_offset: "sni-mid"` |
| **TurkNet** (GigaFiber / VDSL) | 3 to 4 Hops | • Upstream peering middlebox inspection | **`fake_mode: "ttl"`**, **`fake_ttl: 4`**<br>`split_offset: "sni-mid"` |

---

## 2. Automated Benchmark Tool (`test-live.ps1`)

The repository includes an automated PowerShell benchmark tool (`test-live.ps1`) that tests **8 discrete evasion profiles** against live Discord and Roblox endpoints (`updates.discord.com`, `discord.com`, `gateway.discord.gg`, and `www.roblox.com`).

### How to Run
Open an **Administrator PowerShell prompt** in the `dpibypass` directory and execute:

```powershell
powershell -ExecutionPolicy Bypass -File .\test-live.ps1 -NoPause
```

### The 8 Evaluated Profiles
1. **Profile 1 (Split + Bad Checksum):** Injects Segment 2 first with a dummy ClientHello containing a corrupted RFC 793 TCP Checksum (`fake_mode: "wrong-chksum"`).
2. **Profile 2 (Split + TTL 5):** Injects Segment 2 first with a Low-TTL (5 hops) dummy ClientHello.
3. **Profile 3 (Split + TTL 4 — Recommended Sweet Spot):** Injects Segment 2 first with a Low-TTL (4 hops) dummy ClientHello. Proven most effective on Türk Telekom and Superonline.
4. **Profile 4 (Split + TTL 6):** Low-TTL (6 hops) dummy ClientHello for deeper network topologies.
5. **Profile 5 (Combined TTL 5 + Bad Checksum + 2ms Delay):** Combines TTL 5 with an invalid TCP checksum and inserts a 2 ms inter-packet delay before Segment 1.
6. **Profile 6 (Pure Out-of-Order Split):** Splits at `sni-mid` without injecting any fake packets (`fake_mode: "none"`).
7. **Profile 7 (Split + TTL 3):** Ultra-close middlebox profile for subscribers situated adjacent to edge aggregation routers.
8. **Profile 8 (Split + Multi-TTL 4+3):** Dual-TTL interleaving (sending dummy packets at both TTL 4 and TTL 3) to defeat Equal-Cost Multi-Path (ECMP) routing jitter.

### Interpreting the Results
Upon completion, the benchmark produces a summary in the console and saves `live-test-report.txt`:

```text
======================================================================
Profile 3: Split + TTL 4 (Recommended Sweet Spot)
  updates.discord.com : HTTP/2 200 OK  [SUCCESS]
  discord.com         : HTTP/2 200 OK  [SUCCESS]
  gateway.discord.gg  : HTTP/2 400 Bad Request (WebSocket Edge) [SUCCESS]
  www.roblox.com      : HTTP/2 200 OK  [SUCCESS]
  Packets Injected    : 4 Fake TTL, 4 Split Segments, 0 Errors
======================================================================
```

---

## 3. Automated Hop Count Tuner (`tune`)

If you want `dpibypass` to automatically discover and calibrate the exact minimum working TTL for your specific physical connection, use the built-in CLI tuner:

```powershell
.\dpibypass.exe tune --domains discord.com,updates.discord.com,www.roblox.com --apply
```

### How the Tuner Operates
1. Initializes the WinDivert packet hook in test mode.
2. Performs baseline SYN probing against target domains to identify server hop distance.
3. Steps through TTL values incrementally (`TTL 2` -> `TTL 3` -> `TTL 4` -> `TTL 5` -> `TTL 6` ...).
4. For each hop count, generates a live TLS 1.3 `ClientHello` and tests whether the remote server returns a valid TLS `ServerHello` (ACK) without being severed by an ISP `RST`.
5. Identifies the lowest TTL that poisons the middlebox while expiring safely before the destination server.
6. When `--apply` is specified, updates `config.json` with the newly discovered `fake_ttl`.

---

## 4. Türkçe Rehber: Adım Adım ISS Optimizasyonu

Türkiye'deki internet servis sağlayıcıları (Türk Telekom, Superonline, Vodafone, Kablonet ve TurkNet), internet sansürünü çoğunlukla iki aşamada uygular:
1. **DNS Manipülasyonu:** Alan adı sorguları UDP 53 portunda yakalanır ve sahte IP (`195.175.254.2` sinkhole IP'si) döndürülür.
2. **DPI (Derin Paket İnceleme):** HTTPS bağlantısı kurulurken gönderilen TLS `ClientHello` paketi içindeki SNI (Sunucu Adı Göstergesi, örn: `discord.com`) okunur ve araya sahte `RST` (bağlantı sıfırlama) paketi enjekte edilir.

### Neden "TTL" Değeri Önemlidir?
TTL (Time-To-Live / Yaşam Süresi), bir ağ paketinin yönlendiricilerden (router) kaç kez geçebileceğini belirler. Her router TTL değerini 1 azaltır; TTL 0 olduğunda paket düşürülür (drop edilir).

* **Amaç:** Sahte (zararsız bir alan adı içeren) bir paketi **düşük TTL** (örn. TTL 4) ile göndermek.
* **Sonuç:** Sahte paket 3. veya 4. sekmede bulunan servis sağlayıcının DPI kutusuna ulaşır, DPI kutusunun hafızasını zehirler ve ardından bir sonraki router'da düşerek hedef sunucuya (Discord) asla ulaşmaz.
* Gerçek ve parçalanmış paketler ise normal TTL ile arkadan gelerek Discord sunucusuna tertemiz ulaşır.

---

### ISS'ye Göre Önerilen Yapılandırma Adımları

#### 1. Türk Telekom (VDSL / Fiber)
* **Önerilen TTL:** `4` (bazı bölgelerde `3`)
* **Önemli Nokta:** Türk Telekom yoğun DNS zehirlemesi uygular. `launch-discord.bat` scriptini kullanarak hem DNS önbelleğini temizleyin hem de DoH Hosts eşitlemesinin aktif olduğundan emin olun.
* `config.json` ayarı:
  ```json
  "packet": {
    "fake_mode": "ttl",
    "fake_ttl": 4,
    "split_offset": "sni-mid",
    "drop_quic": true,
    "intercept_dns": true
  }
  ```

#### 2. Turkcell Superonline (Fiber / FTTH)
* **Önerilen TTL:** `4` veya `5`
* **Önemli Nokta:** Superonline CGNAT ve şeffaf DNS yönlendirmesi kullanır. Standart DNS sunucularını (8.8.8.8) değiştirseniz bile paketler yakalanabilir. `dpibypass`'in sunduğu **Zero-DNS DoH** özelliği bu engeli doğrudan aşar.

#### 3. Vodafone Net
* **Önerilen TTL:** `4` (Gerektiğinde `fake_mode: "both"`)
* **Önemli Nokta:** Vodafone altyapısında QUIC protokolü üzerinden gelen Discord ses paketleri takılmalara yol açabilir. `drop_quic: true` ayarının aktif olduğundan emin olun. Bu ayar Discord'un otomatik olarak stabil TCP/TLS moduna geçmesini sağlar.

#### 4. Türksat Kablonet
* **Önerilen TTL:** `4` veya `5`
* **Önemli Nokta:** Kablonet DOCSIS modemler arkasında out-of-order segmentasyon (`sni-mid`) oldukça etkilidir.

#### 5. TurkNet (GigaFiber / VDSL)
* **Önerilen TTL:** `4`
* Varsayılan ayarlar genellikle ek bir müdahaleye gerek kalmadan anında çalışmaktadır.

---

### Otomatik Testi Çalıştırma (Hızlı Adımlar)

1. Klasördeki **`test-live.ps1`** dosyasına sağ tıklayıp **"PowerShell ile Çalıştır"** deyin veya Yönetici PowerShell konsolunda:
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\test-live.ps1
   ```
2. Tüm profiller sırayla test edilir. Yeşil `[SUCCESS]` alan profili tespit edin.
3. Otomatik kalibrasyon için şu komutu verin:
   ```powershell
   .\dpibypass.exe tune --domains discord.com,www.roblox.com --apply
   ```
4. Artık **`launch-discord.bat`** ile Discord'u sorunsuz şekilde başlatabilirsiniz!

---

[← Zero-DNS, DoH & Hosts Sync](Zero-DNS-DoH-&-Hosts-Sync) • [Wiki Home](Home) • [Anti-Cheat & Troubleshooting →](Anti-Cheat-&-Troubleshooting) | [🇹🇷 Türkçe Sürüm](ISS-Ayarlama-Rehberi)


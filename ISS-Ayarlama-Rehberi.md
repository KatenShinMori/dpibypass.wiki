[← Sıfır-DNS, DoH ve Hosts Senkronizasyonu](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu) • [Ana Sayfa (Home)](Home) • [Anti-Cheat ve Sorun Giderme →](Anti-Cheat-ve-Sorun-Giderme) | [🇬🇧 English Version](ISP-Tuning-Guide-(TR-&-EN))

# İnternet Servis Sağlayıcı (ISS) Ayarlama ve Optimizasyon Rehberi

Bu rehber; **Türk Telekom**, **Turkcell Superonline**, **Vodafone Net**, **Türksat Kablonet** ve **TurkNet** kullanıcıları için teknik optimizasyon profillerini, canlı test adımlarını (`test-live.ps1`), otomatik TTL tespit mekanizmasını (`dpibypass tune`) ve servis sağlayıcı altyapılarına özel en ideal yapılandırma yönergelerini içermektedir.

---

## 1. Türkiye'deki Başlıca Servis Sağlayıcıların (ISS) Altyapı ve Sansür Analizi

Türkiye'deki internet servis sağlayıcıları, DPI (Derin Paket İnceleme) cihazlarını ve sansür filtrelerini farklı ağ derinliklerine ve topolojilere yerleştirmiştir. Aşağıdaki tablo, saha testleriyle tespit edilmiş davranışları ve önerilen ayarları özetlemektedir:

| ISS / Servis Sağlayıcı | Middlebox Mesafesi | Başlıca Sansür ve Müdahale Yöntemleri | Önerilen Profil ve Yapılandırma |
|---|---|---|---|
| **Türk Telekom** (Fiber / VDSL) | 3 ila 4 Sekme (Hop) | • Agresif DNS zehirlemesi (`195.175.254.2`)<br>• Durum bilgisi tutan (stateful) TLS SNI denetimi<br>• Çok paketli Post-Quantum TLS 1.3 filtrelemesi | **`fake_mode: "ttl"`**, **`fake_ttl: 4`** (veya `3`)<br>`split_offset: "sni-mid"`<br>`hosts_sync: enabled`<br>`drop_quic: true` |
| **Turkcell Superonline** (Fiber / FTTH) | 4 ila 5 Sekme (Hop) | • Taşıyıcı Düzeyinde NAT (CGNAT) kümelemesi<br>• Şeffaf UDP 53 yönlendirmesi ve müdahalesi<br>• Derin durum bilgili SNI incelemesi | **`fake_mode: "ttl"`**, **`fake_ttl: 4`** veya **`5`**<br>`split_offset: "sni-mid"`<br>`hosts_sync: enabled` |
| **Vodafone Net** (VDSL / Fiber) | 3 ila 5 Sekme (Hop) | • Şeffaf DNS engellemesi<br>• Hatalı/gecikmeli IPv6 yönlendirmeleri<br>• Agresif QUIC / UDP 443 paket düşürmeleri | **`fake_mode: "both"`** (TTL + Bozuk Checksum)<br>`fake_ttl: 4`<br>`drop_quic: true`<br>`ipv6_suppression: enabled` |
| **Türksat Kablonet** (DOCSIS / Fiber) | 4 ila 6 Sekme (Hop) | • Merkezi ağ geçidi filtrelemesi<br>• Sırasız (out-of-order) paket birleştirme zafiyeti | **`fake_mode: "ttl"`**, **`fake_ttl: 4`**<br>`split_offset: "sni-mid"` |
| **TurkNet** (GigaFiber / VDSL) | 3 ila 4 Sekme (Hop) | • Üst sağlayıcı (upstream peering) noktalarında DPI | **`fake_mode: "ttl"`**, **`fake_ttl: 4`**<br>`split_offset: "sni-mid"` |

---

## 2. Neden Düşük TTL ile Sahte Paket Enjeksiyonu Hayati Önem Taşır?

IPv4 başlığında yer alan **TTL (Yaşam Süresi)** alanı, bir paketin internet üzerindeki yönlendiricilerden (router) kaç kez geçebileceğini belirleyen bir sayaçtır. Paket her bir yönlendiriciden geçtiğinde TTL değeri 1 azaltılır; TTL değeri 0'a ulaştığında paket derhal yok edilir (drop edilir).

* **Temel Amaç:** İçinde zararsız bir alan adı (örneğin `www.example.com`) bulunan sentetik bir sahte paketi **düşük bir TTL** (genellikle 3 veya 4) ile **Sahte Paket Enjeksiyonu** yöntemiyle hatta sürmek.
* **Mekanizma:** Bu sahte paket, eviniz ile Discord sunucuları arasında 3. veya 4. sekmede bekleyen servis sağlayıcı sansür cihazına (DPI middlebox) ulaşır. DPI cihazı bu paketi gerçek sanarak hafızasını zararsız alan adıyla doldurur (zehirlenir). Ardından paket bir sonraki router'a ulaştığında TTL 0 olduğu için düşer ve gerçek Discord sunucusuna asla varmaz.
* **Sonuç:** Hemen arkasından gönderilen gerçek ve **Sırasız Bölümleme** uygulanmış paketler (normal TTL 64 ile) servis sağlayıcının denetimini zahmetsizce aşarak Discord sunucusuna tertemiz ulaşır.

---

## 3. Otomatik Kıyaslama Aracı (`test-live.ps1`)

Proje ana dizininde bulunan `test-live.ps1` PowerShell aracı; **8 farklı tel düzeyi atlatma profilini** canlı Discord ve Roblox uç noktalarına (`updates.discord.com`, `discord.com`, `gateway.discord.gg` ve `www.roblox.com`) karşı otomatik olarak test eder.

### Nasıl Çalıştırılır?
Yönetici haklarıyla açılmış bir PowerShell penceresinde proje klasörüne gidin ve şu komutu yürütün:

```powershell
powershell -ExecutionPolicy Bypass -File .\test-live.ps1 -NoPause
```

### Değerlendirilen 8 Atlatma Profili
1. **Profil 1 (Bölme + Bozuk Checksum):** Segment 2 önce basılır; bozuk RFC 793 TCP sağlama toplamına sahip sahte bir ClientHello gönderilir (`fake_mode: "wrong-chksum"`).
2. **Profil 2 (Bölme + TTL 5):** Segment 2 önce basılır; 5 sekme ömürlü **Sahte Paket Enjeksiyonu** yapılır.
3. **Profil 3 (Bölme + TTL 4 — En Çok Tavsiye Edilen Altın Oran):** Segment 2 önce basılır; 4 sekme ömürlü sahte paket gönderilir. Türk Telekom ve Turkcell Superonline fiber/VDSL hatlarında %99 başarı oranına sahiptir.
4. **Profil 4 (Bölme + TTL 6):** Daha derin yönlendirici topolojisine sahip hatlar için 6 sekme ömürlü sahte paket.
5. **Profil 5 (Kombine TTL 5 + Bozuk Checksum + 2ms Gecikme):** Hem TTL 5 hem de bozuk sağlama toplamı uygulanır ve Segment 1 gönderilmeden önce hatta 2 ms gecikme eklenir.
6. **Profil 6 (Saf Sırasız Bölümleme):** Sahte paket gönderilmez; yalnızca `sni-mid` noktasından **Sırasız Bölümleme** uygulanır (`fake_mode: "none"`).
7. **Profil 7 (Bölme + TTL 3):** Santrale veya OLT cihazına çok yakın olan aboneler için ultra-yakın DPI profili.
8. **Profil 8 (Çift TTL 4+3):** Eşit Maliyetli Çoklu Yol (ECMP) yönlendirme dalgalanmalarına karşı ardışık olarak hem TTL 4 hem de TTL 3 **Sahte Paket Enjeksiyonu** uygulanır.

### Test Çıktısının Değerlendirilmesi
Test tamamlandığında ekranda özet tablosu görüntülenir ve `live-test-report.txt` dosyası oluşturulur:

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
*Not: `gateway.discord.gg` adresinin `HTTP 400 Bad Request` dönmesi normal ve başarılıdır; çünkü burası bir WebSocket uç noktasıdır ve HTTP GET isteklerine 400 cevabı vererek çalıştığını kanıtlar.*

---

## 4. Otomatik Sekme ve TTL Kalibratörü (`dpibypass tune`)

Hattınız için en uygun TTL değerini otomatik olarak keşfetmek ve `config.json` dosyasına doğrudan işletmek için dahili CLI kalibratörünü kullanabilirsiniz:

```powershell
.\dpibypass.exe tune --domains discord.com,updates.discord.com,www.roblox.com --apply
```

### Kalibratörün Çalışma Mantığı
1. WinDivert sürücüsünü geçici tanılama modunda başlatır.
2. Hedef sunuculara SYN paketleri göndererek uzak sunucunun sekme mesafesini belirler.
3. TTL değerlerini kademeli olarak artırarak dener (`TTL 2` -> `TTL 3` -> `TTL 4` -> `TTL 5` -> `TTL 6` ...).
4. Her sekme değeri için canlı bir TLS 1.3 `ClientHello` paketi yollar; uzak sunucunun `ServerHello` (ACK) dönüp dönmediğini ve ISS'nin araya girip `RST` atıp atmadığını milisaniye düzeyinde ölçer.
5. DPI kutusunu zehirlemeyi başaran, fakat gerçek sunucuya varmadan önce düşen **en küçük çalışan TTL değerini** tespit eder.
6. `--apply` parametresi verildiğinde bulunan bu ideal değeri `config.json` dosyasındaki `fake_ttl` alanına otomatik olarak kaydeder.

---

## 5. Adım Adım ISS Optimizasyon Yönergesi

Türkiye'de sorunsuz bir deneyim için şu adımları izleyin:

1. **Canlı Testi Çalıştırın:**
   Yönetici PowerShell konsolunda `.\test-live.ps1` dosyasını çalıştırın ve tüm hedeflerde yeşil `[SUCCESS]` veren profili gözlemleyin.
2. **Otomatik Kalibrasyon Yapın:**
   ```powershell
   .\dpibypass.exe tune --domains discord.com,www.roblox.com --apply
   ```
3. **`config.json` Kontrolü (Gerekirse Manuel):**
   Örneğin Türk Telekom için tipik ve sorunsuz yapılandırma:
   ```json
   "packet": {
     "fake_mode": "ttl",
     "fake_ttl": 4,
     "split_offset": "sni-mid",
     "drop_quic": true,
     "intercept_dns": true
   }
   ```
4. **Temiz Başlatma:**
   Artık tek yapmanız gereken **`launch-discord.bat`** dosyasına çift tıklamaktır. Betik; HostCache zehirlenmelerini engeller, temiz DNS eşitlemesini yapar ve Discord'u gecikmesiz açar.

---

[← Sıfır-DNS, DoH ve Hosts Senkronizasyonu](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu) • [Ana Sayfa (Home)](Home) • [Anti-Cheat ve Sorun Giderme →](Anti-Cheat-ve-Sorun-Giderme) | [🇬🇧 English Version](ISP-Tuning-Guide-(TR-&-EN))

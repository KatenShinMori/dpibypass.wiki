[← ISS Ayarlama Rehberi](ISS-Ayarlama-Rehberi) • [Ana Sayfa (Home)](Home) | [🇬🇧 English Version](Anti-Cheat-&-Troubleshooting)

# Hile Koruması (Anti-Cheat) Uyumluluğu ve Sorun Giderme Rehberi

Bu rehber; çekirdek düzeyindeki modern anti-cheat yazılımları ile `WinDivert64.sys` **Çekirdek Ağ Sürücüsü** uyumluluğunu, gömülü WebUI üzerinden sunulan **Hile Koruması Güvenli Modu** (`Pause / Resume Driver`) mekanizmasını, tek tıkla 3 aşamalı sistem kurtarma sürecini (`stop-and-recover.bat`) ve karşılaşılabilecek tüm yaygın sorunların çözümlerini kapsamaktadır.

---

## 1. Çekirdek Düzeyi Hile Korumaları (Kernel Anti-Cheat) ve Çekirdek Ağ Sürücüsü

Günümüz rekabetçi çok oyunculu oyunları — Valorant, Fortnite, Rainbow Six Siege, Apex Legends, PUBG vb. — çekirdek modunda (Ring 0) çalışan gelişmiş hile koruma sistemleri kullanır. Bunların başında **Easy Anti-Cheat (EAC)**, **BattlEye (BE)**, **Riot Vanguard** ve **Call of Duty Ricochet** gelir.

### Çakışmanın Sebebi Nedir?
* **Sürücü ve Tanıtıcı Taramaları:** Anti-cheat çekirdek sürücüleri, işletim sisteminde yüklü bulunan modülleri ve ağ filtreleme sürücülerine açılmış olan tanıtıcıları (handles) sürekli olarak tarar.
* **Sezgisel Güvenlik Politikaları:** Ağ paketlerini yakalama ve manipüle etme yeteneğine sahip bir **Çekirdek Ağ Sürücüsü** (WinDivert gibi), teorik olarak oyunlarda yetkisiz ağ müdahaleleri için kötüye kullanılabileceğinden, bazı hile koruma sistemleri bellekte `WinDivert64.sys` yüklü gördüğünde oyunun açılışını tedbiren engeller veya hata verir.

### `dpibypass` Çözümü: Hile Koruması Güvenli Modu (Anti-Cheat Safe Mode)
Kullanıcıların oyuna girmeden önce bilgisayarı yeniden başlatmasına veya programı kaldırmasına gerek yoktur. `dpibypass`, yerel WebUI üzerinden tek tıkla **Çekirdek Ağ Sürücüsünü** bellekten tamamen tahliye eden ve oyun bittiğinde anında geri yükleyen dinamik bir **Hile Koruması Güvenli Modu** sunar.

---

## 2. Gömülü WebUI ve Hile Koruması Güvenli Modu (Pause / Resume Driver)

Motor çalıştırıldığında (`start-bypass.bat` veya `dpibypass run --webui 127.0.0.1:8787`), `http://127.0.0.1:8787` adresinde yerel bir yönetim paneli açılır.

### WebUI Güvenlik Mimarisi
* **Yalnızca Döngüsel Arayüz (Strict Loopback):** Panel harici ağlara tamamen kapalıdır; yalnızca `127.0.0.1` yerel arabirimini dinler.
* **DNS-Rebinding Koruması:** Gelen isteklerin HTTP `Host` başlığı sıkı biçimde denetlenir. Yalnızca `127.0.0.1` ve `localhost` kabul edilir; harici herhangi bir alan adı anında `403 Forbidden` ile reddedilir.
* **CSRF (Siteler Arası İstek Sahteciliği) Savunması:** Sürücü durumunu değiştiren `/api/driver/pause` ve `/api/driver/resume` uç noktaları yalnızca `POST` isteklerini kabul eder; yabancı `Origin` veya `Referer` başlıklarını engeller ve modern tarayıcı `Sec-Fetch-Site` politikalarını zorunlu tutar.

### "Pause Driver" Tıklandığında Çekirdekte Ne Gerçekleşir?
WebUI üzerinden **"Pause Driver"** butonuna tıklandığında (veya `POST /api/driver/pause` gönderildiğinde):

```text
[Kullanıcı / WebUI] ---> POST /api/driver/pause ---> [dpibypass Motoru]
                                                           |
                                     1. Duraklatıldı durumu = TRUE
                                     2. WinDivert tanıtıcısı kapatılır (CloseHandle)
                                     3. Sürücü servisi durdurulur (StopDriverService)
                                                           |
                                                           v
                           [WinDivert64.sys Windows ÇEKİRDEK BELLEĞİNDEN TAMAMEN KALDIRILIR]
```

1. Açık olan WinDivert tanıtıcısı derhal kapatılır (`CloseHandle`).
2. Windows Hizmet Kontrol Yöneticisi (SCM) üzerinden `WinDivert` servisinin durdurulması tetiklenir (`sc stop WinDivert`).
3. `WinDivert64.sys` **Çekirdek Ağ Sürücüsü** Windows çekirdek belleğinden (RAM) tamamen tahliye edilir.
4. Vanguard, EAC veya BattlEye sistem taraması yaptığında, **çekirdek belleğinde WinDivert'e ait tek bir modül veya açık tanıtıcı bulunmaz**.
5. Oyununuzu hiçbir takılma, yasaklanma veya güvenlik uyarısı riski olmadan güvenle oynayabilirsiniz.

### "Resume Driver" Tıklandığında Ne Olur?
Oyununuz bittiğinde WebUI'dan **"Resume Driver"** butonuna basmanız yeterlidir:
1. `dpibypass` sürücü servisini yeniden ayağa kaldırır ve WFP kancasını takar.
2. Paket yakalama, sırasız bölme ve DoH DNS yönlendirmesi anında kaldığı yerden devam eder.
3. Konsol pencerelerini kapatıp açmaya ya da programı yeniden başlatmaya gerek kalmaz.

---

## 3. Tek Tıkla Birleşik Sistem Kurtarma (`stop-and-recover.bat`)

Bilgisayarınız beklenmedik şekilde kilitlendiğinde, mavi ekran aldığında veya `dpibypass`'in sisteme yaptığı tüm geçici değişiklikleri tamamen fabrika ayarlarına döndürmek istediğinizde birleşik kurtarma aracı devreye girer.

### 1 Tıkla Kurtarma
Proje klasöründeki **`stop-and-recover.bat`** dosyasına çift tıklayın. Yönetici yetkisine yükselerek şu komutu yürütür:
```text
dpibypass.exe recover
```

### 3 Aşamalı Kurtarma Akışı
`cmd/dpibypass/main.go` dosyasında yer alan kurtarma yordamı, sistemi şu sırayla tamamen temizler:

```text
=== dpibypass Unified Crash Recovery & Status ===

[1/3] Windows İnternet Ayarları (Sistem Proxy):
  Proxy Durumu    : Temiz
  İşlem           : Orijinal Windows sistem proxy ayarlarını yedekten geri yükler.

[2/3] WinDivert Çekirdek Sürücüsü ve Servis Durumu:
  Servis Durumu   : ÇALIŞIYOR -> DURDURULDU
  İşlem           : sc.exe stop WinDivert komutunu verir ve geçici çekirdek servisini siler.

[3/3] Windows Hosts Dosyası Yönetilen Bloğu:
  Hosts Durumu    : Yönetilen blok TESPİT EDİLDİ
  İşlem           : # BEGIN / # END DPIBYPASS MANAGED HOSTS bloğunu atomik olarak kaldırır.
                    İşletim sistemi DNS önbelleğini temizler (ipconfig /flushdns).

Kurtarma işlemi başarıyla tamamlandı.
```

### Kurtarma Komut Satırı Seçenekleri
* `.\dpibypass.exe recover --status` (veya `--check-only`): Sisteme hiçbir müdahalede bulunmadan sürücü, proxy veya hosts dosyasında artık kalıp kalmadığını raporlar.
* `.\dpibypass.exe recover --force`: Dışarıdan başka bir yazılım tarafından müdahale edilmiş olsa dahi proxy ve hosts dosyalarını zorla temizler.

---

## 4. Kapsamlı Sorun Giderme Matrisi (Sık Karşılaşılan Sorunlar)

### Hata 1: "Yönetici yetkisi gerekiyor / WinDivertOpen failed: Access is denied (kod 5)"
* **Belirti:** Konsolda `[ERROR] WinDivertOpen failed: Access is denied (code 5)` hatası belirir.
* **Sebep:** Windows mimarisinde ham paket sürücüsü (WinDivert) açmak ve `hosts` dosyasını değiştirmek için Administrator (Yönetici) yetkisi şarttır.
* **Çözüm:** `start-bypass.bat` veya `launch-discord.bat` dosyasına sağ tıklayıp **"Yönetici olarak çalıştır"** deyin. Konsoldan çalıştırıyorsanız PowerShell'i Yönetici olarak açın.

---

### Hata 2: Discord "Güncellemeler denetleniyor..." veya "Bağlanıyor..." Ekranında Takılı Kalıyor
* **Belirti:** Discord penceresi açılır ancak sonsuza kadar güncelleme arama çemberinde döner.
* **Sebep:** **Chromium HostCache Zehirlenmesi.** Discord, bypass başlatılmadan önce açılmaya çalışmış ve servis sağlayıcının sinkhole IP'sini (`195.175.254.2`) alarak belleğine kaydetmiştir.
* **Çözüm:**
  1. Her zaman **`launch-discord.bat`** dosyasını kullanın.
  2. Bu başlatıcı; arka planda takılı kalmış `Discord.exe` ve `Update.exe` süreçlerini otomatik olarak öldürür, `dpibypass`'i devreye sokar, DNS önbelleğini temizler, IP adreslerinin temizliğini teyit eder ve ardından Discord'u güvenle başlatır.

---

### Hata 3: Antivirüs Yazılımının `WinDivert64.sys` Dosyasını Engellemesi (Yanlış Pozitif)
* **Belirti:** Windows Defender, Avast veya Kaspersky gibi antivirüsler `WinDivert.dll` veya `WinDivert64.sys` dosyasını `PUA:Win32/PacketFilter` veya `HackTool` olarak karantinaya alır.
* **Sebep:** WinDivert, açık kaynaklı meşru bir paket filtreleme kütüphanesidir. Ham ağ paketlerini yakalayabildiği için sezgisel tarayıcılar (heuristics) tarafından genel güvenlik politikası gereği şüpheli görülebilir.
* **Doğrulama:** Dosyanın resmi dijital imzasını PowerShell'den kontrol edin:
  ```powershell
  Get-AuthenticodeSignature .\WinDivert64.sys
  ```
  İmza durumunun **`Valid`** (Microsoft WHQL / Basil00 imzalı) olduğunu teyit edin.
* **Çözüm:** `dpibypass` klasörünü antivirüsünüzün Dışlama Listesine (Exclusions) ekleyin.

---

### Hata 4: "WinDivertOpen failed: The driver was blocked from loading (kod 1275 / 0x4FB)"
* **Belirti:** Sürücü yüklenirken 1275 veya 0x4FB hata kodu döner.
* **Sebep:** Windows 11 üzerinde "Çekirdek Yalıtımı / Bellek Bütünlüğü" (HVCI) veya "Microsoft Savunmasız Sürücü Engelleme Listesi" etkinleştirilmiştir.
* **Çözüm:**
  1. Windows Güvenliği -> **Cihaz Güvenliği** -> **Çekirdek yalıtım ayrıntıları** ekranını açın.
  2. Klasörünüzdeki `WinDivert64.sys` dosyasının resmi ve güncel **WinDivert 2.2.2-A** sürümü olduğundan emin olun.
  3. Dosyanın SHA-256 özetini resmi depodaki ile karşılaştırın.

---

### Hata 5: Port 8787 Çakışması
* **Belirti:** Konsolda `listen tcp 127.0.0.1:8787: bind: address already in use` hatası oluşur.
* **Sebep:** Önceki bir oturumdan kalan `dpibypass` işlemi veya başka bir yerel servis 8787 portunu kullanmaktadır.
* **Çözüm:**
  `stop-and-recover.bat` dosyasını çalıştırın veya PowerShell'den süreci sonlandırın:
  ```powershell
  Get-Process -Name "dpibypass" -ErrorAction SilentlyContinue | Stop-Process -Force
  ```
  Dilerseniz motoru farklı bir WebUI portuyla da başlatabilirsiniz:
  ```powershell
  .\dpibypass.exe run --webui 127.0.0.1:8989
  ```

---

### Hata 6: Roblox HTTP 403 veya Sonsuz Yeniden Bağlanma Hatası
* **Belirti:** Roblox istemcisi oyun sunucularına katılamaz veya bağlantı koptu uyarısı verir.
* **Sebep:** Roblox eşleştirme (matchmaking), varlık indirme ve telemetri için birden çok alan adı kullanır (`www.roblox.com`, `api.roblox.com`, `setup.rbxcdn.com`, `roblox.com`).
* **Çözüm:**
  `config.json` dosyasında `hosts_sync` bloğunun Roblox uç noktalarını içerdiğinden emin olun:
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
  `dpibypass recover` çalıştırıp ardından `start-bypass.bat` ile yeniden başlattığınızda hosts dosyası tüm Roblox uç noktalarıyla temiz biçimde senkronize edilecektir.

---

[← ISS Ayarlama Rehberi](ISS-Ayarlama-Rehberi) • [Ana Sayfa (Home)](Home) | [🇬🇧 English Version](Anti-Cheat-&-Troubleshooting)

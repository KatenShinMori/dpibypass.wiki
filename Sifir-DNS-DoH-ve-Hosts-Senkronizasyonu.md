[← Mimari ve Post-Quantum Bölme](Mimari-ve-Post-Quantum-Bolme) • [Ana Sayfa (Home)](Home) • [ISS Ayarlama Rehberi →](ISS-Ayarlama-Rehberi) | [🇬🇧 English Version](Zero-DNS-DoH-&-Hosts-Sync)

# Sıfır-DNS, DoH ve Windows Hosts Senkronizasyonu Derin İncelemesi

Bu doküman, `dpibypass` motorunun DNS müdahalelerini ve zehirlemelerini nasıl bertaraf ettiğini, servis sağlayıcı sinkhole (kara delik) tuzaklarını nasıl etkisiz kıldığını, üçüncü parti güvenlik yazılımlarıyla (Kaspersky vb.) WFP düzeyindeki uyumunu, yerleşik **Şeffaf DoH Köprüsü** mekanizmasını ve kısıtlı hizmetler için temiz alan adı çözümlemesini nasıl garanti altına aldığını açıklamaktadır.

---

## 1. Türkiye'de DNS Manipülasyonu ve Sansür Dinamikleri

Türkiye'deki internet servis sağlayıcıları, Discord ve Roblox gibi platformlara yönelik erişim engellerini iki kademeli olarak uygular: **Şeffaf UDP 53 Portu Yönlendirmesi (DNS Hijacking)** ve **DNS Sinkhole Enjeksiyonu**.

```text
Standart DNS Sorgu Akışı:
[İstemci] --- UDP:53 "discord.com" ---> [ISS Ağ Geçidi] (Sorguyu Kaçırır) ---> [ISS Sinkhole Sunucusu]
                                                                                     |
[İstemci] <--- Enjekte Edilen Yanıt: 195.175.254.2 (Türk Telekom / BTK Sinkhole) ---+
```

### Kritik Risk: Chromium HostCache Zehirlenmesi
Modern masaüstü yazılımları — başta Electron/Chromium altyapısını kullanan Discord masaüstü istemcisi olmak üzere — bellek içinde çalışan dahili bir **HostCache** (Alan Adı Önbelleği) tutar.

Eğer sistem DNS çözümleyicisi zehirlenmiş durumdayken Discord çalıştırılırsa:
1. Discord `updates.discord.com` adresini sorgular ve cevap olarak BTK/ISS sinkhole IP'sini (`195.175.254.2`) alır.
2. Bu sahte IP adresi doğrudan Chromium'un bellek içi HostCache tablosuna yazılır.
3. Kullanıcı sonradan bir VPN veya DPI bypass açsa dahi, Discord istemcisi süreç tamamen görev yöneticisinden kapatılana kadar ısrarla `195.175.254.2` adresine bağlanmaya çalışır.
4. İstemci **"Güncellemeler denetleniyor..."** (Checking for updates...) veya **"Bağlanıyor..."** ekranında sonsuz döngüye girerek açılmaz.

---

## 2. Sıfır-DNS Önyüklemeli Şeffaf DoH Köprüsü (Zero-DNS Bootstrap DoH)

Bypass motoru başlatılmadan önce sistemin yerel DNS çözümleyicilerinin zaten zehirlenmiş veya engellenmiş olabileceği göz önüne alınarak, `dpibypass` yerel işletim sistemi çözümleyicilerine asla güvenmez. `internal/dnsdoh/client.go` içerisinde **Sıfır-DNS Önyüklemeli Şeffaf DoH Köprüsü** barındırır.

### Sabit Anycast HTTPS Uç Noktaları
DoH istemcisi, `cloudflare-dns.com` veya `dns.google` alan adlarının IP adreslerini bulmak için standart sistem DNS sorgusu yapmak yerine, doğrudan sabitlenmiş global Anycast IPv4 adreslerine HTTPS üzerinden bağlanır:
* **Cloudflare DoH:** `https://1.1.1.1/dns-query` ve `https://1.0.0.1/dns-query` (Host: `cloudflare-dns.com`)
* **Google DoH:** `https://8.8.8.8/dns-query` ve `https://8.8.4.4/dns-query` (Host: `dns.google`)

```go
// İşletim sistemi DNS çözümleyicisini kesin olarak yasaklayan yalıtılmış çevirici (dialer)
dialer := &net.Dialer{
    Timeout:   timeout,
    KeepAlive: 30 * time.Second,
    Resolver: &net.Resolver{
        PreferGo: true,
        Dial: func(ctx context.Context, network, address string) (net.Conn, error) {
            return nil, errors.New("DoH istemcisi kesinlikle işletim sistemi DNS'ini çağırmaz")
        },
    },
}

// OS DNS sorgusu yapmadan doğrudan Anycast IP'sine bağlan
targetAddr := net.JoinHostPort(bootstrapIP, port) // Örn: "1.1.1.1:443"
conn, err := dialer.DialContext(ctx, "tcp", targetAddr)

// Resmi uç nokta alan adına karşı katı TLS sertifika doğrulaması
tlsConfig := &tls.Config{
    ServerName:         host,  // Örn: "cloudflare-dns.com"
    InsecureSkipVerify: false, // Windows / Mozilla Kök Sertifika Yetkilileri ile tam doğrulama
    MinVersion:         tls.VersionTLS12,
}
```

Bu mimari sayesinde:
1. Önyükleme sırasında ağa tek bir şifresiz UDP port 53 paketi dahi çıkmaz.
2. TLS sertifika doğrulaması tavizsiz biçimde korunur (Ortadaki Adam / MITM saldırıları engellenir).
3. Yerel ağdaki tüm DNS altyapısı çökmüş veya engellenmiş olsa dahi temiz Discord/Roblox IP'leri güvenle çekilir.

---

## 3. Otomatik Windows `hosts` Senkronizasyonu

`dpibypass` tel düzeyinde UDP port 53 paketlerini anlık olarak yakalayıp DoH'a yönlendirse de, Windows ortamında Chromium HostCache zehirlenmesine karşı en dayanıklı ve kesin çözüm sistem `hosts` dosyasıdır (`C:\Windows\System32\drivers\etc\hosts`).

Windows WinSock API'si (`GetAddrInfoW`), herhangi bir ağ DNS sorgusu başlatmadan önce **ilk olarak `hosts` dosyasını** kontrol eder. Temiz IP adresleri doğrudan `hosts` dosyasına yazıldığında, Chromium ve Discord sıfır ağ gecikmesiyle ve ağa tek bir sorgu göndermeden doğru IP adreslerine bağlanır.

### Yönetilen Blok İmleri
`internal/dnsdoh/hosts_sync.go` bileşeni, `hosts` dosyası içerisinde açık ve net şekilde sınırlandırılmış bir bloğu yönetir:

```text
# BEGIN DPIBYPASS MANAGED HOSTS
162.159.135.232 discord.com
162.159.135.232 updates.discord.com
162.159.135.232 gateway.discord.gg
162.159.130.233 cdn.discordapp.com
128.116.114.3 www.roblox.com
# END DPIBYPASS MANAGED HOSTS
```

### Güvenlik ve Bütünlük Garantileri
1. **İşlem Öncesi Otomatik Yedekleme:** `hosts` dosyası üzerinde herhangi bir değişiklik yapılmadan önce orijinal dosya şu konuma yedeklenir:
   `C:\Windows\System32\drivers\etc\hosts.dpibypass.bak`
2. **Kullanıcı Kayıtlarının Korunması:** Kullanıcının `# BEGIN / # END` imleri dışında kalan mevcut tüm özel kayıtları (geliştirme ortamları, yerel sunucular vb.) aynen korunur.
3. **Atomik Dosya Yazımı:** Değişiklikler önce geçici bir dosyaya (`hosts.tmp.*`) yazılır ve ardından işletim sistemi düzeyinde atomik olarak yeniden adlandırılır. Böylece elektrik kesintisi veya ani kapanmalarda `hosts` dosyasının bozulması engellenir.
4. **Temiz Geri Alma:** `dpibypass recover` veya `stop-and-recover.bat` çalıştırıldığında bu blok tamamen kaldırılır ve Windows DNS önbelleği anında temizlenir (`ipconfig /flushdns`).

---

## 4. Kaspersky ve Antivirüs WFP `impostor` Çakışmasının Çözümü

Windows üzerinde çalışan paket yakalama motorlarının karşılaştığı en büyük engellerden biri, üçüncü parti antivirüs yazılımlarının (Kaspersky Internet Security, ESET, Bitdefender vb.) ağ filtreleme sürücüleridir.

### Windows Filtering Platform (WFP) Çakışması
Güvenlik yazılımları, DNS sorgularını (UDP 53) zararlı yazılımlara karşı denetlemek için sisteme kendi WFP çağrı sürücülerini (callout driver) kurar. Antivirüs paketi inceleyip temiz bulduğunda, paketi yeniden ağ yığınına geri enjekte eder (re-inject).

WinDivert, başka bir WFP çağrı sürücüsü tarafından ağa yeniden bırakılan tüm paketleri **`Impostor`** bayrağıyla işaretler (`impostor == true`).

```text
[Tarayıcı / Discord] --- DNS Sorgusu ---> [Kaspersky WFP Sürücüsü] (Paketi İnceler)
                                                      |
                                                      v
                                        Paketi ağ yığınına geri enjekte eder
                                                      |
                                                      v
                                        WinDivert Sürücüsü (Bayrak: Impostor=TRUE)
```

Eğer bir WinDivert filtre dizesi standart olarak şu şekilde tanımlanırsa:
```text
outbound and !impostor and udp.DstPort == 53   <-- KRİTİK HATA!
```
`impostor` değeri doğru (true) olduğu için WinDivert bu paketi yok sayar! Sonuç olarak DNS sorgusu **Şeffaf DoH Köprüsünü** tamamen pas geçerek ISS ağ geçidine ulaşır ve zehirlenir.

### `dpibypass` Mimarisiyle Kesin Çözüm
`internal/divert/types_windows.go` dosyasında `FilterOutboundWithDNS` filtresi, UDP port 53'ü `!impostor` şartından tamamen muaf tutar ve ek olarak TCP port 53'ü de kapsar:

```go
FilterOutboundWithDNS = "outbound and !loopback and ((udp and udp.DstPort == 53) or (!impostor and ((ip and tcp and (ip.DstAddr == 195.175.254.2 or tcp.DstPort == 53 or ((ip.DstAddr != 1.1.1.1 and ip.DstAddr != 1.0.0.1 and ip.DstAddr != 8.8.8.8 and ip.DstAddr != 8.8.4.4) and (tcp.DstPort == 80 or tcp.DstPort == 443) and tcp.PayloadLength > 0))) or (ipv6 and tcp and (((tcp.DstPort == 80 or tcp.DstPort == 443) and (tcp.Syn or tcp.PayloadLength > 0)) or tcp.DstPort == 53)) or (udp and udp.DstPort == 443))))"
```

Mantıksal yapıda `(udp and udp.DstPort == 53)` ifadesi `impostor` bayrağından bağımsız kılındığı için, Kaspersky veya ESET paketi inceleyip yeniden bassa dahi `dpibypass` **Çekirdek Ağ Sürücüsü** DNS paketini güvenle yakalar. Ayrıca TCP 53 desteği, RFC 7766 TCP DNS geri dönüşlerinin de sansüre sızmasını engeller.

---

## 5. Gelen TCP `RST+ACK` Sinkhole Koruyucusu (`195.175.254.2`)

DoH ve `hosts` eşitlemesi aktif olsa bile, arka planda çalışan bazı süreçler veya daha önce açılmış soketler ISS sinkhole IP'sine (`195.175.254.2`) bağlanmaya çalışabilir.

Bir istemci `195.175.254.2` adresine bağlandığında:
* Bağlantı ya 30–60 saniye boyunca zaman aşımını (timeout) bekleyerek kilitlenir,
* Ya da servis sağlayıcının mahkeme kararı uyarı sayfasına düşer.

`dpibypass`, `internal/divert/harness.go` içerisinde aktif bir **Sinkhole Önleyici (Sinkhole Killer)** çalıştırır:

```text
[Discord / İstemci] --- TCP SYN -> 195.175.254.2 ---> [WinDivert Motoru]
                                                               |
                                   1. Giden paketi imha et     |
                                   2. DNS önbellek temizliğini tetikle
                                   3. Gelen sahte TCP RST+ACK sentezle
                                                               v
[Discord / İstemci] <--- Gelen TCP RST+ACK (195.175.254.2'den gelmiş gibi)
        |
Soket anında WSAECONNRESET hatası alır!
Uygulama beklemeden soketi kapatır ve DoH / hosts üzerinden temiz IP'ye yeniden bağlanır.
```

### Paket Sentezi: `SynthesizeInboundTCPRSTPacket`
`internal/packetlab/ipv4_tcp.go` dosyasında uygulanan sentez mekanizması:

```go
func SynthesizeInboundTCPRSTPacket(origPacket []byte) ([]byte, error) {
    // 1. Kaynak ve Hedef IP adresleri ters çevrilir
    srcIP := origPacket[16:20] // 195.175.254.2 Kaynak IP olur
    dstIP := origPacket[12:16] // İstemcinin yerel IP'si Hedef IP olur

    // 2. Kaynak ve Hedef Portlar ters çevrilir
    srcPort := binary.BigEndian.Uint16(origPacket[ihl+2 : ihl+4]) // Orijinal DstPort -> SrcPort
    dstPort := binary.BigEndian.Uint16(origPacket[ihl : ihl+2])   // Orijinal SrcPort -> DstPort

    // 3. RFC 793 Sıra ve Onay (Seq/Ack) Matematiği
    origSeq := binary.BigEndian.Uint32(origPacket[ihl+4 : ihl+8])
    origAck := binary.BigEndian.Uint32(origPacket[ihl+8 : ihl+12])

    ackInc := uint32(1)
    if payloadLen > 1 {
        ackInc = uint32(payloadLen)
    }

    return BuildIPv4TCPPacket(PacketConfig{
        SrcIP:    srcIP,
        DstIP:    dstIP,
        SrcPort:  srcPort,
        DstPort:  dstPort,
        SeqNum:   origAck,
        AckNum:   origSeq + ackInc,
        TCPFlags: TCPFlagRST | TCPFlagACK,
    })
}
```

Uygulamanın işletim sistemi soketi anında `WSAECONNRESET` hatası alır, takılı kalan soket milisaniyeler içinde çöpe atılır ve istemci DoH/hosts üzerinden gelen temiz Discord uç noktalarına sorunsuzca bağlanır.

---

## 6. IPv6 Happy Eyeballs Gecikmelerinin Önlenmesi (RFC 8305)

Türkiye'deki bireysel genişbant internet sağlayıcılarında IPv6 altyapısı sıklıkla eksik, hatalı veya sansür filtreleri tarafından rastgele paket düşürecek şekilde yapılandırılmıştır. RFC 8305 ("Happy Eyeballs") standardını uygulayan modern uygulamalar, IPv6 ve IPv4 bağlantılarını eşzamanlı olarak başlatmaya çalışır.

Eğer ISS IPv6 paketlerini cevapsız bırakırsa veya sansür orta kutusunda takılırsa, kullanıcılar her bağlantıda 250–300 ms gecikme (lag) yaşar ya da ses odalarına hiç bağlanamaz.

`dpibypass`, bu gecikmeleri iki adımlı bir mimariyle önler:
1. **IPv6 DNS `NODATA` Sentezi:** Hedef alan adları için gelen `AAAA` (IPv6) DNS sorguları yakalandığında, motor istemciye anında boş bir `NODATA` yanıtı döner.
2. **Giden IPv6 TCP SYN Paketlerinin Bastırılması:** `FilterOutboundProduction` kuralı dahilinde, port 80 ve 443'e giden IPv6 TCP SYN paketleri **Çekirdek Ağ Sürücüsü** tarafından yakalanarak düşürülür (`ActionDropIPv6TCP`).

Böylece işletim sisteminin Happy Eyeballs mekanizması hiçbir gecikme yaşamadan doğrudan tam korumalı IPv4 rotasını seçer ve kesintisiz bağlantı sağlanır.

---

[← Mimari ve Post-Quantum Bölme](Mimari-ve-Post-Quantum-Bolme) • [Ana Sayfa (Home)](Home) • [ISS Ayarlama Rehberi →](ISS-Ayarlama-Rehberi) | [🇬🇧 English Version](Zero-DNS-DoH-&-Hosts-Sync)

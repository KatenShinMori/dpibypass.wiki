[← Ana Sayfa (Home)](Home) • [Sıfır-DNS, DoH ve Hosts Senkronizasyonu →](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu) | [🇬🇧 English Version](Architecture-&-Post-Quantum-Splitting)

# Mimari ve Kuantum-Sonrası (Post-Quantum) Paket Bölme Derin İncelemesi

Bu teknik doküman, `dpibypass` bünyesinde uygulanan tel düzeyindeki atlatma mimarisini, saf Go (Zero CGO) **Çekirdek Ağ Sürücüsü** kancasını, Windows Büyük Gönderim Boşaltması (LSO/TSO) arabellek mekanizmasını, Hibrit Kuantum-Sonrası TLS 1.3 çoklu paket parçalanmasını, **Sırasız Bölümleme** (out-of-order segmentation) tekniğini ve düşük TTL ile **Sahte Paket Enjeksiyonu** (fake packet injection middlebox poisoning) yöntemlerini tüm ayrıntılarıyla incelemektedir.

---

## 1. Saf Go WinDivert ABI Bağlantısı ve Çekirdek Ağ Sürücüsü (Sıfır CGO)

Birçok Windows paket yakalama aracı, `WinDivert.dll` kütüphanesiyle iletişim kurabilmek için C/C++ veya CGO köprülerine ihtiyaç duyar. `dpibypass`, CGO mekanizmasını tamamen dışlayarak Go standart kütüphanesinin yerel `syscall` yeteneklerini ve Windows x64 ABI yapılarını doğrudan kullanır.

### Neden Sıfır CGO (Zero CGO)?
* **MinGW/GCC Bağımlılığının Ortadan Kalkması:** Proje, üçüncü parti harici bir C derleyicisine ihtiyaç duymadan standart `go build` komutuyla derlenir. Bu sayede taşınabilir, kararlı ve yaklaşık 8 MB boyutunda minimal bir ikili dosya (binary) elde edilir.
* **Doğrudan Goroutine Entegrasyonu:** Paket yakalama ve işleme döngüleri doğrudan Go çalışma zamanı (runtime) üzerinde çalışır. Bu yapı; yüksek eşzamanlılık (concurrency), atomik sayaçlar ve Go `context.Context` ile yapılandırılmış temiz kapanma (graceful shutdown) olanağı sağlar.
* **Sıfır Çalışma Zamanı Ek Yükü:** **Çekirdek Ağ Sürücüsünün** dışa aktardığı giriş noktaları (`WinDivertOpen`, `WinDivertRecv`, `WinDivertSend`, `WinDivertClose`, `WinDivertSetParam`), `syscall.LazyProc` aracılığıyla x64 kayıtçılarından (registers) doğrudan çağrılır (`internal/divert/divert_windows.go`).

### WinDivert Yakalama Mimarisi
`WinDivert64.sys` **Çekirdek Ağ Sürücüsü**, Windows Filtreleme Platformu (WFP - Windows Filtering Platform) üzerinde bir çağrı kancası (callout) oluşturur. `internal/divert/types_windows.go` dosyasında tanımlanan üretim filtre dizesi şöyledir:

```go
FilterOutboundProduction = "outbound and !impostor and !loopback and ((ip and tcp and (ip.DstAddr == 195.175.254.2 or ((ip.DstAddr != 1.1.1.1 and ip.DstAddr != 1.0.0.1 and ip.DstAddr != 8.8.8.8 and ip.DstAddr != 8.8.4.4) and (tcp.DstPort == 80 or tcp.DstPort == 443) and tcp.PayloadLength > 0))) or (ipv6 and tcp and (tcp.DstPort == 80 or tcp.DstPort == 443) and (tcp.Syn or tcp.PayloadLength > 0)) or (udp and udp.DstPort == 443))"
```

### 64 KiB LSO / TSO Arabellek Yönetimi
Modern ağ kartları (NIC), işlemci yükünü azaltmak amacıyla **Büyük Gönderim Boşaltması (LSO - Large Send Offload)** veya **TCP Segmentasyon Boşaltması (TSO)** teknolojilerini kullanır. Windows TCP/IP yığını, giden veriyi anında MTU boyutunda paketlere bölmek yerine, **65.535 bayta** (64 KiB) varan devasa paket bloklarını doğrudan WFP katmanına aktarır; paketleme donanım düzeyinde NIC üzerinde tamamlanır.

Eğer paket yakalama kancasında geleneksel 1500 baytlık MTU arabelleği ayrılırsa, `WinDivertRecv` fonksiyonu `ERROR_INSUFFICIENT_BUFFER` (Windows hata kodu `0x7A`) hatasıyla çöker. Bu durum paketlerin düşmesine, bağlantıların kopmasına ve internetin kilitlenmesine neden olur.

`dpibypass`, bu problemi her iş parçacığı (goroutine) için **65.535 baytlık tam kapasite arabellek** tahsis ederek kökten çözer:
```go
const MaxPacketSize = 65535

buffer := make([]byte, MaxPacketSize)
recvLen, err := divert.Recv(handle, buffer, &addr)
```
Gelen bir LSO paketi TLS ClientHello içerdiğinde, `dpibypass` bu devasa bloğu tel üzerinde güvenle taşınabilecek sınırlı parçalara alt-segmentasyon (subsegmentation) uygulayarak böler ve ağa geri basar.

---

## 2. Kuantum-Sonrası (Post-Quantum) TLS 1.3 Meydan Okuması (`X25519MLKEM768`)

### El Sıkışma Boyutunun Patlaması
Modern web tarayıcıları ve Chromium/Electron tabanlı masaüstü uygulamaları (başta Discord desktop olmak üzere), hibrit kuantum-sonrası anahtar değişim algoritmalarını varsayılan olarak devreye almıştır. Bunların başında **`X25519MLKEM768`** (klasik eliptik eğri X25519 ile kafes tabanlı ML-KEM-768 / Kyber algoritmasının birleşimi) gelir.

```text
Klasik TLS 1.3 ClientHello (Yalnızca X25519):
+--------------------------------------------------------+
| TLS Record Header (5B) | Handshake (yaklaşık 512 bayt) |  <= Toplam: ~517 bayt
+--------------------------------------------------------+
Tek bir TCP segmentinin içine rahatça sığar (MTU 1500).

Kuantum-Sonrası TLS 1.3 ClientHello (X25519MLKEM768):
+------------------------------------------------------------------------------------+
| TLS Record (5B) | Uzantılar + Kyber Anahtar Paylaşımı (1.184B) | Handshake: ~1.900+ bayt |
+------------------------------------------------------------------------------------+
Standart Ethernet MSS (1460 bayt) sınırını AŞAR!
```

### Paket 1 ve Paket 2 Olarak Önceden Ayrışma
ClientHello verisi Maksimum Segment Boyutunu (MSS ~1460 bayt) aştığı için, Windows TCP yığını tek bir mantıksal TLS kaydını ağ kablosuna vermeden önce **ardışık iki TCP paketine** böler:

* **Paket 1 (~1440 bayt):** 5 baytlık TLS Kayıt Başlığı (`0x16 0x03 0x01/0x03`), Handshake Başlığı (`0x01` ClientHello), Session ID, Şifre Paketleri (Cipher Suites) ve TLS Uzantılar bloğunun başlangıcını (büyük kuantum-sonrası anahtar paylaşımlarını) içerir.
* **Paket 2 (~400–600 bayt):** TLS Uzantılar bloğunun kalan kısmını içerir.

### Uzantı Sıralaması Tuzağı (Extension Permutation)
RFC 8446 standardı ve Chromium'un TLS parmak izi gizleme (fingerprint randomization) mekanizması uyarınca, TLS uzantılarının sırası her bağlantıda karıştırılır. Çoğu zaman **`server_name` (SNI)** uzantısı, uzantı listesinin en sonuna denk gelir. Bu durum, düz metin halindeki alan adının (örneğin `discord.com`) tamamen **Paket 2**'nin içine düşmesine neden olur!

```text
Paket 1: [IP/TCP Başlığı] [0x16 0x03 0x01 ... KeyShare (ML-KEM-768) ...] (SNI YOK!)
Paket 2: [IP/TCP Başlığı] [... ServerName Uzantısı: "discord.com" ...] (HAM YÜK - TLS BAŞLIĞI YOK!)
```

### İlkel DPI Atlatma Araçlarının Çöküşü
Geleneksel DPI atlatma araçları, yalnızca TLS el sıkışma imzasını (`0x16 0x03 0x01`) taşıyan paketleri inceler. Paket 2 ağa ulaştığında, ilkel araçlar paketin başında TLS başlığı göremediği için onu "sıradan veri akışı" kabul ederek hiçbir bölme uygulamadan doğrudan geçirir.

İnternet servis sağlayıcısının DPI kutusu ise durum tablosunda ardışık iki TCP segmentini birleştirir, Paket 2'nin içindeki bölümlenmemiş SNI'yi anında okur ve bağlantıyı ya `RST` paketi basarak keser ya da sessizce düşürür!

---

## 3. TCP Sıra Devamlılığı Takibi (`pqPacketTracker`)

`dpibypass`, bu sorunu bertaraf etmek için `internal/divert/harness.go` içerisinde durum bilgisi tutan (stateful) bir TCP sıra devamlılık takipçisi uygular.

### Sıra Takip Akış Şeması

```text
       Windows TCP Yığını                         dpibypass Motoru                       ISS DPI Kutusu
               |                                           |                                    |
(Paket 1)     |--- TCP [Seq: 1000, Len: 1440] ----------->|                                    |
               |    TLS Handshake Bildirimi: 1920B        |                                    |
               |    1920 > 1440 -> Çoklu Paket Tespit!    |                                    |
               |    Kayıt: NextSeq = 1000 + 1440 = 2440   |                                    |
               |    pqTracker.Record(akış, 2440)          |                                    |
               |                                           |--- Sahte Paket (TTL 4) ----------->| (DPI zehirlendi)
               |                                           |--- Paket 1 (Doğrudan geçiş) ------>|
               |                                           |                                    |
(Paket 2)     |--- TCP [Seq: 2440, Len: 480] ------------>|                                    |
               |    MatchAndRemove(akış, 2440) == DOĞRU   |                                    |
               |    tlsparse.FindContinuationSNI(yük)     |                                    |
               |    Bulunan SNI: "discord.com"            |                                    |
               |    'sni-mid' noktasından böl             |                                    |
               |                                           |--- Sahte Paket 2 (TTL 4) ---------->|
               |                                           |--- Segment 2B (Sırasız önce) ----->| (DPI şaşırdı)
               |                                           |--- Segment 2A -------------------->|
```

### Takipçinin Çalışma Mantığı
Paket 1 yakalandığında:
```go
declaredRecLen := 5 + int(binary.BigEndian.Uint16(payload[3:5]))
if declaredRecLen > len(payload) && h.pqTracker != nil {
    if flowKey, ok := ExtractIPv4TCPFlowKey(packet); ok {
        nextSeq := flowKey.SeqNum + uint32(len(payload))
        h.pqTracker.Record(flowKey.SrcIP, flowKey.DstIP, flowKey.SrcPort, flowKey.DstPort, nextSeq)
    }
}
```

Ardından 443 hedef portuna gelen sonraki paketlerde, hızlı yol denetiminden önce takip kontrolü yapılır:
```go
if dstPort == 443 && h.pqTracker.MatchAndRemove(srcIP, dstIP, srcPort, dstPort, seqNum) {
    return h.handlePacket2Fragmentation(packet, addr, ihl+tcpDataOffset, sender)
}
```
Eğer 4'lü demet (Kaynak IP, Hedef IP, Kaynak Port, Hedef Port) ve `SeqNum`, beklenen `nextSeq` ile eşleşirse, `dpibypass` paketi doğrudan `handlePacket2Fragmentation` fonksiyonuna yönlendirir. Böylece Paket 2, başında TLS başlığı olmasa dahi kesin olarak desenkronize edilir ve bölünür.

---

## 4. `sni-mid` Sırasız Bölümleme (Out-of-Order Splitting)

SNI alan adını taşıyan paket (ister Paket 1 ister Paket 2 olsun) yakalandığında, `dpibypass` alan adının ofsetini `internal/tlsparse` paketiyle tam olarak belirler ve akışı **Sırasız Bölümleme** tekniğiyle ikiye ayırır.

### Devam Segmentinde SNI Ayrıştırma
`tlsparse.FindContinuationSNI(payload)`, devam segmentini tarayarak `0x0000` (Server Name Indication) TLS uzantı tipini bulur. Tespit edildiğinde, alan adı dizesinin tam ortasını hesaplar:

```text
Alan Adı:    "d  i  s  c  o  r  d  .  c  o  m"
Ofset:       [0][1][2][3][4][5][6][7][8][9][10]
Bölme Noktası:            ^ (sni-mid bölme noktası)
Segment 1:   ... "disco"
Segment 2:   "rd.com" ...
```

### Sırasız Bölümleme Enjeksiyon Sırası
`packetlab.SplitIPv4TCPPacket(packet, splitOffset)`, orijinal IP paketini geçerli iki bağımsız TCP segmentine böler; IP Total Length, TCP Sequence Number değerlerini yeniden hesaplar ve RFC 791 / RFC 793 sağlama toplamlarını (checksum) günceller.

Motor, parçaları tel üzerine **Segment 2'yi Segment 1'den ÖNCE** göndererek enjekte eder:
1. **Segment 2 Gönderilir:** Daha yüksek TCP sıra numarasına sahip olan ve `"rd.com"` parçasını taşıyan segment.
2. *(İsteğe bağlı paket arası gecikme: 1–2 ms)*.
3. **Segment 1 Gönderilir:** Daha düşük TCP sıra numarasına sahip olan ve `"disco"` parçasını taşıyan segment.

### Sırasız Bölümleme Neden DPI'ı Atlatır?
* **Doğrusal Akış İncelemesinin Kırılması:** ISS DPI donanımları, kabin başına 100+ Gbps veri işleyen yüksek hızlı donanımlardır. Milyonlarca anlık akış için devasa TCP birleştirme (reassembly) kuyrukları ayıramazlar.
* **İmza Eşleştirme Başarısızlığı:** Segment 2 hatta ilk geldiğinde, DPI donanımı paketin yükünü inceler. Başında ne geçerli bir TLS ClientHello başlığı ne de anlamlı bir alan adı bulamaz; akışı incelenmeye değer görmeyerek geçer.
* **Hedef Sunucu Tarafında Kusursuz Birleştirme:** Gerçek hedef sunucu (Discord / Cloudflare edge), RFC 793 standardına tam uyumlu tam teşekküllü bir TCP yığınına sahiptir. Segment 2'yi alma arabelleğinde tutar, ardından gelen Segment 1 ile birleştirerek TLS 1.3 el sıkışmasını eksiksiz tamamlar.

---

## 5. MTU Sınırlaması (`MaxSegmentPayload = 1400` Clamping)

TCP paketleri parçalanırken veya değiştirilirken, ortaya çıkan segmentlerin yol MTU (Path MTU) değerini aşmaması kritik önem taşır. Standart Ethernet MTU değeri 1500 bayttır; ancak Türkiye'de Türk Telekom ve Superonline altyapısında yaygın kullanılan PPPoE bağlantıları 8 baytlık ek başlık getirerek MTU'yu 1492'ye düşürür. Tünel ve VPN arayüzleri ise MTU'yu 1420–1440 bayt seviyesine çeker.

Eğer parçalanmış bir segment `Don't Fragment (DF)` bayrağı etkinken yol MTU'sunu aşarsa, yönlendiriciler paketi düşürür ve `ICMP Fragmentation Needed` mesajı üretir; bu da bağlantının donmasına sebep olur.

`dpibypass`, paket boyutlarını kesin sınırlar içinde tutar:
```go
const MaxSegmentPayload = 1400

seg2List, _ := packetlab.SubsegmentIPv4TCPPacket(seg2, packetlab.MaxSegmentPayload)
seg1List, _ := packetlab.SubsegmentIPv4TCPPacket(seg1, packetlab.MaxSegmentPayload)
```
Yükü 1400 baytı aşan herhangi bir segment, ağa sürülmeden önce otomatik olarak standartlara uygun alt segmentlere bölünür.

---

## 6. Düşük TTL ile Sahte Paket Enjeksiyonu (Fake Packet Poisoning)

Sırasız paketleri de yeniden birleştirebilen daha gelişmiş ISS DPI kutularına karşı `dpibypass`, **Sırasız Bölümleme** tekniğini **Düşük TTL'li Sahte Paket Enjeksiyonu** ile birleştirir.

```text
İstemci (Bilgisayar)               ISS DPI Kutusu (4. Sekme)                  Hedef Sunucu (12. Sekme)
   |                                          |                                        |
   |--- Sahte ClientHello (TTL=4) ----------->| [Durum Tablosu Zehirlendi]             |
   |    (SNI: "www.example.com")              |                                        |
   |                                          X (TTL 0'a düştü -> Paket DÜŞÜRÜLDÜ!)    |
   |                                                                                   |
   |--- Gerçek Segment 2 (TTL=64, Seq 1050) ->| [Yinelenen/Çöp paket sanıldı] -------->|
   |--- Gerçek Segment 1 (TTL=64, Seq 1000) ->| [DPI atlandı] ------------------------>|
   |                                                                                   |
   |                                                               [Akış Birleştirildi]|
   |                                                               [TLS 1.3 Kuruldu]   |
```

### Sahte Paket Enjeksiyonu Sentezinin Ayrıntıları
`packetlab.SynthesizeFakeIPv4TCPPacket` fonksiyonu aracılığıyla:
1. **Birebir Aynı 4'lü Demet:** Gerçek bağlantının Kaynak IP, Hedef IP, Kaynak Port ve Hedef Port bilgileri kullanılır.
2. **Birebir Aynı TCP Sıra Numarası:** Desenkronize edilen gerçek segmentin tam sıra numarası atanır.
3. **Zararsız İçerik:** İçerisine masum bir alan adı (örneğin `www.example.com`) yerleştirilmiş sentetik bir TLS ClientHello yazılır.
4. **Düşük Atlama Sayısı (TTL):** IPv4 TTL alanı genellikle `3` veya `4` olarak ayarlanır.

Sahte paket, 3. veya 4. sekmede yer alan ISS DPI kutusuna ulaşır; DPI kutusu zararsız alan adını görüp akışı "temiz" olarak etiketler. Sahte paket hemen bir sonraki yönlendiricide TTL=0 olduğu için imha edilir ve gerçek Discord sunucusuna asla varmaz. Arkasından gelen normal TTL'li (64) gerçek parçalar ise DPI kutusunu zahmetsizce geçerek sunucuya ulaşır.

### Desteklenen Tel Düzeyi Evasion Profilleri
* **`ttl`:** Düşük TTL'li sahte paket ve ardından sırasız gerçek segmentler (**Sahte Paket Enjeksiyonu**).
* **`wrong-chksum`:** Bozuk RFC 793 TCP sağlama toplamına sahip sahte paket. Sağlama toplamını kontrol etmeyen DPI cihazları paketi kabul eder; gerçek sunucu işletim sistemi ise paketi varışta çöpe atar.
* **`both`:** Hem düşük TTL hem de bozuk checksum bir arada uygulanır.
* **`multi-ttl`:** Eşit Maliyetli Çoklu Yol (ECMP) yönlendirme dalgalanmalarına karşı ardışık iki farklı TTL (örneğin TTL 4 ve TTL 3) ile çift sahte paket gönderilir.

---

[← Ana Sayfa (Home)](Home) • [Sıfır-DNS, DoH ve Hosts Senkronizasyonu →](Sifir-DNS-DoH-ve-Hosts-Senkronizasyonu) | [🇬🇧 English Version](Architecture-&-Post-Quantum-Splitting)

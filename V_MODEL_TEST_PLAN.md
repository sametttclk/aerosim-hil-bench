# V_MODEL_TEST_PLAN.md — Sistem Gereksinimleri, RTM ve V-Model Doğrulama Planı

> **Belge Durumu:** Faz 0 (Doğrulama Temel Çizgisi / Verification Baseline)  
> **Proje:** `aerosim-hil-bench`  
> **Standart Yaklaşımı:** Savunma ve Havacılık V-Model Sistem Mühendisliği (DO-178C / IEEE 29148 esinli izlenebilirlik disiplini)  
> **İlgili Belgeler:** [PROJECT.md](PROJECT.md) | [README.md](README.md) | [ARCHITECTURE.md](ARCHITECTURE.md)

---

## 1. V-Model Doğrulama Stratejisi

`aerosim-hil-bench` projesinde her sistem gereksinimi sol kolda mimari ve alt sistem tasarımına dönüştürülür, sağ kolda ise birim, entegrasyon ve uçtan uca HIL doğrulama testleriyle sayısal olarak kanıtlanır.

```mermaid
flowchart TB
    subgraph LEFT["Tasarım ve Ayrıştırma (Sol Kol)"]
        R["Sistem Gereksinimleri<br/>(SYS-REQ-01..10)"]
        A["Sistem & C4 Mimarisi<br/>(ARCHITECTURE.md)"]
        D["Alt Sistem Tasarımı<br/>(Simulink, C++17, C#, Python)"]
        R --> A --> D
    end

    subgraph BOT["Gerçekleştirim"]
        IMPL["Kodlama & Model Oluşturma<br/>(Faz 1 – Faz 4)"]
    end

    subgraph RIGHT["Doğrulama ve Geçerleme (Sağ Kol)"]
        UT["Birim Testleri<br/>(GoogleTest, xUnit, pytest)"]
        IT["Entegrasyon & Protokol Testleri<br/>(ABI Parite, CRC, Fault Injection)"]
        ST["Sistem & HIL Kabul Testleri<br/>(TC-01..12 & Otomatik V-Model Raporu)"]
        UT --> IT --> ST
    end

    D --> IMPL --> UT
    R -. "RTM Doğrulama" .- ST
    A -. "Arayüz Doğrulama" .- IT
    D -. "Birim Doğrulama" .- UT
```

---

## 2. Sistem Gereksinimleri (`SYS-REQ-01` .. `SYS-REQ-10`)

| Req ID | Kategori | Gereksinim Tanımı | Sayısal Kabul Kriteri | Öncelik | Doğrulama Yöntemi |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **`SYS-REQ-01`** | Uçuş Fiziği | MATLAB/Simulink uçuş modeli, 3-DOF ve 6-DOF sabit/döner kanatlı İHA kinematik ve dinamiklerini NED/Gövde çerçevelerinde sabit adımlı `ode4` (RK4) çözücüsü ile simüle etmelidir. | $\Delta t = 10.0\text{ ms}$ ($100\text{ Hz}$) sabit adım; sayısal sapma/NaN yok; Euler ve konum kinematikleri fiziksel sınırlar içinde. | Kritik | Test + Analiz |
| **`SYS-REQ-02`** | Otopilot Kontrol | PID otopilot döngüsü nominal koşullarda yuvarlanma ($\phi$), yunuslama ($\theta$), irtifa ($h$) ve hava hızı ($V_a$) komutlarını kararlı biçimde takip etmelidir. | Kalıcı durum hatası $\le 2\%$, maksimum aşım (overshoot) $\le 15\%$, yerleşme süresi (settling time) $\le 5.0\text{ s}$. | Kritik | Test + Analiz |
| **`SYS-REQ-03`** | Gerçek Zamanlılık | C++17 HIL Köprüsü ana telemetri döngüsünü $100\text{ Hz}$ frekansında deterministik zamanlama ve sıcak yolda sıfır dinamik bellek tahsisi ile yürütmelidir. | Ortalama frekans $100.0 \pm 0.5\text{ Hz}$; p99 jitter $< 1.5\text{ ms}$; sıcak yolda `0` heap tahsisi. | Kritik | Test + İnceleme |
| **`SYS-REQ-04`** | Gecikme Bütçesi | Simulink sensör çıkışından C++ Köprüsü üzerinden C# Operatör Konsolu alım katmanına kadar toplam uçtan uca telemetri gecikmesi gerçek zamanlı bütçe içinde kalmalıdır. | Yerel loopback/LAN üzerinde p99 uçtan uca gecikme $\le 10.0\text{ ms}$ (nominal hedef $< 5.0\text{ ms}$). | Kritik | Test |
| **`SYS-REQ-05`** | Protokol & Bütünlük | Tüm UDP/TCP paketleri little-endian paketlenmiş ikili sözleşmeye (`94B` Telemetri, `42B` Komut/Hata, `22B` ACK), `0xA55A` başlığına ve `CRC-16/CCITT-FALSE` doğrulamasına uymalıdır. | 4 dilde (MATLAB/C++/C#/Python) %100 bayt paritesi; bozuk veya hatalı uzunluktaki paketlerin %100 reddedilmesi. | Kritik | Test |
| **`SYS-REQ-06`** | Paket Kaybı Dayanımı | C++ Köprüsü ve C# Konsolu monotonik `seq_num` takibi ile kayıp veya sırasız paketleri gerçek zamanlı tespit etmeli ve yüksek kayıpta çökmeden çalışmayı sürdürmelidir. | %5, %10 ve %20 paket kaybında 0 çökme; tespit edilen kayıp sayısı gerçek düşürülen paket sayısıyla $\pm 0$ uyumlu. | Yüksek | Test |
| **`SYS-REQ-07`** | Hata Enjeksiyonu | Sistem çalışma zamanında IMU gürültü/sapması, GPS kopma/yanıltması, barometre donması, eyleyici doyumu, UDP paket kaybı ve yapay gecikme enjeksiyonunu desteklemelidir. | 8 hata bitinin (`0x0001`..`0x0080`) tamamı TCP komut/ACK ile $\le 50\text{ ms}$ içinde aktive edilip temizlenebilmelidir. | Kritik | Test + Gösterim |
| **`SYS-REQ-08`** | Operatör Konsolu | C# (.NET 8) Taktik Konsolu, Yapay Ufuk (PFD), canlı çok kanallı grafikler, otopilot komut arayüzü ve tek tıkla hata enjeksiyon paneli sunmalıdır. | 100 Hz ağ alımı altında UI kare hızı $\ge 30\text{ FPS}$; ağ iş parçacığı UI tarafından bloklanmaz. | Yüksek | Gösterim + Test |
| **`SYS-REQ-09`** | Watchdog & Failsafe | Telemetri akışının $> 500\text{ ms}$ kesilmesi veya kritik sensör çift hatası (GPS+IMU) durumunda sistem `RTL_FAILSAFE` moduna geçmeli ve operatör alarmı üretmelidir. | Zaman aşımından itibaren $\le 100\text{ ms}$ içinde failsafe durum geçişi ve görünür alarm tetiklemesi. | Kritik | Test |
| **`SYS-REQ-10`** | Loglama & Raporlama | Köprü, 100 Hz döngüyü bloklamadan kilitsiz SPSC tampon ile `.hilbin` log kaydı almalı; Python analitik paketi otomatik V-Model Pass/Fail raporu üretmelidir. | 3 dakikalık koşuda (18.000 paket) `0` log kaybı; jitter artışı $< 0.2\text{ ms}$; otomatik Markdown/HTML rapor üretimi. | Yüksek | Test |

---

## 3. Gereksinim İzlenebilirlik Matrisi (RTM — Requirements Traceability Matrix)

| Req ID | Mimari Bileşen(ler) | Doğrulama Testleri | Test Seviyesi | Otomasyon Aracı | Durum (Faz 0) |
| :--- | :--- | :--- | :--- | :--- | :---: |
| `SYS-REQ-01` | `sim/models/` (3-DOF/6-DOF) | `TC-01`, `TC-08` | Birim / Sistem | MATLAB / Simulink + Python | Planlandı |
| `SYS-REQ-02` | `sim/models/` (PID Otopilot) | `TC-01`, `TC-08`, `TC-10` | Sistem / HIL | MATLAB / Simulink + Python | Planlandı |
| `SYS-REQ-03` | `bridge/` (`DeterministicLoop`, `SpscRingBuffer`) | `TC-02`, `TC-12` | Birim / Stres | GoogleTest + Python | Planlandı |
| `SYS-REQ-04` | `bridge/` + `console/` (Uçtan Uca UDP) | `TC-03`, `TC-07` | Entegrasyon / HIL | C++ Harness + xUnit + Python | Planlandı |
| `SYS-REQ-05` | `bridge/`, `console/`, `sim/bus/`, `analytics/` | `TC-04`, `TC-05` | Birim / Entegrasyon | GoogleTest + xUnit + pytest | Planlandı |
| `SYS-REQ-06` | `bridge/` (`FaultInjector`), `console/` (`TelemetryUdpClient`) | `TC-06` | Entegrasyon / HIL | GoogleTest + xUnit + Python | Planlandı |
| `SYS-REQ-07` | `bridge/` (`FaultInjector`), `sim/` (Sensör Blokları), `console/` | `TC-06`, `TC-07`, `TC-08`, `TC-09`, `TC-10` | Entegrasyon / HIL | GoogleTest + xUnit + Simulink | Planlandı |
| `SYS-REQ-08` | `console/` (`AeroSim.UI`, `AeroSim.Core`) | `TC-11` *(ve UI Benchmark)* | Sistem / Gösterim | xUnit + Manuel/Otomatik UI | Planlandı |
| `SYS-REQ-09` | `bridge/` (`WatchdogSupervisor`), `console/` (`LinkWatchdog`) | `TC-09`, `TC-11` | Entegrasyon / HIL | GoogleTest + xUnit | Planlandı |
| `SYS-REQ-10` | `bridge/` (`AsyncBinaryLogger`), `analytics/` | `TC-12` | Sistem / Kabul | GoogleTest + pytest | Planlandı |

---

## 4. V-Model Doğrulama Test Senaryoları (`TC-01` .. `TC-12`)

### `TC-01` — 6-DOF / 3-DOF Trim Kararlılığı ve PID Basamak Yanıtı Doğrulaması
* **Bağlı Gereksinimler:** `SYS-REQ-01`, `SYS-REQ-02`
* **Seviye & Araç:** Sistem / Simulink + Python KPI Analizörü
* **Ön Koşullar:** `uav_6dof_hil.slx` ve `uav_3dof_hil.slx` nominal trim durumunda ($V_a = 20\text{ m/s}$, $h = 100\text{ m}$, $\Delta t = 10\text{ ms}$, `ode4`).
* **Test Adımları:**
  1. $t = 5\text{ s}$ anında yuvarlanma komutu $\phi_{\text{cmd}} = +15^\circ$ basamak girdisi uygula.
  2. $t = 20\text{ s}$ anında irtifa komutu $h_{\text{cmd}} = 120\text{ m}$ ($+20\text{ m}$) basamak girdisi uygula.
  3. 60 saniyelik uçuş telemetrisini kaydet ve KPI'ları hesapla.
* **Geçiş Kriterleri:** Kalıcı durum hatası $\le 2\%$; aşım (overshoot) $\le 15\%$; yerleşme süresi $\le 5.0\text{ s}$; sıfır `NaN`/`Inf` değeri.

### `TC-02` — 100 Hz Gerçek Zamanlı Döngü Determinizmi ve Jitter Stres Testi
* **Bağlı Gereksinimler:** `SYS-REQ-03`
* **Seviye & Araç:** Birim & Stres / GoogleTest + C++ Benchmark
* **Ön Koşullar:** C++17 Köprü Release derlemesi, 100 Hz pacer aktif.
* **Test Adımları:**
  1. Köprüyü 60 saniye boyunca (6.000 çevrim) tam telemetri yükü altında çalıştır.
  2. Her çevrimin `steady_clock` periyodunu ($\Delta t_k$) ve özel allocator kancasıyla sıcak yol bellek tahsis sayısını ölç.
* **Geçiş Kriterleri:** Ortalama frekans $99.5\text{ Hz} \le f \le 100.5\text{ Hz}$; p99 jitter $< 1.5\text{ ms}$; döngü aşımı (overrun) $= 0$; sıcak yolda dinamik heap tahsisi $= 0$.

### `TC-03` — Uçtan Uca HIL Telemetri Gecikme Ölçümü (Latency Benchmark)
* **Bağlı Gereksinimler:** `SYS-REQ-04`
* **Seviye & Araç:** Entegrasyon / HIL Loopback Testi + Python Analiz
* **Ön Koşullar:** Simulink (veya Plant Emülatörü), C++17 Köprü ve C# Konsolu aynı makinede (`127.0.0.1`) veya adanmış LAN üzerinde 100 Hz'de bağlı.
* **Test Adımları:**
  1. 30 saniye boyunca 3.000 adet zaman damgalı `TelemetryPacket` ilet.
  2. Gönderim (`t_tx`), köprü çıkışı (`t_bridge`) ve C# alım (`t_rx`) zaman farklarını kaydet.
* **Geçiş Kriterleri:** p99 uçtan uca gecikme $\le 10.0\text{ ms}$; medyan (p50) gecikme $\le 5.0\text{ ms}$; paket kaybı $= 0\%$.

### `TC-04` — İkili Protokol Serileştirme ve Çapraz Dil ABI Paritesi
* **Bağlı Gereksinimler:** `SYS-REQ-05`
* **Seviye & Araç:** Birim / GoogleTest (C++) + xUnit (C#) + pytest (Python) + MATLAB Bus Kontrolü
* **Ön Koşullar:** Referans altın test vektörleri (`golden_telemetry_94b.bin`, `golden_command_42b.bin`).
* **Test Adımları:**
  1. Bilinen alan değerleriyle (`roll`, `lat_deg`, `fault_mask`, `seq_num` vb.) C++, C#, Python ve MATLAB tarafında ikili tampon üret.
  2. Üretilen bayt dizilerini referans altın vektörlerle bit düzeyinde karşılaştır ve geri çöz (round-trip).
* **Geçiş Kriterleri:** `TelemetryPacket` tam olarak `94 byte`, `ControlFaultPacket` tam olarak `42 byte`, `AckPacket` tam olarak `22 byte`; tüm diller arasında %100 bayt eşleşmesi; `CRC-16("123456789") == 0x29B1`.

### `TC-05` — CRC-16 Bozulma ve Hatalı Çerçeve Reddi Testi
* **Bağlı Gereksinimler:** `SYS-REQ-05`
* **Seviye & Araç:** Birim & Entegrasyon / GoogleTest + xUnit
* **Ön Koşullar:** C++ Köprü ve C# alıcı dinleme modunda.
* **Test Adımları:**
  1. 100 adet tek-bit çevrilmiş (single-bit flip), 100 adet çok-bit bozulmuş, 50 adet hatalı magic (`0xBEEF`) ve 50 adet kesilmiş (truncated, 40B) UDP paketi gönder.
  2. Aralara 100 adet geçerli paket serpiştir.
* **Geçiş Kriterleri:** Bozuk/geçersiz 300 paketin tamamı (%100) reddedilir; `crc_error_count` ve `framing_error_count` sayaçları tam olarak 300 artar; 100 geçerli paket eksiksiz kabul edilir.

### `TC-06` — Kontrollü UDP Paket Kaybı (%5, %10, %20) Dayanıklılık Testi
* **Bağlı Gereksinimler:** `SYS-REQ-06`, `SYS-REQ-07`
* **Seviye & Araç:** Entegrasyon / HIL + GoogleTest + Python
* **Ön Koşullar:** Sabit PRNG seed ile çalışan C++17 `FaultInjectorEngine`.
* **Test Adımları:**
  1. Sırasıyla `%5` (`0.05`), `%10` (`0.10`) ve `%20` (`0.20`) `FAULT_UDP_PACKET_DROP` enjekte ederek her kademede 1.000 paket gönder.
  2. C# Konsolunun `seq_num` boşluk tespit sayısını ve uygulama kararlılığını doğrula.
* **Geçiş Kriterleri:** Tüm kayıp kademelerinde 0 çökme / 0 istisna; tespit edilen kayıp paket sayısı köprü tarafından düşürülen gerçek paket sayısına tam eşit ($\Delta = 0$); UI son geçerli durumu güvenle korur.

### `TC-07` — Yapay Gecikme Sıçraması Enjeksiyonu ve Toparlanma Testi
* **Bağlı Gereksinimler:** `SYS-REQ-04`, `SYS-REQ-07`
* **Seviye & Araç:** Entegrasyon / HIL + C# Konsol + Python
* **Ön Koşullar:** Nominal 100 Hz akış aktif (p99 gecikme $< 5\text{ ms}$).
* **Test Adımları:**
  1. C# Konsolundan TCP `:14561` üzerinden `FAULT_UDP_LATENCY_SPIKE` (`fault_param = 25.0 ms`, ardından `50.0 ms`) tetikle.
  2. ACK alındığını ve ölçülen gecikmenin sırasıyla $+25 \pm 3\text{ ms}$ ve $+50 \pm 3\text{ ms}$ arttığını doğrula.
  3. Hatayı temizle (`inject_fault_mask = 0x0000`) ve 10 saniye izle.
* **Geçiş Kriterleri:** TCP ACK $\le 50\text{ ms}$ içinde döner; yapay gecikme belirlenen bantta uygulanır; hata temizlendikten sonra $\le 1\text{ s}$ içinde gecikme yeniden $\le 10.0\text{ ms}$ (p99) seviyesine döner.

### `TC-08` — IMU Beyaz Gürültü ve Jiroskop Sapması (Bias Drift) Enjeksiyonu
* **Bağlı Gereksinimler:** `SYS-REQ-01`, `SYS-REQ-02`, `SYS-REQ-07`
* **Seviye & Araç:** HIL Sistem / Simulink + C++ Köprü + Python
* **Ön Koşullar:** İHA 100 m irtifada düz uçuş triminde.
* **Test Adımları:**
  1. `FAULT_IMU_WHITE_NOISE` ($\sigma = 0.05\text{ rad/s}$) enjekte et ve 15 saniye boyunca gözlemle.
  2. `FAULT_IMU_BIAS_DRIFT` ($0.005\text{ rad/s}^2$) ekle ve 15 saniye boyunca otopilot davranışını kaydet.
  3. Hataları temizle ve trim dönüşünü izle.
* **Geçiş Kriterleri:** Telemetride `fault_mask` ilgili bitleri set edilir; ölçülen gürültü standart sapması hedef $\sigma$'nın $\pm 15\%$ aralığındadır; PID kontrolcü kararsızlığa (divergence) düşmeden yönelimi sınırlı tutar ve hata kalkınca $5\text{ s}$ içinde nominal trime döner.

### `TC-09` — GPS Kopması (Dropout) ve Konum Yanıltması (Spoofing) Enjeksiyonu
* **Bağlı Gereksinimler:** `SYS-REQ-07`, `SYS-REQ-09`
* **Seviye & Araç:** HIL Sistem / Simulink + C++ Köprü + C# Konsol
* **Ön Koşullar:** İHA `WAYPOINT_AUTO` modunda, GPS Fix = Geçerli (`status_flags` Bit 1 = `1`).
* **Test Adımları:**
  1. `FAULT_GPS_SPOOF_OFFSET` (`fault_param = 250.0 m`) enjekte et; konum sıçramasının telemetride ve konsolda göründüğünü doğrula.
  2. `FAULT_GPS_DROPOUT` enjekte et; `status_flags` GPS Fix bitinin `0` olduğunu ve sistemin baro/ataletsel yedeklemeye veya `RTL_FAILSAFE` alarmına geçtiğini doğrula.
* **Geçiş Kriterleri:** Spoof ofseti $250 \pm 5\text{ m}$ doğrulukla gözlenir; GPS Dropout anında $\le 100\text{ ms}$ içinde `GPS Fix = 0` ve konsol uyarısı tetiklenir; sistem çökmeden güvenli uçuş modunu korur.

### `TC-10` — Barometre Donması ve Eyleyici Doyumu (Actuator Saturation) Testi
* **Bağlı Gereksinimler:** `SYS-REQ-02`, `SYS-REQ-07`
* **Seviye & Araç:** HIL Sistem / Simulink + Python
* **Ön Koşullar:** İHA `ALT_HOLD` modunda tırmanış komutu (`+30 m`) altında.
* **Test Adımları:**
  1. Tırmanış sırasında `FAULT_BARO_STUCK` enjekte et; `baro_alt_m` değerinin donduğunu, `gps_alt_m` ile ayrıştığını ve anomali bayrağının kalktığını doğrula.
  2. `FAULT_ACTUATOR_SATURATION` (%50 sınır) enjekte ederek büyük bir yunuslama/yuvarlanma komutu ver ve PID anti-windup davranışını gözlemle.
* **Geçiş Kriterleri:** Baro donması 1 döngü (10 ms) içinde telemetriye yansır; eyleyici doyumu kalktığında integratör taşması (windup) kaynaklı aşırı salınım gözlenmez.

### `TC-11` — Watchdog Kalp Atışı (Heartbeat) Zaman Aşımı ve Failsafe Geçişi
* **Bağlı Gereksinimler:** `SYS-REQ-08`, `SYS-REQ-09`
* **Seviye & Araç:** Entegrasyon / HIL + GoogleTest + xUnit
* **Ön Koşullar:** Tam HIL döngüsü `NOMINAL` durumda çalışırken C# Konsolu $\ge 30\text{ FPS}$ ile güncellenmektedir.
* **Test Adımları:**
  1. Simulink/Plant UDP `:14550` akışını aniden kes.
  2. Köprü ve Konsolun `FAILSAFE_ALARM` / `RTL_FAILSAFE` durumuna geçiş süresini ölç.
  3. Akışı geri başlat ve operatör onaylı reset komutunun sistemi `NOMINAL` moda döndürdüğünü doğrula.
* **Geçiş Kriterleri:** 500 ms zaman aşımı eşiği geçildikten sonra $\le 100\text{ ms}$ içinde (toplam $\le 600\text{ ms}$) `RTL_FAILSAFE` ve görsel/durum alarmı aktifleşir; konsol UI donmaz ($\ge 30\text{ FPS}$); akış dönüp reset verildiğinde normal çalışmaya dönülür.

### `TC-12` — Kilitsiz SPSC Loglama ve Otomatik Python V-Model Rapor Üretimi
* **Bağlı Gereksinimler:** `SYS-REQ-03`, `SYS-REQ-10`
* **Seviye & Araç:** Sistem & Kabul / C++ Köprü + Python `aerosim_analytics` (`pytest`)
* **Ön Koşullar:** 3 dakikalık karma HIL görev senaryosu (nominal + kontrollü hata enjeksiyonları).
* **Test Adımları:**
  1. Senaryoyu 180 saniye boyunca (18.000 paket) ikili loglama açık halde koştur.
  2. Köprü log düşüm sayacını (`log_drop_count`) ve 100 Hz jitter farkını kontrol et.
  3. `python -m aerosim_analytics.report` komutunu çalıştırarak otomatik doğrulama raporunu üret.
* **Geçiş Kriterleri:** `log_drop_count == 0` (18.000/18.000 kayıt eksiksiz); loglama açık/kapalı p99 jitter farkı $< 0.2\text{ ms}$; Python rapor üreteci hatasız tamamlanır ve tüm KPI eşiklerini (`PASS`/`FAIL`) içeren Markdown/HTML raporunu `docs/` altına yazar.

---

## 5. V-Model Çıkış ve Kabul Kriterleri (Release Gate — Faz 5)

`aerosim-hil-bench v1.0.0` sürümünün kabul edilmesi için aşağıdaki koşulların tamamı sağlanmalıdır:
1. **Gereksinim Kapsamı:** `SYS-REQ-01`..`SYS-REQ-10` gereksinimlerinin %100'ü en az bir otomatik doğrulama testiyle kapatılmış olmalıdır.
2. **Test Başarı Oranı:** `TC-01`..`TC-12` senaryolarının tamamı (12/12) **PASS** statüsünde tamamlanmalıdır; kritik (`Kritik`) öncelikli gereksinimlerde açık kusur (defect) bulunamaz.
3. **Derleme ve Statik Kalite:** C++17 (`GoogleTest`), C# `.NET 8` (`xUnit`) ve Python (`pytest`) test paketlerinin tamamı CI üzerinde yeşil (0 hata, 0 kritik uyarı) geçmelidir.
4. **Arşivlenmiş Kanıt:** Son uçtan uca HIL koşusunun Python tarafından üretilmiş V-Model doğrulama raporu (`docs/vmodel_report_v1.0.0.md`) repoya eklenmiş olmalıdır.

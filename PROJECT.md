# PROJECT.md — `aerosim-hil-bench` Proje Anayasası ve Mühendislik Kuralları

> **Belge Durumu:** Faz 0 (Kodlama Öncesi Temel Spesifikasyon)  
> **Proje Adı:** `aerosim-hil-bench`  
> **Alan:** Savunma Sanayii / Havacılık — İHA Donanım Döngüde Test (HIL - Hardware-in-the-Loop) ve Gerçek Zamanlı Telemetri Doğrulama Ortamı  
> **Sürüm:** `0.1.0-spec`

---

## 1. Proje Misyonu ve Kapsamı

`aerosim-hil-bench`, sabit veya döner kanatlı bir insansız hava aracının (İHA) kinematik ve aerodinamik uçuş davranışını **MATLAB/Simulink** üzerinde modelleyen; deterministik **100 Hz** zamanlama ile çalışan düşük gecikmeli **Modern C++17** UDP/TCP telemetri köprüsü üzerinden sensör (IMU, GPS, Barometre) ve kontrol verilerini dış sistemlere aktaran; çalışma zamanında kontrollü hata enjeksiyonu (Fault Injection) gerçekleştiren ve **C# (.NET 8)** tabanlı taktik operatör konsolundan canlı izlenip komuta edilebilen uçtan uca bir **Hardware-in-the-Loop (HIL)** test ve doğrulama tezgahıdır.

### Temel Mühendislik Hedefleri
1. **Deterministik Gerçek Zamanlı İletişim:** $100\text{ Hz}$ ($\Delta t = 10\text{ ms}$) döngü periyodunda $< 1.5\text{ ms}$ (p99) jitter ve $\le 10\text{ ms}$ (p99) uçtan uca gecikme bütçesi.
2. **İkili (Binary) Protokol Bütünlüğü:** Sıfır ayrıştırma yüküne yakın, little-endian paketlenmiş (`#pragma pack(1)`) UDP/TCP çerçeveleri ve `CRC-16/CCITT-FALSE` doğrulaması.
3. **Sistematik Hata Enjeksiyonu:** Sensör gürültüsü, IMU sapması (bias drift), GPS kopması/yanıltması, barometre donması, eyleyici doyumu, paket kaybı ve yapay gecikme senaryolarının canlı tetiklenmesi.
4. **V-Model İzlenebilirliği:** Her sistem gereksiniminin (`SYS-REQ-01`..`SYS-REQ-10`) tasarım bileşenleri ve otomatikleştirilebilir doğrulama testleri (`TC-01`..`TC-12`) ile birebir eşlenmesi.
5. **Çapraz Platform ve Modülerlik:** MATLAB lisansının bulunmadığı CI/CD veya geliştirme ortamlarında C++ köprüsünün ve C# konsolunun uçtan uca test edilebilmesi için protokol uyumlu bir **Yazılım-İçi Mock/Plant Emülatörü** desteği.

---

## 2. Kanonik Klasör Yapısı

Kodlama fazlarına geçildiğinde tüm alt sistemler aşağıdaki dizin sözleşmesine kesin olarak uyacaktır. Yeni kök dizin açılması mimari karar kaydı (ADR) gerektirir.

```text
aerosim-hil-bench/
├── PROJECT.md                        # Proje anayasası, RT kuralları, AI kuralları, Faz 0-5 yol haritası
├── README.md                         # İngilizce portfolyo vitrini, HIL diyagramı ve kurulum rehberi
├── ARCHITECTURE.md                   # C4 (C1/C2/C3) diyagramları, 6-DOF/3-DOF matematik, ikili protokol
├── V_MODEL_TEST_PLAN.md              # SYS-REQ-01..10, RTM tablosu ve TC-01..12 doğrulama planı
├── .gitignore                        # Derleme çıktıları, MATLAB geçici dosyaları, ham loglar
│
├── sim/                              # MATLAB & Simulink Uçuş Fiziği ve Otopilot Modelleri
│   ├── models/                       # .slx modelleri (uav_3dof_hil.slx, uav_6dof_hil.slx)
│   ├── scripts/                      # .m başlatma, trim, doğrusallaştırma ve toplu koşturma betikleri
│   ├── bus/                          # C++ ikili protokolüyle birebir eşleşen Simulink Bus tanımları
│   └── params/                       # Sabit/döner kanatlı İHA aerodinamik ve atalet parametre setleri
│
├── bridge/                           # Modern C++17 Gerçek Zamanlı HIL Telemetri Köprüsü
│   ├── CMakeLists.txt                # CMake yapılandırması (C++17, Boost.Asio, GoogleTest)
│   ├── include/aerosim/              # Paket yapıları, CRC-16, FaultInjector, SPSC RingBuffer, UdpBridge
│   ├── src/                          # 100 Hz deterministik döngü, UDP/TCP soketleri, ikili loglayıcı
│   └── tests/                        # GoogleTest birim, protokol, CRC ve gecikme/jitter testleri
│
├── console/                          # C# (.NET 8) Taktik Operatör ve HIL Test Konsolu
│   ├── AeroSim.Console.sln           # .NET 8 çözüm dosyası
│   ├── src/
│   │   ├── AeroSim.Core/             # İkili serileştirme, CRC-16, UDP/TCP istemcisi, MVVM ViewModel'ler
│   │   └── AeroSim.UI/               # Avalonia / WPF arayüzü (Yapay Ufuk, Canlı Grafikler, Hata Paneli)
│   └── tests/
│       └── AeroSim.Core.Tests/       # xUnit protokol, durum makinesi ve hata tetikleme testleri
│
├── analytics/                        # Python 3.11+ Koşu Sonrası Telemetri Analizi ve Raporlama
│   ├── pyproject.toml                # Paket ve bağımlılık tanımı (numpy, pandas, matplotlib, pytest)
│   ├── src/aerosim_analytics/        # .hilbin/.csv ayrıştırıcı, KPI hesaplayıcı, V-Model rapor üreteci
│   └── tests/                        # pytest doğrulama testleri
│
├── scenarios/                        # Deklaratif HIL test senaryoları (JSON/YAML)
├── docs/                             # Üretilen V-Model raporları, ADR kayıtları ve diyagram çıktıları
└── data/                             # Çalışma zamanı logları (.hilbin, .csv) — yalnızca .gitkeep takip edilir
```

---

## 3. Gerçek Zamanlı Döngü (Real-Time Loop) Kuralları

C++17 HIL köprüsü ve MATLAB/Simulink modeli, deterministik zamanlama davranışını korumak için aşağıdaki sert mühendislik kurallarına uymak zorundadır:

### 3.1 Zamanlama ve Determinizm
* **Sabit Döngü Frekansı:** Ana HIL döngüsü **100 Hz** ($\Delta t = 10.0\text{ ms}$) olarak sabitlenmiştir. Simulink tarafında yalnızca sabit adımlı çözücü (**`ode4` — Runge-Kutta 4**) kullanılır; değişken adımlı çözücüler (`ode45` vb.) yasaktır.
* **Monotonik Saat:** Tüm zaman damgaları (`timestamp_us`) sistemin duvar saati (`system_clock`) yerine geri sarma yapmayan monotonik yüksek çözünürlüklü saatten (`std::chrono::steady_clock`) üretilir.
* **Gecikme ve Jitter Bütçesi:**
  * Döngü periyodu sapması (jitter): **$< 1.5\text{ ms}$ (p99)**.
  * Uçtan uca (Simulink TX → C++ Köprü → C# Konsol Alım) gecikme: **$\le 10.0\text{ ms}$ (p99)**.
  * Döngü aşımı (overrun) tespit edildiğinde sayaç artırılır ve uyarı telemetri bayrağı set edilir; döngü kilitlenmez.

### 3.2 Sıcak Yol (Hot-Path) Bellek ve Eşzamanlılık Kuralları
* **Sıfır Dinamik Bellek Tahsisi:** 100 Hz sıcak döngü içinde `new`, `delete`, `malloc`, `std::vector` yeniden boyutlandırma veya `std::string` dinamik tahsisi **kesinlikle yasaktır**. Tüm tamponlar başlangıçta sabit boyutta (pre-allocated) ayrılır.
* **Bloklayıcı G/Ç Yasağı:** Sıcak döngü içinde doğrudan disk yazımı (`std::ofstream::flush`), konsol yazdırma (`std::cout`) veya uzun süreli kilit (mutex contention) kullanılamaz.
* **Kilitsiz (Lock-Free) Loglama:** Telemetri kayıtları, sıcak iş parçacığından (Producer) disk yazıcı iş parçacığına (Consumer) sabit boyutlu **SPSC (Single-Producer Single-Consumer) Ring Buffer** üzerinden aktarılır.
* **UI İzolasyonu (C# Konsol):** Ağ dinleme (`UdpClient` / `Socket` async döngüsü) ile UI çizimi (WPF/Avalonia Dispatcher) tamamen ayrıştırılır. Ağ alımı 100 Hz'de çalışırken grafik ve yapay ufuk güncellemesi $\ge 30\text{ FPS}$ hızında kısıtlanır (throttled rendering).

### 3.3 Protokol ve Güvenlik (Safety) Kuralları
* **Tek Doğruluk Kaynağı (Single Source of Truth):** İkili paket yerleşimi (`94 byte` Telemetri, `42 byte` Komut/Hata), port haritası (`14550`, `14551`, `14560`, `14561`) ve `CRC-16/CCITT-FALSE` algoritması [ARCHITECTURE.md](ARCHITECTURE.md) ile tüm dillerde (MATLAB, C++, C#, Python) bit düzeyinde birebir aynı olmak zorundadır.
* **Sessiz Hata Yutma Yasağı:** CRC hatası, hatalı sihirli bayt (`0xA55A` dışı), paket boyutu uyuşmazlığı veya sıra numarası (`seq_num`) atlaması asla sessizce geçilmez; ilgili tanı sayaçları artırılır ve loglanır.
* **Watchdog & Failsafe:** Telemetri akışı $> 500\text{ ms}$ kesilirse sistem $100\text{ ms}$ içinde `RTL_FAILSAFE` durumuna geçmeli ve operatöre görsel/işitsel alarm üretmelidir.

---

## 4. AI Agent ve Geliştirme İş Akışı Kuralları

Bu repoda çalışan tüm yapay zeka ajanları ve geliştiriciler aşağıdaki çalışma protokolüne uymalıdır:

1. **Faz Disiplini:** Mevcut fazın (ör. Faz 0) çıkış kriterleri tamamlanmadan bir sonraki fazın koduna geçilmez. Faz 0 boyunca yalnızca spesifikasyon ve mimari dokümanlar üretilir; uygulama kodu yazılmaz.
2. **Doküman-Önce (Spec-First) Değişiklik:** Protokol paket yapısı, port numaraları, gereksinimler (`SYS-REQ-*`) veya klasör yapısı değiştirilmeden önce ilgili `.md` belgeleri (`ARCHITECTURE.md`, `V_MODEL_TEST_PLAN.md`, `PROJECT.md`) güncellenir.
3. **Çapraz Dil ABI Tutarlılığı:** C++ tarafında `TelemetryPacket` veya `ControlFaultPacket` üzerinde yapılan herhangi bir alan değişikliği aynı PR/commit içinde MATLAB Bus tanımı, C# `BinaryPrimitives` serileştiricisi ve Python `struct` çözücüsünde eşzamanlı güncellenmeli ve `TC-04` parite testi geçilmelidir.
4. **Sert Kod Kalitesi ve Statik Kontrol:**
   * C++17: `-Wall -Wextra -Wpedantic` (MSVC `/W4`) uyarısız derleme, `static_assert(sizeof(...))` ile paket boyut doğrulaması.
   * C# (.NET 8): `Nullable` açık, MVVM ayrımı korunmuş, UI iş parçacığında bloklayıcı çağrı yok.
   * Python 3.11+: Tip ipuçları (type hints) zorunlu, `ruff` / `pytest` temiz.
5. **Doğrulanabilir Commit ve Test Kanıtı:** Her özellik eklentisi en az bir gereksinim ID'sine (`SYS-REQ-XX`) ve ilgili birim/entegrasyon testine (`GoogleTest`, `xUnit`, `pytest`) bağlanır. Commit mesajları Conventional Commits formatını izler (`docs:`, `feat(bridge):`, `feat(sim):`, `feat(console):`, `test(vmodel):`).
6. **Varsayım Yapmama:** Belirsiz fiziksel parametreler (ör. İHA kütlesi, kanat alanı, PID kazançları) gizli sabitler olarak kod içine gömülmez; `sim/params/` altındaki belgelenmiş yapılandırma dosyalarından okunur.

---

## 5. Faz 0 – Faz 5 Geliştirme Yol Haritası

| Faz | Adı | Temel Çıktılar | Çıkış Kriteri (Definition of Done) |
| :--- | :--- | :--- | :--- |
| **Faz 0** | **Spesifikasyon ve Mimari Temel** *(Mevcut)* | `PROJECT.md`, `README.md`, `ARCHITECTURE.md`, `V_MODEL_TEST_PLAN.md`, Git repo başlangıcı | 4 kök doküman %100 tutarlı, gereksinimler (`SYS-REQ-01..10`) ve testler (`TC-01..12`) tanımlı, ilk commit atılmış. |
| **Faz 1** | **Protokol ve C++17 Gerçek Zamanlı Köprü** | `bridge/` CMake projesi, `94B/42B` ikili protokol, `CRC-16/CCITT-FALSE`, Boost.Asio UDP/TCP, 100 Hz döngü, Fault Injector, SPSC RingBuffer loglayıcı, GoogleTest | `TC-02`, `TC-04` (C++), `TC-05`, `TC-06` birim/stres testleri geçer; p99 jitter $< 1.5\text{ ms}$ doğrulanır. |
| **Faz 2** | **MATLAB/Simulink Uçuş Modeli & Plant Emülatörü** | `sim/` 3-DOF/6-DOF `.slx` modelleri (`ode4` 100 Hz), PID otopilot, Sensör Gürültü & Hata blokları, UDP arayüzü, `.m` trim/koşturma betikleri + CI için bağımsız C++/Python plant emülatörü | `TC-01`, `TC-08`, `TC-09`, `TC-10` senaryoları kapalı döngüde kararlı çalışır; `SYS-REQ-01` & `SYS-REQ-02` karşılanır. |
| **Faz 3** | **C# (.NET 8) Taktik Operatör Konsolu** | `console/` MVVM mimarisi, Yapay Ufuk (PFD), canlı telemetri grafikleri, otopilot komut paneli, tek tıkla Hata Enjeksiyon matrisi, Watchdog alarmı, xUnit testleri | 100 Hz telemetri akışında UI $\ge 30\text{ FPS}$ akıcı kalır; `TC-04` (C#), `TC-07`, `TC-11` doğrulanır. |
| **Faz 4** | **Python Log Analizi ve V-Model Raporlama** | `analytics/` ikili `.hilbin` çözücü, gecikme/jitter/paket kaybı/izleme hatası KPI motoru, otomatik Markdown/HTML V-Model doğrulama raporu üreteci, pytest | `TC-12` geçer; herhangi bir HIL koşusundan tek komutla otomatik Pass/Fail V-Model raporu üretilir. |
| **Faz 5** | **Uçtan Uca HIL Entegrasyon ve Doğrulama** | Tüm alt sistemlerin birlikte koşturulması, `TC-01`..`TC-12` tam doğrulama kampanyası, performans optimizasyonu, CI/CD boru hattı ve `v1.0.0` sürümü | RTM üzerindeki tüm `SYS-REQ-01..10` gereksinimleri %100 "PASS" statüsünde kapanır ve kanıt raporları `docs/` altına arşivlenir. |

---

## 6. İlgili Dokümanlar

* Genel Bakış ve Kurulum: [README.md](README.md)
* Sistem Mimarisi, 6-DOF/3-DOF Matematik ve İkili Protokol: [ARCHITECTURE.md](ARCHITECTURE.md)
* Gereksinimler, RTM ve Doğrulama Test Planı: [V_MODEL_TEST_PLAN.md](V_MODEL_TEST_PLAN.md)

# ARCHITECTURE.md — `aerosim-hil-bench` Sistem Mimarisi ve İkili Protokol Spesifikasyonu

> **Belge Durumu:** Faz 0 (Mimari Temel ve Arayüz Sözleşmesi)  
> **Proje:** `aerosim-hil-bench`  
> **İlgili Belgeler:** [PROJECT.md](PROJECT.md) | [README.md](README.md) | [V_MODEL_TEST_PLAN.md](V_MODEL_TEST_PLAN.md)

---

## 1. C4 Mimari Görünümleri

Bu bölümde sistemin mimarisi **C4 Modeli** standardına göre üç seviyede tanımlanmaktadır: **C1 (Sistem Bağlamı)**, **C2 (Konteynerler)** ve **C3 (Kritik Bileşenler — C++17 Köprü ve C# Operatör Konsolu)**.

### 1.1 C1 — Sistem Bağlam Diyagramı (System Context)

```mermaid
flowchart TD
    OP["[Person]<br/>Test Mühendisi / Taktik Operatör<br/>(Uçuş izleme, otopilot komutu, hata enjeksiyonu)"]
    QA["[Person]<br/>Doğrulama & Kalite Mühendisi<br/>(V-Model KPI ve rapor inceleme)"]

    SYS["[Software System]<br/>aerosim-hil-bench<br/>(100 Hz İHA HIL Simülasyon, Hata Enjeksiyonu ve Doğrulama Tezgahı)"]

    EXT_FC["[External Hardware / System - Opsiyonel]<br/>Harici Otopilot / Gömülü Uçuş Bilgisayarı<br/>(UDP/Serial HIL genişleme noktası)"]

    OP -- "Otopilot set değerleri, hata tetikleyicileri ve canlı PFD izleme" --> SYS
    QA -- "Senaryo dosyaları (JSON/YAML) ile doğrulama koşusu başlatma" --> SYS
    SYS -- "V-Model Pass/Fail doğrulama raporları (Markdown/HTML) ve telemetri logları" --> QA
    SYS <-- "İkili UDP/TCP telemetri & kontrol çerçeveleri (100 Hz)" --> EXT_FC
```

### 1.2 C2 — Konteyner Diyagramı (Containers)

```mermaid
flowchart TB
    OP["[Person]<br/>Taktik Operatör / Test Mühendisi"]

    subgraph BENCH["aerosim-hil-bench Sistem Sınırı"]
        SIM["[Container: MATLAB / Simulink]<br/>Uçuş Fiziği & Otopilot Plant<br/>(3-DOF/6-DOF RK4 ode4, 100 Hz, PID, Sensör Blokları)"]
        BRIDGE["[Container: Modern C++17 / Boost.Asio]<br/>Gerçek Zamanlı HIL Telemetri Köprüsü<br/>(100 Hz Deterministik Döngü, CRC-16, Fault Injector, SPSC Logger)"]
        CONSOLE["[Container: C# .NET 8 / WPF-Avalonia]<br/>Taktik Operatör & HIL Test Konsolu<br/>(Yapay Ufuk PFD, Canlı Grafikler, Komut & Hata Paneli)"]
        ANALYTICS["[Container: Python 3.11+]<br/>Koşu Sonrası Log Analiz & V-Model Raporlayıcı<br/>(KPI Hesaplama, Gecikme/Jitter Analizi, Rapor Üretimi)"]
        STORE[("[File Storage]<br/>data/logs/ & scenarios/<br/>(.hilbin, .csv, JSON/YAML)")]
    end

    OP -- "Canlı izleme, setpoint, hata tetikleme" --> CONSOLE
    SIM -- "UDP :14550<br/>TelemetryPacket (94B, 100 Hz)" --> BRIDGE
    BRIDGE -- "UDP :14551<br/>ControlFaultPacket (42B, 100 Hz)" --> SIM
    BRIDGE -- "UDP :14560<br/>TelemetryPacket (94B, 100 Hz)" --> CONSOLE
    CONSOLE -- "TCP :14561<br/>CommandFaultPacket (42B) + ACK (22B)" --> BRIDGE
    BRIDGE -- "Asenkron SPSC Disk Yazımı" --> STORE
    STORE -- "Koşu sonrası .hilbin okuma" --> ANALYTICS
```

### 1.3 C3 — Bileşen Diyagramı: C++17 HIL Köprüsü (`bridge/`)

```mermaid
flowchart LR
    subgraph BRIDGE_C3["C++17 HIL Bridge (bridge/)"]
        LOOP["[Component]<br/>DeterministicLoop<br/>(100 Hz steady_clock pacer, jitter monitor)"]
        UDP_IN["[Component]<br/>SimUdpReceiver (:14550)<br/>(Boost.Asio non-blocking socket)"]
        CODEC["[Component]<br/>BinaryCodec & Crc16<br/>(94B/42B pack/unpack, 0xA55A, CRC-16/CCITT)"]
        FI["[Component]<br/>FaultInjectorEngine<br/>(Drop, Latency Queue, Noise, Spoof, Bias)"]
        TCP_SRV["[Component]<br/>ConsoleTcpServer (:14561)<br/>(Reliable cmd parser + ACK emitter)"]
        WD["[Component]<br/>WatchdogSupervisor<br/>(500 ms heartbeat timeout -> RTL_FAILSAFE)"]
        UDP_OUT_CON["[Component]<br/>ConsoleUdpSender (:14560)"]
        UDP_OUT_SIM["[Component]<br/>SimUdpSender (:14551)"]
        RING["[Component]<br/>SpscRingBuffer<br/>(Lock-free fixed-capacity queue)"]
        LOG_WR["[Component]<br/>AsyncBinaryLoggerThread<br/>(.hilbin & .csv disk writer)"]

        UDP_IN --> CODEC
        CODEC --> WD
        CODEC --> FI
        TCP_SRV --> CODEC
        TCP_SRV --> FI
        LOOP --> FI
        FI --> UDP_OUT_CON
        FI --> UDP_OUT_SIM
        WD --> UDP_OUT_SIM
        FI --> RING
        RING --> LOG_WR
    end
```

### 1.4 C3 — Bileşen Diyagramı: C# (.NET 8) Taktik Operatör Konsolu (`console/`)

```mermaid
flowchart LR
    subgraph CORE["AeroSim.Core (Class Library)"]
        UDP_CLI["[Component]<br/>TelemetryUdpClient (:14560)<br/>(Background async ingest + seq/CRC check)"]
        TCP_CLI["[Component]<br/>CommandTcpClient (:14561)<br/>(Command dispatch + ACK awaiting)"]
        C_CODEC["[Component]<br/>PacketSerializer<br/>(BinaryPrimitives LE + CRC-16)"]
        STATE["[Component]<br/>TelemetryStateStore<br/>(Thread-safe latest snapshot & ring history)"]
        C_WD["[Component]<br/>LinkWatchdog<br/>(500 ms link-loss detection)"]
        VM["[Component]<br/>MainConsoleViewModel<br/>(30 FPS UI dispatch throttle, MVVM)"]

        UDP_CLI --> C_CODEC --> STATE
        STATE --> C_WD
        STATE --> VM
        C_WD --> VM
        VM --> TCP_CLI --> C_CODEC
    end

    subgraph UI["AeroSim.UI (Avalonia / WPF)"]
        PFD["[Component]<br/>ArtificialHorizonView (PFD)<br/>(Roll/Pitch/Heading/Airspeed/Altitude)"]
        PLOT["[Component]<br/>LiveTelemetryChartsView<br/>(IMU, Baro/GPS Alt, Latency, Loss %)"]
        FLT_UI["[Component]<br/>FaultInjectionPanelView<br/>(Bitmask toggles & parameter sliders)"]
        CMD_UI["[Component]<br/>AutopilotControlBarView<br/>(Setpoints & Mode selector)"]

        VM --> PFD
        VM --> PLOT
        FLT_UI --> VM
        CMD_UI --> VM
    end
```

---

## 2. 6-DOF / 3-DOF Kinematik ve Dinamik Uçuş Modeli Matematiksel Özeti

MATLAB/Simulink uçuş modeli (`sim/models/`), hem hızlı otopilot prototiplemesi için **3-DOF** hem de yüksek doğruluklu HIL doğrulaması için **6-DOF Rijit Gövde (Rigid-Body)** denklemlerini destekler. Tüm modeller sabit adımlı **Runge-Kutta 4 (`ode4`)** çözücüsü ile $\Delta t = 0.01\text{ s}$ ($100\text{ Hz}$) adım aralığında koşturulur (`SYS-REQ-01`).

### 2.1 Referans Çerçeveleri
* **Atalet / Yer Çerçevesi ($\mathcal{F}_n$, NED):** $x_n$ Kuzey (North), $y_n$ Doğu (East), $z_n$ Aşağı (Down — yerçekimi yönü, irtifa $h = -z_n$).
* **Gövde Çerçevesi ($\mathcal{F}_b$, Body):** $x_b$ burun yönü, $y_b$ sağ kanat yönü, $z_b$ gövde altı.
* **Yönelim (ZYX Euler Açıları):** Yuvarlanma $\phi$ (roll), yunuslama $\theta$ (pitch), sapma $\psi$ (yaw).

Gövdeden NED çerçevesine dönüşüm matrisi $\mathbf{R}_b^n(\phi, \theta, \psi)$:

$$\mathbf{R}_b^n = \begin{bmatrix} c_\theta c_\psi & s_\phi s_\theta c_\psi - c_\phi s_\psi & c_\phi s_\theta c_\psi + s_\phi s_\psi \\ c_\theta s_\psi & s_\phi s_\theta s_\psi + c_\phi c_\psi & c_\phi s_\theta s_\psi - s_\phi c_\psi \\ -s_\theta & s_\phi c_\theta & c_\phi c_\theta \end{bmatrix}$$

*(Burada $s_{(\cdot)} = \sin(\cdot)$ ve $c_{(\cdot)} = \cos(\cdot)$ kısaltması kullanılmıştır.)*

### 2.2 6-DOF Rijit Gövde Hareket Denklemleri (Newton–Euler)

Gövde çerçevesindeki çizgisel hız vektörü $\mathbf{V}_b = [u, v, w]^T$, açısal hız vektörü $\boldsymbol{\omega}_b = [p, q, r]^T$, araç kütlesi $m$ ve simetrik atalet tensörü $\mathbf{J}$ olmak üzere:

1. **Öteleme Dinamiği (Translational Dynamics):**
   $$\dot{\mathbf{V}}_b = \frac{1}{m}\left(\mathbf{F}_{\text{aero}} + \mathbf{F}_{\text{prop}}\right) + \mathbf{g}_b - \boldsymbol{\omega}_b \times \mathbf{V}_b$$
   burada gövde çerçevesindeki yerçekimi ivmesi:
   $$\mathbf{g}_b = \left(\mathbf{R}_b^n\right)^T \begin{bmatrix} 0 \\ 0 \\ g \end{bmatrix} = g \begin{bmatrix} -\sin\theta \\ \sin\phi\cos\theta \\ \cos\phi\cos\theta \end{bmatrix}$$

2. **Dönme Dinamiği (Rotational Dynamics):**
   $$\dot{\boldsymbol{\omega}}_b = \mathbf{J}^{-1}\left(\mathbf{M}_{\text{aero}} + \mathbf{M}_{\text{prop}} - \boldsymbol{\omega}_b \times (\mathbf{J}\boldsymbol{\omega}_b)\right)$$

3. **Euler Açısal Kinematikleri (Attitude Kinematics):**
   $$\begin{bmatrix} \dot{\phi} \\ \dot{\theta} \\ \dot{\psi} \end{bmatrix} = \begin{bmatrix} 1 & \sin\phi\tan\theta & \cos\phi\tan\theta \\ 0 & \cos\phi & -\sin\phi \\ 0 & \sin\phi\sec\theta & \cos\phi\sec\theta \end{bmatrix} \begin{bmatrix} p \\ q \\ r \end{bmatrix}$$
   *(Not: $\theta \in (-85^\circ, +85^\circ)$ sınırları korunarak gimbal kilidi engellenir; gerektiğinde iç entegrasyon kuaterniyon $\mathbf{q} = [q_0, q_1, q_2, q_3]^T$ ile yapılıp telemetriye Euler açısı olarak dönüştürülür.)*

4. **Konum Kinematikleri (Navigation Kinematics):**
   $$\dot{\mathbf{p}}_n = \begin{bmatrix} \dot{p}_N \\ \dot{p}_E \\ \dot{p}_D \end{bmatrix} = \mathbf{R}_b^n \mathbf{V}_b, \quad h = -p_D$$

### 2.3 3-DOF Basitleştirilmiş Kinematik Uçuş Modeli

Hızlı test ve döngü entegrasyonu doğrulaması için kullanılan 3-DOF (boylamsal + koordineli dönüş) modeli, hava hızı $V_a$, uçuş yolu açısı $\gamma$ ve istikamet açısı $\chi$ üzerinden tanımlanır:

$$\dot{p}_N = V_a \cos\gamma \cos\chi, \quad \dot{p}_E = V_a \cos\gamma \sin\chi, \quad \dot{h} = V_a \sin\gamma$$

$$\dot{V}_a = \frac{T - D}{m} - g\sin\gamma, \quad \dot{\gamma} = \frac{L\cos\phi - mg\cos\gamma}{m V_a}, \quad \dot{\chi} = \frac{g\tan\phi}{V_a}$$

### 2.4 PID Otopilot ve Sensör Hata Modelleri
* **Kaskad PID Kontrolcü (`SYS-REQ-02`):** Dış döngü (irtifa $h_{\text{cmd}} \rightarrow \theta_{\text{cmd}}$ ve istikamet $\chi_{\text{cmd}} \rightarrow \phi_{\text{cmd}}$) ile iç döngü (yuvarlanma/yunuslama açıları ve açısal hız sönümlemesi $p, q, r$) anti-windup (clamping) korumalı PID bloklarından oluşur. Eyleyici komutları (kanatçık $\delta_a$, irtifa dümeni $\delta_e$, istikamet dümeni $\delta_r$, gaz $\delta_t$) fiziksel doyuma (saturation) tabidir.
* **Sensör Gürültü & Hata Modelleri (`SYS-REQ-07`):**
  * **IMU:** $\tilde{\boldsymbol{\omega}} = \boldsymbol{\omega}_b + \mathbf{b}_g(t) + \boldsymbol{\eta}_g$, $\tilde{\mathbf{a}} = \mathbf{a}_b - \mathbf{g}_b + \mathbf{b}_a(t) + \boldsymbol{\eta}_a$ (Gauss beyaz gürültü $\boldsymbol{\eta} \sim \mathcal{N}(0, \sigma^2)$ ve rastgele yürüyüş/sürüklenme sapması $\dot{\mathbf{b}} = \mathbf{w}_b$).
  * **Barometre:** ISA standart atmosfer basıncı $P(h) = P_0 (1 - 2.25577 \times 10^{-5} h)^{5.25588} + \eta_P$; `FAULT_BARO_STUCK` aktifken son okunan değer dondurulur.
  * **GPS:** NED konumundan WGS-84 $(\text{lat}, \text{lon}, \text{alt})$ dönüşümü; `FAULT_GPS_DROPOUT` aktifken GPS fix bayrağı düşer ve çıktı sıfırlanır/donar; `FAULT_GPS_SPOOF_OFFSET` aktifken belirlenen ofset eklenir.

---

## 3. İkili (Binary) UDP/TCP Telemetri ve Komut Protokolü

Tüm alt sistemler arasında deterministik, sıfır metin-ayrıştırma maliyetli **Little-Endian**, 1-bayt hizalı (`#pragma pack(push, 1)`) ikili paket yapısı kullanılır (`SYS-REQ-05`).

### 3.1 Ağ ve Port Haritası

| Kanal | Taşıma Protokolü | Port | Yön | Frekans | Paket Tipi & Boyutu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Plant → Köprü Sensör Akışı | UDP | `14550` | Simulink → C++ Köprü | 100 Hz | `TelemetryPacket` (`0x01`, **94 B**) |
| Köprü → Plant Kontrol/Hata | UDP | `14551` | C++ Köprü → Simulink | 100 Hz | `ControlFaultPacket` (`0x02`, **42 B**) |
| Köprü → Konsol Canlı Telemetri | UDP | `14560` | C++ Köprü → C# Konsol | 100 Hz | `TelemetryPacket` (`0x01`, **94 B**) |
| Konsol ↔ Köprü Komut & Hata | TCP | `14561` | C# Konsol ↔ C++ Köprü | Olay Tabanlı | `CommandFaultPacket` (`0x03`, **42 B**) / `AckPacket` (`0x04`, **22 B**) |

### 3.2 Ortak Çerçeve Başlığı (16 Bayt, Ofset `0..15`)

| Ofset (Bayt) | Boyut | Tip | Alan Adı | Açıklama |
| :---: | :---: | :--- | :--- | :--- |
| `0..1` | 2 B | `uint16_t` | `magic` | Sabit senkronizasyon kelimesi: `0xA55A` |
| `2` | 1 B | `uint8_t` | `version` | Protokol sürümü: `0x01` |
| `3` | 1 B | `uint8_t` | `msg_type` | `0x01`=Telemetry, `0x02`=ControlFault, `0x03`=CommandFault, `0x04`=ACK |
| `4..7` | 4 B | `uint32_t` | `seq_num` | Monotonik artan paket sıra numarası (kayıp/sıra tespiti) |
| `8..15` | 8 B | `uint64_t` | `timestamp_us` | Monotonik mikrosaniye zaman damgası (`steady_clock` / sim zamanı) |

### 3.3 `TelemetryPacket` Yapısı (`MSG_TYPE = 0x01`, Toplam **94 Bayt**)

| Ofset (Bayt) | Boyut | Tip | Alan Adı | Birim / Açıklama |
| :---: | :---: | :--- | :--- | :--- |
| `0..15` | 16 B | `PacketHeader` | `header` | Ortak başlık (`magic=0xA55A`, `msg_type=0x01`) |
| `16..19` | 4 B | `float` | `roll_rad` | Yuvarlanma açısı $\phi$ (rad) |
| `20..23` | 4 B | `float` | `pitch_rad` | Yunuslama açısı $\theta$ (rad) |
| `24..27` | 4 B | `float` | `yaw_rad` | Sapma / istikamet açısı $\psi$ (rad) |
| `28..31` | 4 B | `float` | `gyro_x_rads` | Gövde açısal hızı $p$ (rad/s) |
| `32..35` | 4 B | `float` | `gyro_y_rads` | Gövde açısal hızı $q$ (rad/s) |
| `36..39` | 4 B | `float` | `gyro_z_rads` | Gövde açısal hızı $r$ (rad/s) |
| `40..43` | 4 B | `float` | `accel_x_ms2` | Özgül kuvvet $a_x$ (m/s²) |
| `44..47` | 4 B | `float` | `accel_y_ms2` | Özgül kuvvet $a_y$ (m/s²) |
| `48..51` | 4 B | `float` | `accel_z_ms2` | Özgül kuvvet $a_z$ (m/s²) |
| `52..59` | 8 B | `double` | `lat_deg` | WGS-84 Enlem (derece) |
| `60..67` | 8 B | `double` | `lon_deg` | WGS-84 Boylam (derece) |
| `68..71` | 4 B | `float` | `gps_alt_m` | GPS irtifası (m, MSL) |
| `72..75` | 4 B | `float` | `airspeed_ms` | İşaret edilen hava hızı $V_a$ (m/s) |
| `76..79` | 4 B | `float` | `baro_alt_m` | Barometrik irtifa (m) |
| `80..83` | 4 B | `float` | `baro_pressure_pa` | Statik atmosfer basıncı (Pa) |
| `84..87` | 4 B | `uint32_t` | `fault_mask` | Aktif hata bitmaskesi (Bölüm 3.5) |
| `88..89` | 2 B | `uint16_t` | `autopilot_mode` | `0=MANUAL`, `1=STABILIZE`, `2=ALT_HOLD`, `3=WAYPOINT_AUTO`, `4=RTL_FAILSAFE` |
| `90..91` | 2 B | `uint16_t` | `status_flags` | Bit0: Armed, Bit1: GPS Fix Valid, Bit2: PID Lock, Bit3: Loop Overrun, Bit4: Watchdog Alarm |
| `92..93` | 2 B | `uint16_t` | `crc16_ccitt` | `0..91` baytları üzerinden hesaplanan `CRC-16/CCITT-FALSE` |

### 3.4 `ControlFaultPacket` (`0x02`) & `CommandFaultPacket` (`0x03`, Toplam **42 Bayt**) ve `AckPacket` (`0x04`, **22 Bayt**)

| Ofset (Bayt) | Boyut | Tip | Alan Adı | Açıklama |
| :---: | :---: | :--- | :--- | :--- |
| `0..15` | 16 B | `PacketHeader` | `header` | Ortak başlık (`msg_type=0x02` veya `0x03`) |
| `16..19` | 4 B | `float` | `cmd_roll_rad` | Hedef yuvarlanma açısı (rad) |
| `20..23` | 4 B | `float` | `cmd_pitch_rad` | Hedef yunuslama açısı (rad) |
| `24..27` | 4 B | `float` | `cmd_alt_m` | Hedef irtifa (m) |
| `28..31` | 4 B | `float` | `cmd_airspeed_ms` | Hedef hava hızı (m/s) |
| `32..35` | 4 B | `uint32_t` | `inject_fault_mask` | Enjekte edilecek hata bitmaskesi |
| `36..39` | 4 B | `float` | `fault_param` | Hata şiddeti parametresi (ör. gürültü $\sigma$, kayıp oranı `0.0..1.0`, gecikme `ms`) |
| `40..41` | 2 B | `uint16_t` | `crc16_ccitt` | `0..39` baytları üzerinden `CRC-16/CCITT-FALSE` |

`AckPacket` (`MSG_TYPE = 0x04`, **22 Bayt**): `PacketHeader` (`0..15`) + `uint32_t acked_seq_num` (`16..19`) + `uint16_t crc16_ccitt` (`20..21`).

### 3.5 Hata Enjeksiyon Bitmaskesi (`fault_mask` / `inject_fault_mask`)

| Bit | Hex Değer | Sembol Adı | Uygulama Yeri | `fault_param` Anlamı |
| :---: | :---: | :--- | :--- | :--- |
| 0 | `0x0001` | `FAULT_IMU_BIAS_DRIFT` | Simulink / Köprü | Sürüklenme hızı (rad/s²) |
| 1 | `0x0002` | `FAULT_IMU_WHITE_NOISE` | Simulink / Köprü | Gauss standart sapması $\sigma$ |
| 2 | `0x0004` | `FAULT_GPS_DROPOUT` | Simulink / Köprü | `1.0` = Aktif, `0.0` = Kapalı |
| 3 | `0x0008` | `FAULT_GPS_SPOOF_OFFSET` | Simulink / Köprü | Konum sapma ofseti (metre) |
| 4 | `0x0010` | `FAULT_BARO_STUCK` | Simulink / Köprü | `1.0` = Son değerde dondur |
| 5 | `0x0020` | `FAULT_ACTUATOR_SATURATION` | Simulink | Maksimum kontrol yüzeyi sınırı (%) |
| 6 | `0x0040` | `FAULT_UDP_PACKET_DROP` | C++ Köprü | Paket düşürme olasılığı (`0.00` – `1.00`) |
| 7 | `0x0080` | `FAULT_UDP_LATENCY_SPIKE` | C++ Köprü | Yapay gecikme süresi (ms) |

### 3.6 `CRC-16/CCITT-FALSE` Doğrulama Standardı
* **Polinom:** `0x1021`
* **Başlangıç Değeri (Init):** `0xFFFF`
* **Yansıtma (RefIn / RefOut):** `false / false`
* **Son XOR (XorOut):** `0x0000`
* **Referans Test Vektörü:** ASCII `"123456789"` girdisi için beklenen çıktı `0x29B1`.
* **Boyut Güvencesi (C++17):** Faz 1'de `static_assert(sizeof(TelemetryPacket) == 94)` ve `static_assert(sizeof(ControlFaultPacket) == 42)` zorunludur.

### 3.7 Gerçek Zamanlı Veri ve Hata Enjeksiyonu Akış Diyagramı

```mermaid
sequenceDiagram
    participant SIM as MATLAB/Simulink (100 Hz)
    participant BR as C++17 HIL Bridge (100 Hz)
    participant CON as C# (.NET 8) Console

    loop Her 10 ms (100 Hz Nominal Döngü)
        SIM->>BR: UDP :14550 TelemetryPacket (94B, seq=N, CRC-16)
        Note over BR: Magic & CRC-16 doğrula<br/>Seq kaybı & Watchdog güncelle<br/>FaultInjector uygula<br/>SPSC RingBuffer'a yaz
        BR->>CON: UDP :14560 TelemetryPacket (94B, seq=N)
        BR->>SIM: UDP :14551 ControlFaultPacket (42B, setpoints + fault_mask)
    end

    Note over CON: Operatör "GPS Dropout" tetikler
    CON->>BR: TCP :14561 CommandFaultPacket (42B, mask=0x0004)
    BR->>CON: TCP :14561 AckPacket (22B, acked_seq)
    BR->>SIM: UDP :14551 ControlFaultPacket (mask=0x0004)
    SIM->>BR: UDP :14550 TelemetryPacket (GPS Fix=0, fault_mask=0x0004)
    BR->>CON: UDP :14560 TelemetryPacket (Alarm & PFD Güncellemesi)
```

---

## 4. Modern C++17 Gerçek Zamanlı İletişim Köprüsü Mimarisi (`bridge/`)

C++17 köprüsü, sistemin **gerçek zamanlı omurgası** olarak tasarlanır (`SYS-REQ-03`, `SYS-REQ-04`, `SYS-REQ-10`).

### 4.1 İş Parçacığı (Threading) Modeli
1. **Hot-Path Real-Time Thread (100 Hz):**
   * `std::chrono::steady_clock` tabanlı mutlak uyandırma zamanlayıcısı (`next_tick += 10ms`) ile kümülatif kayma (drift) engellenir.
   * Boost.Asio `io_context::poll()` (bloklamayan) ile `UDP :14550` ve `TCP :14561` soketlerinden gelen çerçeveler okunur.
   * Önceden ayrılmış (pre-allocated) sabit boyutlu gecikme kuyruğu (Latency Delay Ring) üzerinden yapay gecikme (`FAULT_UDP_LATENCY_SPIKE`) ve deterministik PRNG (`std::mt19937`, sabit seed ile tekrarlanabilir) üzerinden paket kaybı (`FAULT_UDP_PACKET_DROP`) uygulanır.
   * Sıcak yol boyunca **sıfır heap tahsisi** yapılır; paketler sabit dizi tamponları içinde işlenir.
2. **Async Disk Logger Thread (Background Consumer):**
   * Hot-Path iş parçacığının **Lock-Free SPSC Ring Buffer** (`std::atomic<size_t>` acquire/release bellek sıralaması) üzerine bıraktığı `LogRecord` (paket + alım/gönderim zaman damgaları + jitter) girdilerini toplu (batched) olarak `data/logs/<run_id>/telemetry.hilbin` dosyasına yazar.
   * Disk yavaşlasa dahi 100 Hz döngüsü asla bloklanmaz; taşma olursa `log_drop_count` artırılır.

---

## 5. C# (.NET 8) Taktik Operatör Konsolu Mimarisi (`console/`)

Operatör konsolu, **MVVM (Model-View-ViewModel)** mimarisiyle platform bağımsız (Avalonia UI veya Windows WPF) olarak geliştirilir (`SYS-REQ-08`, `SYS-REQ-09`).

### 5.1 Ağ ve Arayüz İzolasyonu
* **Ağ Katmanı (`AeroSim.Core`):** `System.Net.Sockets.Socket` / `UdpClient` üzerinden 100 Hz hızında asenkron veri okur; `System.Buffers.Binary.BinaryPrimitives` ile sıfır kopyalı/düşük GC baskılı serileştirme yapar.
* **UI Katmanı (`AeroSim.UI`):** Ağ iş parçacığından doğrudan UI kontrolü güncellenmez. `DispatcherTimer` ($\ge 30\text{ FPS}$, $\sim 33\text{ ms}$) ile `TelemetryStateStore` içindeki son enstantane (snapshot) ve kayan pencere grafik verileri çekilerek Yapay Ufuk (PFD) ve canlı grafikler çizilir.

### 5.2 Watchdog ve Failsafe Durum Makinesi

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED : Uygulama Başlangıcı
    DISCONNECTED --> NOMINAL : İlk geçerli CRC-16 TelemetryPacket (seq=N)
    NOMINAL --> DEGRADED : Paket kaybı > %5 veya tekil sensör hatası (fault_mask != 0)
    DEGRADED --> NOMINAL : Kayıp <= %1 ve fault_mask == 0
    NOMINAL --> FAILSAFE_ALARM : Heartbeat zaman aşımı (> 500 ms) veya Kritik Çift Hata (GPS+IMU)
    DEGRADED --> FAILSAFE_ALARM : Heartbeat zaman aşımı (> 500 ms) veya Kritik Çift Hata
    FAILSAFE_ALARM --> NOMINAL : Bağlantı geri gelir + Operatör onaylı Failsafe Reset (TCP ACK)
```

---

## 6. Python 3.11+ Koşu Sonrası Analitik ve V-Model Raporlama Mimarisi (`analytics/`)

* **İkili Çözücü (`struct.unpack('<HBB...')`):** `.hilbin` kayıtlarını `ARCHITECTURE.md` Bölüm 3 yerleşimine göre okur; `numpy` ve `pandas` DataFrame yapısına dönüştürür.
* **KPI Motoru:** Uçtan uca gecikme ($p_{50}, p_{95}, p_{99}, \max$), döngü jitter dağılımı, paket kayıp yüzdesi, CRC hata sayısı, PID yükselme/yerleşme süresi ve aşım (overshoot) metriklerini hesaplar.
* **Otomatik V-Model Raporlayıcı:** Hesaplanan metrikleri `V_MODEL_TEST_PLAN.md` eşik değerleriyle karşılaştırarak `docs/vmodel_report_<run_id>.md` dosyasını ve destekleyici zaman serisi grafiklerini otomatik olarak üretir.

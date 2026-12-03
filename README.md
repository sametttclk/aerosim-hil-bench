# aerosim-hil-bench

**Real-Time UAV Hardware-in-the-Loop (HIL) Simulation, Fault Injection & Telemetry Verification Bench**

[![Phase](https://img.shields.io/badge/Phase-0%20Specification%20%26%20Architecture-blue)](#development-roadmap)
[![Physics](https://img.shields.io/badge/Plant-MATLAB%20%2F%20Simulink%20(6--DOF)-orange)](#technology-stack--engineering-rationale)
[![Bridge](https://img.shields.io/badge/Bridge-C%2B%2B17%20%7C%20Boost.Asio%20(100%20Hz)-00599C)](#technology-stack--engineering-rationale)
[![Console](https://img.shields.io/badge/Console-C%23%20.NET%208%20(WPF%2FAvalonia)-512BD4)](#technology-stack--engineering-rationale)
[![Verification](https://img.shields.io/badge/V--Model-Python%203.11%2B%20%7C%20GTest%20%7C%20xUnit-3776AB)](#v-model-verification--traceability)

---

## Overview

`aerosim-hil-bench` is a defense-grade **Hardware-in-the-Loop (HIL)** simulation and verification test bench engineered to validate Unmanned Aerial Vehicle (UAV) flight control, sensor processing, and fault resilience under deterministic real-time constraints.

The platform couples a **MATLAB/Simulink 3-DOF/6-DOF flight dynamics & PID autopilot model** with a **low-latency Modern C++17 real-time UDP/TCP telemetry bridge** operating at **100 Hz** ($\Delta t = 10\text{ ms}$), a **C# (.NET 8) tactical operator & fault-injection console**, and a **Python 3.11+ automated V-Model verification pipeline**.

### Key Engineering Capabilities
* **Deterministic 100 Hz Real-Time HIL Loop:** Fixed-step RK4 (`ode4`) flight simulation synchronized with a zero-allocation hot-path C++17 bridge targeting **p99 end-to-end latency $\le 10\text{ ms}$** and **jitter $< 1.5\text{ ms}$**.
* **Packed Binary Wire Protocol with CRC-16:** Compact little-endian binary framing (`94-byte` telemetry / `42-byte` command-fault packets) protected by `0xA55A` sync magic, monotonic sequence numbering, and `CRC-16/CCITT-FALSE` integrity verification.
* **Runtime Fault & Sensor Noise Injection:** Live injection of IMU white noise, gyro bias drift, GPS dropout/spoofing, barometer freeze, actuator saturation, UDP packet loss (up to 20%), and artificial latency spikes.
* **Tactical Operator Console:** Real-time Primary Flight Display (Artificial Horizon), multi-channel live telemetry plots, autopilot setpoint controls, watchdog failsafe alarms (`RTL_FAILSAFE`), and one-click fault triggers.
* **V-Model Systems Engineering Rigor:** Full bi-directional Requirements Traceability Matrix (RTM) mapping `SYS-REQ-01..10` to automated verification test cases `TC-01..12` and post-run KPI reports.

---

## HIL Real-Time Data Loop Architecture

```mermaid
flowchart LR
    subgraph SIM["MATLAB / Simulink Plant (100 Hz, RK4 ode4)"]
        FD["6-DOF / 3-DOF Flight Dynamics"]
        AP["PID Autopilot & Failsafe"]
        SENS["Sensor Models (IMU, GPS, Baro) + Noise/Fault Blocks"]
        FD --> SENS
        AP --> FD
    end

    subgraph BRIDGE["C++17 Real-Time HIL Bridge (100 Hz Deterministic Loop)"]
        RX["UDP Ingest :14550 + CRC-16 Verify"]
        FI["Fault Injection Engine (Noise, Drop, Latency)"]
        TX_SIM["UDP Control/Fault TX :14551"]
        TX_CON["UDP Telemetry TX :14560"]
        TCP_CMD["TCP Command Server :14561"]
        LOG["Lock-Free SPSC Ring Buffer -> Binary Logger"]
        RX --> FI
        FI --> TX_CON
        FI --> LOG
        TCP_CMD --> FI
        TCP_CMD --> TX_SIM
    end

    subgraph CONSOLE["C# (.NET 8) Tactical Operator Console"]
        NET["Async UDP/TCP Client + Watchdog"]
        PFD["Artificial Horizon (PFD) & Live Plots (>=30 FPS)"]
        CTRL["Autopilot Setpoints & Fault Triggers"]
        NET --> PFD
        CTRL --> NET
    end

    subgraph ANALYTICS["Python 3.11+ V-Model Analytics"]
        DEC["Binary Log Decoder (.hilbin / .csv)"]
        KPI["Latency, Jitter, Loss & Tracking KPIs"]
        REP["Automated V-Model Pass/Fail Report"]
        DEC --> KPI --> REP
    end

    SENS -- "UDP :14550 (94B Telemetry + CRC-16)" --> RX
    TX_SIM -- "UDP :14551 (42B Control/Fault + CRC-16)" --> AP
    TX_CON -- "UDP :14560 (94B Telemetry)" --> NET
    NET -- "TCP :14561 (42B Reliable Commands/Faults + ACK)" --> TCP_CMD
    LOG -. "Post-Run .hilbin Logs" .-> DEC
```

---

## Technology Stack & Engineering Rationale

| Subsystem | Technology | Engineering Rationale |
| :--- | :--- | :--- |
| **Flight Physics & Control** | **MATLAB & Simulink** (`ode4` RK4, Bus objects, `.m` scripts) | Industry standard in aerospace/defense for rapid 3-DOF/6-DOF modeling, trim/linearization analysis, PID tuning, and deterministic fixed-step plant execution. |
| **Real-Time Communication Bridge** | **Modern C++17** (`Boost.Asio`, POSIX/Winsock UDP & TCP, CMake) | Predictable sub-millisecond timing without garbage collection pauses; supports zero-allocation hot paths, `#pragma pack(1)` binary serialization, and lock-free SPSC logging. |
| **Tactical Operator & Test Console** | **C# (.NET 8)** (WPF / Avalonia, MVVM) | High-productivity desktop UI ecosystem with hardware-accelerated rendering for smooth Artificial Horizon (PFD) and live charting, decoupled cleanly from async network I/O. |
| **Post-Run Analytics & V-Model Reporting** | **Python 3.11+** (`numpy`, `pandas`, `matplotlib`, `pytest`) | Rapid numerical analysis of high-rate binary telemetry logs to compute latency percentiles (p50/p95/p99), jitter histograms, tracking error, and automated Pass/Fail compliance reports. |
| **Automated Verification** | **GoogleTest (C++)**, **xUnit (C#)**, **pytest (Python)** | Enforces cross-language binary ABI parity (`TC-04`), CRC-16 integrity (`TC-05`), real-time determinism (`TC-02`), and repeatable V-Model regression testing. |

---

## Repository Structure

```text
aerosim-hil-bench/
├── PROJECT.md                # Project constitution, RT rules, AI guidelines & Phase 0–5 roadmap
├── README.md                 # Portfolio showcase & quick-start guide (this file)
├── ARCHITECTURE.md           # C4 (C1/C2/C3) diagrams, 6-DOF/3-DOF math & binary UDP/TCP protocol
├── V_MODEL_TEST_PLAN.md      # SYS-REQ-01..10, Requirements Traceability Matrix & TC-01..12
├── sim/                      # MATLAB/Simulink 3-DOF/6-DOF models, bus definitions & .m scripts
├── bridge/                   # C++17 Boost.Asio 100 Hz HIL bridge, fault engine & GoogleTest suite
├── console/                  # C# (.NET 8) tactical operator UI, MVVM core & xUnit suite
├── analytics/                # Python 3.11+ binary log parser & automated V-Model report generator
├── scenarios/                # Declarative HIL mission & fault-injection scenario definitions
├── docs/                     # Generated V-Model verification reports & ADRs
└── data/                     # Runtime telemetry logs (.hilbin / .csv)
```

---

## Setup & Execution Guide

> **Note:** The repository is currently at **Phase 0 (Specification & Architecture)**. The commands below define the canonical build and execution workflow to be implemented across Phases 1–4.

### Prerequisites
* **MATLAB / Simulink R2023b+** *(optional for CI/local bridge testing via the planned software plant emulator)*
* **C++17 Compiler** (MSVC 2022 / GCC 11+ / Clang 14+), **CMake 3.22+**, **Boost (Asio)**
* **.NET 8 SDK**
* **Python 3.11+**

### 1. Build & Test the C++17 HIL Bridge (Phase 1)
```bash
cmake -S bridge -B bridge/build -DCMAKE_BUILD_TYPE=Release
cmake --build bridge/build --config Release
ctest --test-dir bridge/build --output-on-failure
```

### 2. Launch the Flight Dynamics Plant (Phase 2)
Open MATLAB in the repository root and run:
```matlab
run('sim/scripts/init_uav_hil.m');
open_system('sim/models/uav_6dof_hil.slx');
% Start 100 Hz real-time pacing simulation (UDP TX :14550 / RX :14551)
```

### 3. Run the C++17 Bridge & C# (.NET 8) Operator Console (Phases 1 & 3)
```bash
# Terminal 1 — Start deterministic 100 Hz HIL Bridge with binary logging
./bridge/build/aerosim_bridge --rate-hz 100 --log-dir data/logs/run_001

# Terminal 2 — Launch Tactical Operator Console
dotnet test console/AeroSim.Console.sln
dotnet run --project console/src/AeroSim.UI
```

### 4. Generate Automated V-Model Verification Report (Phase 4)
```bash
pip install -e analytics[dev]
pytest analytics/tests
python -m aerosim_analytics.report --input data/logs/run_001 --output docs/vmodel_report_run_001.md
```

---

## V-Model Verification & Traceability

All engineering artifacts follow strict **V-Model** verification discipline:
* **System Requirements:** `SYS-REQ-01` through `SYS-REQ-10` (Dynamics Fidelity, PID Stabilization, 100 Hz Determinism, $\le 10\text{ ms}$ Latency, Binary CRC-16, Packet Loss Resilience, Fault Injection, Operator UI, Watchdog Failsafe, Automated Reporting).
* **Verification Suite:** `TC-01` through `TC-12` covering unit, integration, fault-injection, and end-to-end HIL system validation.

See the full specifications:
* [PROJECT.md](PROJECT.md) — Project Constitution, Real-Time Rules & Roadmap
* [ARCHITECTURE.md](ARCHITECTURE.md) — C4 Architecture, 6-DOF/3-DOF Math & Binary Protocol Spec
* [V_MODEL_TEST_PLAN.md](V_MODEL_TEST_PLAN.md) — Requirements, RTM & Verification Test Cases

---

## Development Roadmap

* [x] **Phase 0:** Specification, C4 Architecture, Binary Protocol Contract & V-Model Test Plan
* [ ] **Phase 1:** C++17 Real-Time 100 Hz HIL Bridge, Fault Engine & GoogleTest Suite
* [ ] **Phase 2:** MATLAB/Simulink 3-DOF/6-DOF Flight Model, PID Autopilot & Plant Emulator
* [ ] **Phase 3:** C# (.NET 8) Tactical Operator Console (Artificial Horizon, Live Plots, Fault Matrix)
* [ ] **Phase 4:** Python 3.11+ Post-Run Log Analytics & Automated V-Model Report Generator
* [ ] **Phase 5:** End-to-End HIL Verification Campaign (`TC-01..12`) & `v1.0.0` Release

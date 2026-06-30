# Distribution Feeder HIL Testbed

**Real-time Simscape Electrical models of a multi-feeder distribution network, built for Hardware-in-the-Loop (HIL) deployment on OPAL-RT and SCADA integration testing over Modbus, DNP3, and other industrial protocols.**

![MATLAB](https://img.shields.io/badge/MATLAB-R2025a-orange)
![Simulink](https://img.shields.io/badge/Simulink-Simscape%20Electrical-blue)
![HIL Target](https://img.shields.io/badge/HIL%20Target-OPAL--RT-red)
![Status](https://img.shields.io/badge/status-active%20development-yellow)

---

## Table of Contents

- [Overview](#overview)
- [Repository Structure](#repository-structure)
- [Models](#models)
  - [`NEW_model.slx` — Baseline Network](#new_modelslx--baseline-network)
  - [`New_arch_Model.slx` — Real-Time HIL Architecture](#new_arch_modelslx--real-time-hil-architecture)
- [System Architecture](#system-architecture)
- [OPAL-RT Integration](#opal-rt-integration)
- [Communication Protocols](#communication-protocols)
- [Signal / Point Reference](#signal--point-reference)
- [Requirements](#requirements)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [Repository Conventions](#repository-conventions)
- [License](#license)

---

## Overview

This repository hosts the Simulink/Simscape Electrical models for a distribution feeder testbed used to validate protection, automation, and SCADA logic against a realistic, real-time power network simulation. The network is designed to run on an **OPAL-RT** real-time target, with measurement and control points exposed to external SCADA masters, relay test sets, or HMIs over **Modbus**, **DNP3**, and other substation communication protocols.

The repository currently contains two models representing successive stages of the same network architecture, and is expected to grow as additional load models, protocol drivers, and validation scripts are added.

## Repository Structure

```
.
├── NEW_model.slx          # Baseline 4-feeder distribution network
├── New_arch_Model.slx     # Real-time, fault-injectable HIL architecture
├── docs/                  # (planned) architecture notes, point lists, test plans
├── opal-rt/                # (planned) RT-LAB project files, target configuration
└── README.md
```

> This structure will expand over time. New load models, protocol gateway code, and OPAL-RT project files should be added under clearly named subfolders rather than the repository root — see [Repository Conventions](#repository-conventions).

## Models

### `NEW_model.slx` — Baseline Network

A reduced-order distribution network used as the connectivity and load-flow baseline before introducing real-time and fault-injection complexity.

**Topology:** Three-Phase Source → Two-Winding Transformer → two Three-Phase PI-Section Lines → two Three-Phase Breakers → four feeder subsystems (`Subsystem1`–`Subsystem4`).

**Per-feeder content (representative):** an induction motor load (`Asynchronous Machine, SI Units`), parallel RLC branches, a breaker, three-phase V-I measurement, and RMS blocks for voltage/current magnitude.

**Use case:** quick simulation/connectivity smoke-testing — confirming load flow, breaker behavior, and measurement wiring before deploying the heavier real-time model.

### `New_arch_Model.slx` — Real-Time HIL Architecture

The primary HIL model, built for deployment on a real-time target with external fault injection and SCADA-facing I/O.

**Topology:** Three-Phase Source → Transformer → four explicitly named feeders (`FEEDER_1`–`FEEDER_4`, modeled as reusable subsystem references), each instrumented with three-phase V-I measurement and RMS blocks, plus a rectifier stage (`Universal Bridge`) and a `Three-Phase Dynamic Load`.

**Fault injection:** four `Three-Phase Fault` blocks (one per feeder) driven by command inputs `cmd_F1`–`cmd_F4`, reporting status on `fault_F1`–`fault_F4`.

**I/O buses:** `DI_Bus` and `IR_Bus` aggregate digital/indication signals for external interfacing; `Bus Selector` blocks break these out for individual point mapping.

**Real-time core:** a `Real-Time Synchronization` block aligns the model's execution with wall-clock/external I/O timing — this is the block to configure first when bringing the model up on the OPAL-RT target.

**Instrumentation:** nine `RMS` blocks and a `Fourier` block (harmonic/THD analysis) across the feeders, with `To Workspace` logging for offline validation alongside live HIL operation.

**Use case:** the deployment target for OPAL-RT execution, fault-injection testing, and protection/SCADA validation.

## System Architecture

```
┌───────────────────────────┐      I/O bus       ┌──────────────────────────┐      Modbus /      ┌───────────────────────┐
│   New_arch_Model.slx       │◄───────────────────►│   OPAL-RT Target         │      DNP3 /        │   SCADA Master /       │
│   (Simscape Electrical,    │  cmd_F1–F4,          │   (RT-LAB + I/O /        │      IEC 61850 /   │   Protection Relay /   │
│   real-time core)          │  fault_F1–F4,         │   protocol gateway)      │      OPC UA        │   HMI / Test Set       │
│                             │  DI_Bus / IR_Bus      │                         │◄───────────────────►│                       │
└───────────────────────────┘                       └──────────────────────────┘                     └───────────────────────┘
```

- The model executes in real time on the OPAL-RT target.
- Feeder measurements (V, I, RMS, power) and fault/breaker status flow out to the protocol gateway.
- SCADA/relay commands (fault triggers, breaker operations) flow back in through `cmd_F1`–`cmd_F4` and the digital I/O buses.

## OPAL-RT Integration

`New_arch_Model.slx` is structured for OPAL-RT deployment via **RT-LAB**:

1. Partition the model into solver-side and console/I/O subsystems as required by your RT-LAB project conventions, isolating the solver-critical electrical network from the I/O and protocol-facing signal conditioning.
2. Configure the `Real-Time Synchronization` block to match your target's base sample time and the solver (ARTEMiS/eHS, or the standard Simscape solver, depending on your OPAL-RT license and target) — confirm against your specific OP4xxx/OP5xxx hardware configuration.
3. Map `cmd_F1`–`cmd_F4`, `fault_F1`–`fault_F4`, and the `DI_Bus`/`IR_Bus` points to OPAL-RT analog/digital I/O channels or to the protocol blockset (Modbus/DNP3) available in your RT-LAB toolbox license.
4. Validate open-loop (model running, no external commands) before closing the loop with the SCADA master or relay test set.

> OPAL-RT toolbox/blockset names and exact partitioning requirements vary by RT-LAB version and license — confirm specifics against your installed RT-LAB documentation before final deployment.

## Communication Protocols

| Protocol | Typical Role Here | Notes |
|---|---|---|
| **Modbus** (TCP / RTU) | OPAL-RT target as Modbus slave/server; SCADA master polls | Simplest path for early integration testing; use TCP for lab Ethernet, RTU for legacy serial RTU emulation |
| **DNP3** | OPAL-RT target as DNP3 Outstation; SCADA/relay test set as Master | Preferred for protection-timing and feeder-automation validation — event classing and time-stamped binary inputs suit the `fault_F1`–`F4` signals well |
| **IEC 61850 (GOOSE/MMS)** | Optional, future | For emulating substation IED-to-IED communication once Modbus/DNP3 connectivity is validated |
| **OPC UA** | Optional, future | Convenient if the HMI/historian layer is OPC-UA based rather than a classic protection master |

## Signal / Point Reference

| Signal | Model | Suggested Point Type |
|---|---|---|
| `FEEDER_1`–`FEEDER_4` V, I, RMS | `New_arch_Model.slx` | Modbus Input Register / DNP3 Analog Input (Group 30) |
| `cmd_F1`–`cmd_F4` | `New_arch_Model.slx` | Modbus Coil / DNP3 Binary Output (Group 10/12) |
| `fault_F1`–`fault_F4` | `New_arch_Model.slx` | Modbus Discrete Input / DNP3 Binary Input (Group 1) |
| `DI_Bus` / `IR_Bus` points | `New_arch_Model.slx` | Modbus Discrete Input / DNP3 Binary Input |
| Breaker status (`Subsystem1`–`4`) | `NEW_model.slx` | Modbus Discrete Input / DNP3 Binary Input |
| Feeder V-I / RMS | `NEW_model.slx` | Modbus Input Register / DNP3 Analog Input (Group 30) |

Final register/point **addresses** depend on your protocol gateway configuration and should be tracked in `docs/point-list.xlsx` (or equivalent) once finalized — keep that file versioned alongside model changes so the two stay in sync.

## Requirements

- MATLAB/Simulink **R2025a**
- **Simscape Electrical** (Specialized Power Systems library)
- **OPAL-RT RT-LAB** and a supported target (e.g., OP4xxx/OP5xxx series)
- A Modbus and/or DNP3 driver/gateway compatible with your RT-LAB toolbox or external middleware
- A SCADA master, DNP3 test set, or HMI for closed-loop validation

## Getting Started

```bash
git clone <repository-url>
cd <repository-name>
```

1. Open `NEW_model.slx` in MATLAB R2025a and run a standard (non-real-time) simulation to confirm the network and load flow.
2. Open `New_arch_Model.slx`; review the `Real-Time Synchronization` block and fault-injection buses.
3. Build and deploy `New_arch_Model.slx` through RT-LAB to your OPAL-RT target.
4. Bring up the Modbus/DNP3 gateway and validate each point in the [Signal / Point Reference](#signal--point-reference) table before enabling closed-loop fault-injection testing.

## Roadmap

- [ ] Add component-level load models (motor, drive, and facility-load subsystems) as standalone files
- [ ] Add `opal-rt/` RT-LAB project and target configuration files
- [ ] Add Modbus gateway configuration/point list
- [ ] Add DNP3 outstation configuration/point list
- [ ] Add automated validation scripts for closed-loop HIL tests
- [ ] Add `docs/` architecture notes and finalized point-list spreadsheet

## Repository Conventions

- Keep new models at the repository root only if they are top-level network/integration models; place component-level or supporting models in clearly named subfolders (e.g., `loads/`, `opal-rt/`, `docs/`).
- Use descriptive, consistent file names (`<Asset>_model.slx` or `<Network>_arch_Model.slx`) so the model's role is clear without opening it.
- Update this README's [Repository Structure](#repository-structure) and [Roadmap](#roadmap) sections whenever a new file is added, so the documentation tracks the repository in real time.

## License

*Add your license here (e.g., MIT, proprietary/internal-use-only) before making this repository public.*

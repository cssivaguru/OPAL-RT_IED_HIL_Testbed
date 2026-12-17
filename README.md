# Distribution Feeder HIL Testbed

A real-time model of an 11 kV / 415 V distribution network with four feeders, running on an OPAL-RT target. Two IEC 61850 IEDs trip the feeder breakers over GOOSE, and a Modbus TCP slave publishes measurements and status to SCADA.

## How it works

```mermaid
flowchart LR
    SCADA[SCADA master]
    IED1[IED-1<br/>Feeders 1 and 2]
    IED2[IED-2<br/>Feeders 3 and 4]
    PANEL[Feeder_Monitor<br/>operator panel]

    subgraph OPAL[OPAL-RT target]
        GOOSE[IEC 61850 driver<br/>GOOSE subscriber]
        MODEL[RT_model_grouped<br/>SM_Grid]
        MODBUS[Modbus TCP slave]
    end

    SCADA -- trip / close command --> IED1
    SCADA -- trip / close command --> IED2
    IED1 -- GOOSE --> GOOSE
    IED2 -- GOOSE --> GOOSE
    GOOSE -- trip_F1 to trip_F4 --> MODEL
    MODEL -- measurements and status --> MODBUS
    MODBUS -- polled by --> SCADA
    PANEL -- inject fault F1 to F4 --> MODEL
    MODEL -- live values --> PANEL
```

1. A fault is injected on a feeder from the `Feeder_Monitor` panel.
2. The model updates the feeder voltages, currents and fault status, which appear on the panel and in the Modbus registers.
3. SCADA sends a trip command to the IED responsible for that feeder.
4. The IED publishes the command in its GOOSE message.
5. The model receives it as `trip_Fx` and opens the breaker. The new breaker status goes back to SCADA over Modbus.

Trips are commanded, not automatic: the model contains no overcurrent or other protection logic.

## Repository contents

| Path | Purpose |
|---|---|
| `New_model/NEW_model.slx` | Baseline network with four identical motor-load subsystems, for offline studies |
| `New_arch_model/New_arch_Model.slx` | Four-feeder model with Modbus-style signal buses, driven from MATLAB workspace variables |
| `model_four_feeder/RT_model.slx` | Fixed-step, discrete version of the four-feeder model, for offline checks before deployment |
| `four_feeder/four_feeder/models/RT_model_grouped/RT_model_grouped.slx` | **RT-LAB model that runs on the target** |

The first two folders also contain a PDF describing the model.

## Real-time model

`RT_model_grouped.slx` runs at a fixed step of 100 µs and is split into two RT-LAB subsystems:

- **`SM_Grid`** runs on the target: network, breakers, faults, measurements and I/O.
- **`SC_Console`** runs on the host: breaker states and motor speeds.

An 11 kV, 50 Hz source supplies a 415 V busbar through a 1 MVA transformer. Each feeder has its own breaker, V-I measurement and three-phase fault block.

| Feeder | Main load | IED |
|---|---|---|
| 1 | 56 kW induction motor | IED-1 |
| 2 | Universal bridge (rectifier) with RLC load; voltage THD is measured here | IED-1 |
| 3 | 50 kW / 25 kvar load | IED-2 |
| 4 | 22 kW induction motor | IED-2 |

## Signal map

### Trip commands (GOOSE to model)

`1` opens the breaker and `0` closes it.

| IED | GOOSE ID | Data attribute | Model input |
|---|---|---|---|
| IED-1 | `GSE_CB_ID1` | `LIGGIO1.In1.stVal` | `trip_F1` |
| IED-1 | `GSE_CB_ID1` | `LIGGIO1.In2.stVal` | `trip_F2` |
| IED-2 | `GSE_CB_ID2` | `LIGGIO1.In1.stVal` | `trip_F3` |
| IED-2 | `GSE_CB_ID2` | `LIGGIO1.In2.stVal` | `trip_F4` |

### Modbus discrete inputs

Breaker status is `1` when closed. Fault status is `1` while a fault is applied. All Modbus addresses below are zero-based.

| Address | Signal | Address | Signal |
|---|---|---|---|
| 0 | Feeder 1 breaker | 4 | Feeder 3 breaker |
| 1 | Feeder 2 breaker | 5 | Feeder 4 breaker |
| 2 | Feeder 1 fault | 6 | Feeder 3 fault |
| 3 | Feeder 2 fault | 7 | Feeder 4 fault |

### Modbus input registers

Values are RMS, scaled to unsigned 16-bit integers. Each group of three is phases A, B and C; voltages are phase-to-ground.

| Address | Signal | Divide by |
|---|---|---|
| 0–2 | Bus voltage (IED-1 group) | 10 → V |
| 3–5 | Feeder 1 voltage | 10 → V |
| 6–8 | Feeder 1 current | 5 → A |
| 9–11 | Feeder 2 voltage | 10 → V |
| 12–14 | Feeder 2 current | 5 → A |
| 15 | Feeder 2 voltage THD, phase A | 100 → % |
| 16–18 | Bus voltage (IED-2 group) | 10 → V |
| 19–21 | Feeder 3 voltage | 10 → V |
| 22–24 | Feeder 3 current | 5 → A |
| 25–27 | Feeder 4 voltage | 10 → V |
| 28–30 | Feeder 4 current | 5 → A |

## Requirements

- MATLAB/Simulink with Simscape Electrical: R2024b for the real-time models, R2025a for `NEW_model.slx` and `New_arch_Model.slx`
- Simulink Desktop Real-Time, for the synchronization block in `New_arch_Model.slx`
- RT-LAB 2025.3 with ARTEMiS, and a supported OPAL-RT target
- RT-LAB IEC 61850 and Modbus Slave drivers
- Two IEC 61850 IEDs with GOOSE publishing, and their CID files
- A SCADA master that supports Modbus TCP and can command the IEDs

## Getting started

1. **Check the model offline.** Run `RT_model.slx` in Simulink. Set a `cmd_Fx` constant to switch a breaker and a `fault_Fx` constant to apply a fault.
2. **Create the RT-LAB project.** Add `RT_model_grouped.slx` to a new project, then build it for your target.
3. **Configure IEC 61850.** Import both CID files, enable GOOSE subscription on the network interface connected to the IEDs, and connect the four trip signals as shown above.
4. **Configure Modbus.** Add a TCP slave on an interface that the SCADA master can reach, then create the points in the signal map and connect them to `IED1_analog`, `IED1_status`, `IED2_analog` and `IED2_status`.
5. **Build the operator panel.** Connect the `fault_F1`–`fault_F4` values to controls and the measurements to displays.
6. **Load and run the model.** With no faults or trips active, confirm that all four breakers read closed.
7. **Test the loop one feeder at a time.** Inject a fault, send the trip, confirm the breaker opens, then clear the fault and close the breaker.

## Site-specific configuration

RT-LAB project settings, driver configuration and CID files are not included because they contain lab network details. Use the addresses for your own network, and do not commit them or include them in issues or screenshots.

## Planned

- DNP3 outstation for time-stamped event reporting

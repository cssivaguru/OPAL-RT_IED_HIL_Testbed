# Distribution Feeder HIL Testbed

Simulink/Simscape Electrical models of a multi-feeder distribution network, built for real-time deployment on OPAL-RT and SCADA integration testing over Modbus and DNP3.

## Models

**`NEW_model.slx`** — Baseline network: source → transformer → two transmission lines → breakers → four feeder loads (induction motors + RLC). Used for quick load-flow and connectivity checks.

**`New_arch_Model.slx`** — Real-time HIL model: four named feeders (`FEEDER_1`–`FEEDER_4`) with fault injection (`cmd_F1`–`cmd_F4` in, `fault_F1`–`fault_F4` out), digital I/O buses, and a Real-Time Synchronization block for OPAL-RT deployment. This is the model used for protection/SCADA testing.

## Architecture

```
New_arch_Model.slx (on OPAL-RT) <--I/O--> Protocol Gateway <--Modbus / DNP3--> SCADA Master / Relay Test Set
```

- Feeder voltages, currents, and fault/breaker status are exposed outward as measurement points.
- Fault and breaker commands come in from the SCADA master through `cmd_F1`–`cmd_F4` and the digital I/O buses.

## Communication Protocols

- **Modbus (TCP/RTU):** OPAL-RT target as slave; SCADA polls measurement registers and writes command coils.
- **DNP3:** OPAL-RT target as Outstation; preferred for fault/event reporting due to time-stamped binary inputs.
- **Others (IEC 61850, OPC UA):** planned for later integration once Modbus/DNP3 are validated.

## Requirements

- MATLAB/Simulink R2025a + Simscape Electrical
- OPAL-RT RT-LAB and a supported target
- Modbus/DNP3 gateway or driver
- SCADA master or relay test set for closed-loop testing

## Getting Started

1. Open `NEW_model.slx` and run a standard simulation to confirm the network behaves as expected.
2. Open `New_arch_Model.slx`, configure the Real-Time Synchronization block, and deploy to the OPAL-RT target via RT-LAB.
3. Connect the Modbus/DNP3 gateway and verify each measurement and command point before running closed-loop fault tests.

## Notes

Register/point addresses are not finalized in this repo — they depend on the gateway setup and should be documented separately once configured.

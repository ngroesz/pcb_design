# Turret Board Assembly Sheet

## Component Values

| Reference | Value | Notes |
| --- | --- | --- |
| R1 | 680k Ω | IR Tx - 680k Ω is a good compromise between retaining range and avoiding reflection |
| R2 | 47 Ω| IR Beacon - We want the beacon as bright as possible. 47 Ω is near the upper limit while retaining durability |
| R3 | 10k Ω | |
| R4 | 100 Ω | |
| C1 | 10uF | |
| C2 | 100nF | |
| C3 | 100nF ||
| C4 | 10uF ||

## Hookup Designations

| Connection | Pins |
| --- | --- |
| IRRx | 1: IRRx 2: Gnd 3: Vcc |
| Power | 1: Vcc 2: Gnd |
| IRTx | 1: Gnd 2: IRTx |
| Distance | 1: 3.3V 2: Gnd 3: SDA 4: SLC |
| SigIn | 1: IRRx 2: IRTx 3: SDA 4: SLC |
| Beacon | 1. Gnd 2. Vcc |

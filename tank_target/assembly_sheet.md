# Tank Trainer Assembly Sheet

Note that this is a cheat-sheet used for convenience but that the BOM is the official source of truth for component values.

## Component Values

| Reference | Value | Notes |
| --- | --- | --- |
| C1 | 10uF | |
| C2 | 100nF | |
| C3 | 10uF | |
| C5 | 22pF | C5 and C6 are in the wrong places |
| C6 | 100nF | C5 and C6 are in the wrong places |
| R1 | 47 ohm | Beacon 1 |
| R2 | 680 ohm | IR Tx |
| R3 | 100 ohm |  LED 1
| R4 | 100 ohm | LED 2
| R5 | 10k ohm |

## Hookups

LED1:
  1: 5V
  2: Ground

LED2:
  1: Ground
  2: 5V

IR Rx:
  1: Signal
  2: Gnd
  3: V+

IR Tx:
  1: Gnd
  2: Signal

Beacon:
  1: Gnd
  2: V+

Power In:
  1: Vs
  2: Gnd

# Circuit diagram

> Untested design. Read the [disclaimer](../DISCLAIMER.md) first. Check every connection against the real modules, because pin order and labels vary between sellers.

## Sheet 1: power path

![Power path: adapter, charger, battery, backup converter, 15 V bus and outputs](images/circuit-power.svg)

## Sheet 2: ESP32 and control

![Control: ESP32, I2C buses, mains sense, load switch, charger and HC2 control, serial links](images/circuit-control.svg)

## Nets

| Net | Meaning |
|---|---|
| `ADP_15V` | Adapter voltage, before the ideal diode. Present only with mains |
| `BUS_15V` | Combined 15 V rail, from the adapter or the battery |
| `VBAT` | Battery voltage, after the fuse and shunt |
| `VINSEN` | Charger enable. Pulled low to stop charging |
| `HC2_EN` | 12 V converter enable. Pulled low to switch the HC2 off |
| `5V_ESP`, `3V3` | ESP32 supply, and the ESP32 board's 3.3 V output |

## Parts

| Ref | Part | Notes |
|---|---|---|
| J1 | 15 V / 4 A adapter | |
| J2, J3 | 5.5/2.1 mm plugs, centre positive | HC4 (15 V) and HC2 (12 V). **Label them clearly: 15 V must not reach the HC2** |
| BT1 | 4S LiFePO4 pack with balancing BMS | |
| F1 | 5 A | Adapter |
| F2 | 2 A | Charger |
| F3 | 7.5 A | Battery. Mount it at the pack |
| F4, F5 | 3 A | HC4 and HC2 |
| F6 | 1 A | ESP32 supply |
| D1, D2 | Ideal diode modules | 30 V or more, 5 A or more |
| C1 | 470 µF, 25 V, low ESR | Supports the bus during switchover |
| RS1, RS2, RS3 | 10 mΩ, 1 %, 1 W | See below |
| U1 | IP2365 charger module | [Modified](charger-modification.md) |
| U2 | IP2368 module | 4S LiFePO4, 45 W output |
| U3 | IP2721 PD trigger | 15 V |
| U4 | Mini560 PRO, 12 V version | 14–32 V input, 3 A, on unless EN is pulled low. These are seller figures: confirm them on the real module |
| U5 | 5 V buck module | 0.5 A or more, low idle current |
| U6, U7, U8 | INA226 modules | Addresses 0x40, 0x41, 0x44 |
| U9 | ESP32-WROOM dev board | GPIO16 and GPIO17 are not available on WROVER modules |
| U10, U11 | USB-serial adapters with 3.3 V logic | |
| Q1 | AO4407A or similar P-channel MOSFET | 30 V, gate rated for ±20 V or more |
| Q2–Q5 | 2N7002 | |
| R1–R4 | 4.7 kΩ | I2C pull-ups |
| R5 | 10 kΩ | Keeps the IP2368 awake for I2C |
| R6 / R7 | 100 kΩ / 20 kΩ | 15 V reads as 2.5 V |
| R8, R14, R16, R18–R21 | 1 kΩ | |
| R9–R11, R13, R15, R17 | 100 kΩ | |
| R12 | 22 kΩ | |
| C2, C3 | 100 nF | C3: 25 V or more |

## Notes

### Shunts

INA226 modules are usually sold with a 0.1 Ω shunt. The sensor reads up to about 82 mV, so that shunt only measures up to 0.8 A, and it would waste power. Replace it with 10 mΩ, which measures up to about 8 A.

### Load switch

- With GPIO25 low or floating, Q3 is off and R10/R11 hold Q2 on. Q2 pulls the gate of Q1 low, so the **HC4 is on**.
- With GPIO25 high, Q3 turns Q2 off and R13 turns Q1 off, so the **HC4 is off**.
- R12 and R13 limit the gate of Q1 to about −12 V. C3 slows the turn-on to soften the inrush current.

### What happens if the ESP32 fails

Both NAS units stay powered and the charger stays on. The charger still stops by itself when the pack is full. There is no clean shutdown in this state, so the BMS disconnects the pack when it is empty.

### Serial links

Each NAS has its own USB-serial adapter, powered by that NAS. Only TX, RX and GND go to the ESP32, so no supply is shared and the ESP32's own USB port stays free for programming. Do not connect the adapters' 5 V or 3.3 V pins.

### Keeping the adapter in front

The adapter must sit slightly above the battery supply at `D1`/`D2`. If the battery supply turns out higher, replace D2 with a 5 A Schottky diode, which lowers it by about 0.4 V. Then check that the HC4 still gets at least 14.5 V on battery.

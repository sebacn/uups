# Circuit diagram

> Untested design. Read the [disclaimer](../DISCLAIMER.md) first. Check every connection against the real modules, because pin order and labels vary between sellers.

These sheets are drawn for reading. The KiCad schematic in [`hardware/`](../hardware) is the exact version, and the [board](board.md) is checked against it.

## Sheet 1: power path

![Power path: adapter, charger, battery, TPS55289 converter, 15 V bus and outputs](images/circuit-power.svg)

## Sheet 2: ESP32 and control

![Control: ESP32, I2C buses, mains sense, load switch, charger and HC2 control, serial links](images/circuit-control.svg)

## Sheet 3: TPS55289 converter

![TPS55289 converter with coil, capacitors, current sense and compensation](images/circuit-converter.svg)

## Nets

| Net | Meaning |
|---|---|
| `ADP_15V` | Adapter voltage, before the ideal diode. Present only with mains |
| `BUS_15V` | Combined 15 V rail, from the adapter or the battery |
| `VBAT` | Battery voltage, after the fuse and shunt |
| `TPS_OUT` | Converter output, about 14.8 V, before its ideal diode |
| `TPS_INT` | Converter fault signal. Low means a fault |
| `VINSEN` | Charger enable. Pulled low to stop charging |
| `HC2_EN` | 12 V converter enable. Pulled low to switch the HC2 off |
| `5V_ESP`, `3V3` | ESP32 supply (about 4.7 V after D3), and the board's 3.3 V output |

## Parts

[uups-bom.csv](../hardware/uups-bom.csv) lists every part on the board with its footprint. The main ones:

| Ref | Part | Notes |
|---|---|---|
| J1, J2 | Adapter and battery terminals | |
| J3, J4 | HC4 (15 V) and HC2 (12 V) terminals | Cables with 5.5/2.1 mm plugs, centre positive. **Label the plugs clearly: 15 V must not reach the HC2** |
| J5, J6 | Serial links to the HC4 and HC2 | |
| F1, F2, F4, F5, F6 | 5 A, 2 A, 3 A, 3 A, 2 A | Mini blade fuses |
| U1 | IP2365 charger module | [Modified](charger-modification.md) |
| U2 | TPS55289RYQR | Battery to about 14.8 V |
| L1 | 6.8 µH, Coilcraft XAL1010-682 | Any replacement needs at least 14 A saturation current and the same pads |
| U4 | Mini560 PRO, 12 V version | 14–32 V input, 3 A, on unless EN is pulled low. These are seller figures: confirm them on the real module |
| U5 | Mini560 PRO, 5 V version | Powers U9. EN stays unconnected, so it is always on. **Looks like U4: label both, and measure the output before fitting U9** |
| U6, U7, U8 | INA226 chips | Addresses 0x40, 0x41, 0x44 |
| U9 | LOLIN S3 Mini (ESP32-S3FH4R2) | The "S3 Super Mini" is a different board with a different pinout |
| Q6 + U12, Q7 + U13 | IRF7842 + LM74700 | Ideal diodes for the adapter and the battery supply |
| Q1 | AO4407A | HC4 load switch |
| D5 | SMBJ18A | Absorbs short voltage spikes on the 15 V rail |

Not on the board:

| Ref | Part | Notes |
|---|---|---|
| – | 15 V / 4 A adapter | |
| BT1 | 4S LiFePO4 pack with balancing BMS | |
| F3 | 7.5 A fuse | Mount it at the pack |
| U10, U11 | USB-serial adapters with 3.3 V logic | One in each NAS |

## Notes

### Converter

- **The output is off at power-up.** The ESP32 must set the voltage, read it back, and only then enable the output. Until that happens there is no battery backup.
- The settings survive an ESP32 restart, because the chip keeps them for as long as it has battery power.
- For 14.8 V: set the feedback ratio to `10` (register 04h) and the reference to `0x765` (registers 00h and 01h). This ratio cannot produce more than about 16 V, so a software mistake cannot put 20 V on the HC4. The power-up ratio can, so change the ratio first.
- RS4 limits the output current. The power-up limit is 5 A. Set it to 3.5 A.
- R22 and R23 switch the converter off below about 9.9 V. This protects the pack if the ESP32 has failed.

| Calculated for 14.8 V, 3 A, 10.5 V battery | Value |
|---|---|
| Average coil current | 4.5 A (the chip limits at about 8 A) |
| Peak coil current | 5.1 A |
| Control loop crossover | about 3 kHz (limit for stability: about 12 kHz) |

### Where the values come from

The chip's circuit, layout and footprint follow TI's TPS55289 datasheet. The 150 µF, 220 µF and 100 nF capacitors use the part numbers from the parts list of the [BurningElectronics converter V4.0](https://www.pcbway.com/project/shareproject/NEW_I2C_controllable_buck_boost_converter_V4_0_539f0177.html). None of his schematic or board files were used.

Do not copy these parts from his list without changing the design:

| His part | Why not |
|---|---|
| XR1365-6R8M coil | Same 6.8 µH, but it is larger and does not fit the pads for L1 |
| 5 mΩ current resistor | It would double the power-up current limit from 5 A to 10 A |
| Resistors and small capacitors around the chip | Ours are calculated for 14.8 V |

### Current sensing

The INA226 reads up to about 82 mV, so the 10 mΩ shunts measure up to about 8 A. The chips sit directly on the board, because ready-made modules differ in pin order and carry the wrong shunt.

### Load switch

- With GPIO4 low or floating, Q3 is off and R10/R11 hold Q2 on. Q2 pulls the gate of Q1 low, so the **HC4 is on**.
- With GPIO4 high, Q3 turns Q2 off and R13 turns Q1 off, so the **HC4 is off**.
- R12 and R13 limit the gate of Q1 to about −12 V. C28 slows the turn-on to soften the inrush current.

### What happens if the ESP32 fails

Both NAS units stay powered and the charger stays on. The charger still stops by itself when the pack is full, and the converter keeps its last settings. There is no clean shutdown in this state: the converter switches off when the pack is empty.

### LOLIN S3 Mini

Pin labels are printed on the board. `V` is VBUS, `G` is GND and `3V` is the 3.3 V output.

| Outer row, left | Use | Inner row, left | Use |
|---|---|---|---|
| EN | – | 1 | free |
| 2 | Mains sense | 3 | avoid |
| 4 | HC4 off | 5 | Converter fault |
| 12 | Bus 2 SCL | 6 | free |
| 13 | HC2 off | 7 | free |
| 11 | Bus 2 SDA | 8 | free |
| 10 | Charger off | 9 | free |
| 3V | 3V3 | 14 | free |

| Inner row, right | Use | Outer row, right | Use |
|---|---|---|---|
| 33 | free | 43 | avoid |
| 37 | free | 44 | free |
| 38 | free | 36 | Bus 1 SCL |
| 34 | free | 35 | Bus 1 SDA |
| 21 | HC2 serial RX | 18 | HC4 serial RX |
| 17 | HC2 serial TX | 16 | HC4 serial TX |
| G | GND | G | GND |
| 15 | free | V | 5V_ESP |

**USB and the UPS supply.** On this board the `V` pin connects directly to the USB socket, with no diode. D3 stops the computer from feeding the 5 V converter. It does not stop the UPS from feeding a computer that is switched off, so:

- Flash the board over USB **before** fitting it, then update over Wi-Fi.
- To use USB while the UPS is running, use a data cable with its 5 V wire cut, or a USB isolator.

### Serial links

Each NAS has its own USB-serial adapter, powered by that NAS. Only TX, RX and GND go to the ESP32, so no supply is shared and the ESP32's own USB port stays free for programming. Do not connect the adapters' 5 V or 3.3 V pins.

The ESP32 can send a stray character at power-up. The NAS must only act on a complete, exact shutdown message.

### Keeping the adapter in front

The adapter must stay slightly above the battery supply, or the battery powers the NAS on mains. The ESP32 can adjust this: if the battery current rises while mains is present, it lowers the converter voltage slightly. The HC4 needs at least 14.5 V, so do not go below about 14.7 V at the converter.

# Design

The full schematic is in [circuit.md](circuit.md), and the circuit board in [board.md](board.md).

> Design only: not yet built or tested. Read the [disclaimer](../DISCLAIMER.md) first.

## Goals

- Keep an Odroid HC4 (15 V) and an Odroid HC2 (12 V) running through short outages, and shut them down cleanly in long ones.
- Waste as little power as possible on mains, because that is where the UPS spends nearly all its time.
- Monitor and control it from Home Assistant.
- Keep everything on one board, with cheap modules where they fit.

## Power path

The HC4 runs directly from the adapter. The HC2 runs from the same 15 V rail through a 12 V step-down converter. The battery supply is always on but idle, because it is set slightly lower than the adapter and its diode only conducts when the adapter voltage falls below it.

| Block | Purpose |
|---|---|
| 15 V / 4 A adapter | Powers the NAS and the charger |
| IP2365 charger module | Charges the pack from 15 V. Needs [modification](charger-modification.md) |
| 4S LiFePO4 pack | Energy storage, with a balancing BMS and a fuse |
| TPS55289 converter | Turns 10–14.6 V from the battery into about 14.8 V. Voltage and current limit are set over I2C |
| Two ideal diodes | Select the higher of the two 15 V supplies |
| Load switch | Lets the ESP32 disconnect and restart the HC4 |
| 12 V converter | Mini560 PRO. Powers the HC2, and its EN pin switches the HC2 off |
| 5 V converter | Mini560 PRO, 5 V version. Powers the ESP32 from the combined 15 V rail |

**Diode order matters.** Under load, the adapter must stay slightly above the battery supply. If it does not, the battery powers the NAS even on mains. The ESP32 can lower the converter voltage slightly to correct this.

## Signal wiring

Pins are for a **LOLIN S3 Mini** (ESP32-S3). See [circuit.md](circuit.md) for the circuits around them.

| Signal | Pin | Notes |
|---|---|---|
| I2C bus 1 SDA / SCL | GPIO35 / GPIO36 | INA226 sensors: HC4 0x40, battery 0x41, HC2 0x44 |
| I2C bus 2 SDA / SCL | GPIO11 / GPIO12 | TPS55289 converter, 0x75 |
| Converter fault | GPIO5 | Low = fault |
| HC4 off | GPIO4 | High = off. On by default |
| Charger off | GPIO10 | High = off. On by default |
| HC2 off | GPIO13 | High = off. On by default |
| Mains sense | GPIO2 | 15 V reads as 2.5 V. On ADC1 |
| HC4 serial TX / RX | GPIO16 / GPIO18 | USB-serial adapter in an HC4 USB port |
| HC2 serial TX / RX | GPIO17 / GPIO21 | USB-serial adapter in the HC2 USB port |

- Mains sense connects **before** the ideal diode. After it, the ESP32 would also see the battery supply.
- The three "off" signals use pins that only glitch **low** at power-up, and low means on. A restart therefore cannot briefly cut power to a running NAS.
- Left free on purpose: GPIO43 (prints boot messages), GPIO3 (selects a boot option) and GPIO47 (on-board RGB LED).
- Each NAS has its own serial link, so a shutdown does not depend on the network or on the other NAS.

### Converter output power

TI rates the chip at 60 W from a 12 V input and 45 W from 9 V. From an almost empty 10 V pack, about 50 W is a fair estimate. The cooling of this board is not yet tested, so 45 W is the design limit.

## Power budget

Each NAS is assumed to have **one 3.5" drive**. Values are estimates at the 15 V rail. The HC2 column includes converter loss.

| State, on battery | HC4 | HC2 | Total | Within 45 W |
|---|---|---|---|---|
| Idle, disks asleep | 5 W | 6 W | 11 W | Yes |
| Both active | 11 W | 13 W | 24 W | Yes |
| HC2 disk spinning up | 11 W | 25 W | 36 W | Yes |
| HC4 disk spinning up | 27 W | 13 W | 40 W | Yes, little margin |
| Both disks spinning up together | 27 W | 25 W | 52 W | **No** |

The chip could supply 52 W from a well-charged pack, but not from an empty one.

- Disks must not spin up together. The ESP32 staggers the start, and the disks should not go to sleep during an outage.
- On mains, charging adds about 15 W. It waits until both disks are running, which keeps the total within the 60 W adapter.

## Parts

The parts list is in [circuit.md](circuit.md#parts) and [uups-bom.csv](../hardware/uups-bom.csv).

- Cells: 4 × LiFePO4, 2 Ah or more for 1 A charging.
- BMS: 4S **LiFePO4** type with balancing, 10 A.

## Start sequence

1. The adapter powers the bus. Both outputs are on by default.
2. If this was a power-on, and not just a restart of the ESP32, it immediately switches the HC2 and the charger off.
3. It sets up the converter and enables its output. Battery backup is ready from here on.
4. The HC4 starts.
5. About 30 seconds later, the ESP32 switches the HC2 on.
6. Once both are running, charging is allowed.

After an ESP32 restart or firmware update, the outputs and the converter must be left as they are. Otherwise the update would cut power to a running NAS.

## Outage sequence

Thresholds are starting points, to be tuned for the actual cells.

1. The adapter voltage drops and the battery supply takes over.
2. The ESP32 reports "on battery" to Home Assistant.
3. Optionally, it shuts down the HC2 early, for example at 50 % charge, so that the HC4 runs longer.
4. At about **12.6 V** pack voltage, it sends a shutdown request to each NAS that is still running. This does not depend on Wi-Fi or Home Assistant.
5. Once a NAS draws almost no power, or after a timeout, the ESP32 switches it off.
6. When mains has been stable for a while, the start sequence runs again and both boot.

If mains returns during a shutdown, the ESP32 still finishes the cycle and power-cycles the NAS. Otherwise it would stay off.

- A NAS with an encrypted root waits for its unlock after it boots.
- Users report that the HC2 does not park the disk heads before power-off. Its shutdown script should put the disk in standby before the power is cut.

## Charging control

- Enable the charger when the pack falls to about **13.2 V**.
- Disable it when charging finishes.
- Without this control, the charger restarts whenever a resting full pack settles below about 13.4 V, and keeps topping it up.
- Keep it off until both NAS units have started.
- Do not charge below 0 °C.

## Estimated losses

Calculated, not measured. Allow about ±40 %.

| On mains, battery full | Loss |
|---|---|
| ESP32 and sensors | 0.25 W |
| TPS55289 converter, idle | 0.02 W |
| Ideal diodes, switch, shunts, charger standby | 0.05 W |
| 12 V converter with the HC2 idle | 0.4 W |
| **Total** | **about 0.7 W** |

On battery, the converter adds about 0.6 W at idle and 1.3 W with both active, if it is about 95 % efficient.

Runtime ≈ pack energy in Wh × 0.9 ÷ (power at the 15 V rail + losses on battery). For a 6 Ah pack with both NAS units, that is about 6 hours idle or just under 3 hours active.

## Known limits

- **Disk spin-up on battery.** Both disks spinning up together exceed 45 W. A second 3.5" drive in the HC4 would exceed it on its own.
- **Short HC2 pulse at start.** The HC2 is on until the ESP32 has booted, usually under a second.
- **5 V converter idle loss.** No measured figure was found for the Mini560 PRO with almost no load. It runs all the time, so it is measured in the [test plan](test-plan.md).
- **No backup until the ESP32 has started.** The converter's output is off after power-up. If the pack was empty or disconnected, the system starts again only when mains returns.
- **Converter layout.** It follows TI's example, but efficiency, ripple and temperature are not yet measured.

## Alternatives considered

| Option | Why it was not chosen |
|---|---|
| Two converters always in line | About 1.6 W lost at idle with the HC4 alone, against 0.45 W |
| BQ25798 with its backup mode | Another project found switching back to mains fragile |
| BQ25798 system output plus a converter | Reliable, but about 1.4 W lost at idle and needs a custom PCB too |
| IP2368 module with a USB-C PD trigger | Ready-made, but it may switch off at light load, and its output is limited to fixed steps and 45 W |
| XY-SK60 as the charger | Works without modification, but costs more and needs charging logic on the ESP32. It remains the fallback |

## References

- [Odroid HC4 specifications](https://www.hardkernel.com/shop/odroid-hc4)
- [Odroid HC2 power measurements](https://forum.armbian.com/topic/4983-odroid-hc1-hc2/page/2/)
- [HC2 disk parking report](https://forum.armbian.com/topic/55809-request-to-update-distro-park-heads-of-hard-disks-before-shutdown/)
- [TPS55289 datasheet](https://www.ti.com/lit/ds/symlink/tps55289.pdf)
- [LM74700-Q1 datasheet](https://www.ti.com/lit/ds/symlink/lm74700-q1.pdf)
- [INA226 datasheet](https://www.ti.com/lit/ds/symlink/ina226.pdf)
- [LOLIN S3 Mini pinout and schematic](https://www.wemos.cc/en/latest/s3/s3_mini.html)
- [ESP32-S3 power-up glitches and boot pins](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/schematic-checklist.html)
- [misch2/ups12v](https://github.com/misch2/ups12v), a BQ25798/BQ25792 UPS with an ESP32

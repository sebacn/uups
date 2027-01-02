# Design

> Design only: not yet built or tested. Read the [disclaimer](../DISCLAIMER.md) first.

## Goals

- Keep an Odroid HC4 running through short outages and shut it down cleanly in long ones.
- Waste as little power as possible on mains, because that is where the UPS spends nearly all its time.
- Monitor and control it from Home Assistant.
- Use modules that are cheap and easy to replace.

## Power path

The NAS runs directly from the adapter. The battery supply is always on but idle, because its diode only conducts when the adapter voltage falls below it.

| Block | Purpose |
|---|---|
| 15 V / 4 A adapter | Powers the NAS and the charger |
| IP2365 charger module | Charges the pack from 15 V. Needs [modification](charger-modification.md) |
| 4S LiFePO4 pack | Energy storage, with a balancing BMS and a fuse |
| IP2368 module | Converts battery power to USB-C Power Delivery |
| IP2721 PD trigger | Requests 15 V from the IP2368 module |
| Two ideal diodes | Select the higher of the two 15 V supplies |
| Load switch | Lets the ESP32 disconnect and restart the NAS |
| 5 V buck | Powers the ESP32 from the combined 15 V rail |

**Diode order matters.** Under load, the adapter must stay slightly above the battery supply. If it does not, the battery powers the NAS even on mains. Measure both. If the order is wrong, the battery path needs its own switch that stays off while mains is present.

## Signal wiring

```mermaid
flowchart LR
    ESP["ESP32"]
    ESP <-->|"I2C bus 1: GPIO21, GPIO22"| INA1["INA226, NAS output<br/>0x40"]
    ESP <-->|"I2C bus 1"| INA2["INA226, battery<br/>0x41"]
    ESP <-->|"I2C bus 2: GPIO18, GPIO19"| MODB["IP2368 module<br/>0x75, optional"]
    ESP -->|GPIO25| SW["Load switch"]
    ESP -->|GPIO26| CHG["Charger disable<br/>(VINSEN)"]
    ADP["Adapter voltage"] -->|GPIO34| ESP
    ESP <-->|USB serial| NAS["Odroid HC4"]
```

Pins are for a classic ESP32.

| Signal | Pin | Notes |
|---|---|---|
| I2C bus 1 SDA / SCL | GPIO21 / GPIO22 | Both INA226 sensors. 4.7 kΩ pull-ups to 3.3 V |
| I2C bus 2 SDA / SCL | GPIO18 / GPIO19 | IP2368 module, if its chip supports I2C. 4.7 kΩ pull-ups to 3.3 V |
| Load switch | GPIO25 | High = NAS off. Pull-down, so that the NAS stays on if the ESP32 fails |
| Charger disable | GPIO26 | High = charger off, through a small N-MOSFET that pulls VINSEN to GND. Pull-down on the gate |
| Mains sense | GPIO34 | 100 kΩ / 20 kΩ divider, 100 nF to GND. 15 V reads as 2.5 V |
| NAS link | USB | Cut the 5 V wire, so that the two sides cannot power each other |

- All grounds are connected together.
- Connect mains sense **before** the ideal diode. After it, the ESP32 would also see the battery supply.
- Place the battery INA226 so that it measures both charging and discharging current.

### IP2368 I2C support

Only the `IP2368_I2C_COUT` and `IP2368_I2C_NACT` versions support I2C, and the chip marking does not show which version is fitted. Scan for address `0x75` to find out. I2C is optional here, because the INA226 sensors already provide the measurements the UPS needs.

Some versions can only charge, or must be charged once before they supply power. See the [test plan](test-plan.md).

## Parts

| Part | Requirement |
|---|---|
| Adapter | 15 V / 4 A, regulated |
| Cells | 4 × LiFePO4, 2 Ah or more for 1 A charging |
| BMS | 4S **LiFePO4** type with balancing, 10 A |
| Fuse | 7.5 A, at the pack positive terminal |
| Charger | IP2365 module, "1S–4S 3 A 40 W", 5–26 V input |
| Backup converter | IP2368 module set to 4S LiFePO4, with USB-C output |
| PD trigger | IP2721 board, set to 15 V |
| Ideal diodes | 2 ×, 30 V or more, 5 A or more |
| Load switch | High-side, 30 V or more, 5 A or more, with soft start |
| Current sensors | 2 × INA226 with shunts rated for 5 A or more |
| ESP32 | Classic ESP32 or ESP32-S3. The C3 has only one I2C controller |
| 5 V buck | 15 V input, 0.5 A or more, low idle current |

## Outage sequence

Thresholds are starting points, to be tuned for the actual cells.

1. The adapter voltage drops and the battery supply takes over.
2. The ESP32 reports "on battery" to Home Assistant.
3. At about **12.6 V** pack voltage, it sends a shutdown request to the NAS over USB. This does not depend on Wi-Fi or Home Assistant.
4. Once the NAS draws almost no power, or after a timeout, the ESP32 opens the load switch.
5. When mains has been stable for a while, it closes the load switch. The NAS boots when it gets power.
6. Charging restarts.

If mains returns during a shutdown, the ESP32 still finishes the cycle and power-cycles the NAS. Otherwise the NAS would stay off.

A NAS with an encrypted root waits for its unlock after step 5.

## Charging control

- Enable the charger when the pack falls to about **13.2 V**.
- Disable it when charging finishes.
- Without this control, the charger restarts whenever a resting full pack settles below about 13.4 V, and keeps topping it up.
- Pause charging during disk spin-up if the adapter is overloaded. Charging takes about 15 W of the adapter's 60 W.
- Do not charge below 0 °C.

## Estimated losses

Calculated, not measured. Allow about ±40 %.

| On mains, battery full | Loss |
|---|---|
| ESP32 and sensors | 0.25 W |
| IP2368 module idling at 15 V | 0.15 W |
| Ideal diodes, switch, charger standby | 0.05 W |
| **Total** | **about 0.45 W** |

On battery, conversion adds about 0.65 W with the NAS idle (5.9 W) and 0.9 W with it active (15.6 W).

Runtime ≈ pack energy in Wh × 0.9 ÷ (NAS power + losses on battery).

## Known limits

- **Disk spin-up on battery.** Two 3.5" disks can briefly need around 50 W. The IP2368 module supplies at most 20 W or 45 W here, depending on its power resistor.
- **Light-load behaviour.** The whole design depends on the IP2368 module holding 15 V with almost no load. This must be tested first.
- **12 V output.** A standard IP2721 offers 5, 15 or 20 V. 12 V needs the IP2721_MAX12 version.

## Alternatives considered

| Option | Why it was not chosen |
|---|---|
| Two converters always in line | About 1.6 W lost at idle, against 0.45 W |
| BQ25798 with its backup mode | Another project found switching back to mains fragile |
| BQ25798 system output plus a converter | Reliable, but about 1.4 W lost at idle and needs a custom PCB |
| XY-SK60 as the charger | Works without modification, but costs more and needs charging logic on the ESP32. It remains the fallback |

## References

- [Odroid HC4 specifications](https://www.hardkernel.com/shop/odroid-hc4)
- [IP2368 library, datasheets and register documents](https://github.com/D-314/IP2368-Arduino-Library)
- [IP2721 datasheet](https://atta.szlcsc.com/upload/public/pdf/source/20200610/C603176_729C2C55A9E6451BDA9FCB913350E23E.pdf)
- [misch2/ups12v](https://github.com/misch2/ups12v), a BQ25798/BQ25792 UPS with an ESP32

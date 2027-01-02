# uups

A small DC UPS that keeps two NAS units running during a mains outage: an Odroid HC4 at 15 V and an Odroid HC2 at 12 V. It uses a 4S LiFePO4 battery and one circuit board that carries a battery converter and a few inexpensive modules, and is monitored and controlled by an ESP32-S3 (LOLIN S3 Mini) from Home Assistant.

> [!WARNING]
> **Status: design only. This has not been built or tested yet.**
> It involves lithium batteries and modified chargers. Read the [disclaimer](DISCLAIMER.md) before using anything here.

## How it works

- **On mains**, the 15 V adapter powers the HC4 directly through an ideal diode, and the HC2 through an efficient 12 V step-down converter. Losses stay low.
- **In an outage**, a TPS55289 converter turns battery power into about 14.8 V. It is already running, so it takes over through a second ideal diode.
- **When the battery gets low**, the ESP32 asks each NAS to shut down, then disconnects it.
- **When mains returns**, the ESP32 starts the HC4, then the HC2, and then recharges the battery.

```mermaid
flowchart TD
    ADP["15 V / 4 A adapter"] --> OR["Two ideal diodes"]
    ADP --> CHG["IP2365 charger<br/>13.75 V, 1 A"]
    CHG --> BAT["4S LiFePO4<br/>BMS and fuse"]
    BAT --> TPS["TPS55289 converter<br/>14.8 V, set over I2C"]
    TPS --> OR
    OR --> SW["Load switch<br/>and INA226"]
    OR --> BUCK["5 V converter"]
    SW --> NAS["Odroid HC4<br/>15 V"]
    OR --> B12["12 V converter<br/>and INA226"]
    B12 --> HC2["Odroid HC2<br/>12 V"]
    BUCK --> ESP["LOLIN S3 Mini<br/>ESPHome"]
```

## Target specifications

These are design targets and estimates, not measurements.

| Item | Target |
|---|---|
| Input | 15 V / 4 A adapter |
| Output 1 | 15 V for the HC4, which accepts 14.5–15.5 V |
| Output 2 | 12 V, up to 2 A, for the HC2 |
| Total output power on battery | 45 W |
| Battery | 4S LiFePO4 (12.8 V nominal) |
| Charging | 13.75 V, 1 A |
| Loss on mains, battery full | about 0.7 W with both NAS units idle |
| Runtime with a 6 Ah pack | about 6 h idle or just under 3 h active, with both NAS units |

## Documentation

| File | Contents |
|---|---|
| [docs/circuit.md](docs/circuit.md) | Circuit diagrams and main parts |
| [docs/board.md](docs/board.md) | Circuit board: layers, modules, soldering and checks before ordering |
| [hardware/](hardware) | KiCad project, schematic PDF and full parts list |
| [docs/design.md](docs/design.md) | Design, pins, power budget, sequences and losses |
| [docs/charger-modification.md](docs/charger-modification.md) | Changing the IP2365 charger from Li-ion to 4S LiFePO4 |
| [docs/test-plan.md](docs/test-plan.md) | Checks to pass before connecting a NAS |
| [DISCLAIMER.md](DISCLAIMER.md) | Safety warnings and limits of liability |

## Progress

- [x] Design and parts selection
- [x] Circuit diagram
- [x] Circuit board layout (revision A)
- [ ] Board layout reviewed by someone else
- [ ] Converter tested alone
- [ ] Charger modified and verified
- [ ] ESPHome configuration
- [ ] NAS shutdown service
- [ ] Full outage test with a dummy load
- [ ] Full outage test with both NAS units

## License

[MIT](LICENSE). See also the [disclaimer](DISCLAIMER.md).

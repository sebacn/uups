# uups

A small DC UPS that keeps a 15 V NAS (Odroid HC4) running during a mains outage. It uses a 4S LiFePO4 battery and inexpensive ready-made modules, and is monitored and controlled by an ESP32 from Home Assistant.

> [!WARNING]
> **Status: design only. This has not been built or tested yet.**
> It involves lithium batteries and modified chargers. Read the [disclaimer](DISCLAIMER.md) before using anything here.

## How it works

- **On mains**, the 15 V adapter powers the NAS directly through an ideal diode. Only the battery is charged through a converter, so losses stay low.
- **In an outage**, an IP2368 module turns battery power into 15 V over USB-C. That supply is already running, so it takes over through a second ideal diode.
- **When the battery gets low**, the ESP32 asks the NAS to shut down, then disconnects it.
- **When mains returns**, the ESP32 reconnects the NAS so that it boots, and recharges the battery.

```mermaid
flowchart TD
    ADP["15 V / 4 A adapter"] --> OR["Two ideal diodes"]
    ADP --> CHG["IP2365 charger<br/>13.75 V, 1 A"]
    CHG --> BAT["4S LiFePO4<br/>BMS and fuse"]
    BAT --> MODB["IP2368 module<br/>USB-C PD output"]
    MODB --> TRG["IP2721 PD trigger<br/>set to 15 V"]
    TRG --> OR
    OR --> SW["Load switch<br/>and INA226"]
    OR --> BUCK["5 V buck"]
    SW --> NAS["Odroid HC4"]
    BUCK --> ESP["ESP32<br/>ESPHome"]
```

## Target specifications

These are design targets and estimates, not measurements.

| Item | Target |
|---|---|
| Input | 15 V / 4 A adapter |
| Output | 15 V nominal; the HC4 accepts 14.5–15.5 V |
| Output power on battery | 20 W or 45 W, depending on how the IP2368 module is configured |
| Battery | 4S LiFePO4 (12.8 V nominal) |
| Charging | 13.75 V, 1 A |
| Loss on mains, battery full | about 0.45 W |
| Loss on battery | about 0.9 W (NAS idle) to 1.2 W (NAS active) |
| Runtime with a 6 Ah pack | roughly 10 h idle (5.9 W) or 4 h active (15.6 W) |

## Documentation

| File | Contents |
|---|---|
| [docs/design.md](docs/design.md) | Design, wiring, parts, outage sequence and losses |
| [docs/charger-modification.md](docs/charger-modification.md) | Changing the IP2365 charger from Li-ion to 4S LiFePO4 |
| [docs/test-plan.md](docs/test-plan.md) | Checks to pass before connecting a NAS |
| [DISCLAIMER.md](DISCLAIMER.md) | Safety warnings and limits of liability |

## Progress

- [x] Design and parts selection
- [ ] IP2368 module holds 15 V with no load and with a light load
- [ ] Charger modified and verified
- [ ] ESPHome configuration
- [ ] NAS shutdown service
- [ ] Full outage test with a dummy load
- [ ] Full outage test with the NAS

## License

[MIT](LICENSE). See also the [disclaimer](DISCLAIMER.md).

# Charger modification: IP2365 for 4S LiFePO4

> Untested. Values come from the IP2365 datasheet (V1.14), not from a working board. Read the [disclaimer](../DISCLAIMER.md) first.

The "1S 2S 3S 4S 3A 40W 5-26V" charger module is sold elsewhere as an IP2365 module. **Check the chip under the heatsink before changing anything.** If it is a different chip, these instructions do not apply.

> [!CAUTION]
> Never use the module's **4S** jumper with a 4S LiFePO4 pack. It selects 16.8 V, for Li-ion.

## Why it needs changing

| | Stock module | Needed |
|---|---|---|
| Full-charge voltage | 12.6 V (3S) or 16.8 V (4S) | about 13.75 V |
| Charging current | 3 A | 1 A, because the NAS shares the adapter |

The IP2365 only steps voltage down. Its input must be at least 0.8 V above the full-charge voltage, so a 15 V adapter allows 14.2 V at most. 13.75 V is 3.44 V per cell, which nearly fills LiFePO4 cells and leaves 1.25 V of headroom.

## 1. Charging voltage

The chip compares a divided battery voltage with 2.1 V:

```
V_full = 2.1 V × (1 + R_upper / R_lower)
```

The datasheet's 3S values are R_upper = 500 kΩ and R_lower = 100 kΩ, which gives 12.6 V.

**Select the 3S jumper, then solder 910 kΩ in parallel with R_lower** (the resistor from the FB pin to GND).

| Added resistor | R_lower becomes | Full-charge voltage |
|---|---|---|
| none | 100 kΩ | 12.60 V |
| 1 MΩ | 90.9 kΩ | 13.65 V |
| **910 kΩ** | **90.1 kΩ** | **13.75 V** |
| 820 kΩ | 89.1 kΩ | 13.88 V |

Use a 1 % resistor or better. If the added resistor comes loose, the voltage falls back to 12.6 V, which is safe.

With 910 kΩ, the other thresholds become approximately:

| Event | FB voltage | Pack voltage |
|---|---|---|
| Trickle charging ends | 1.5 V | 9.8 V |
| Recharging starts | 2.05 V | 13.4 V |

**The module may use different resistor values.** Measure R_upper and R_lower with the power off. If they differ, calculate the added resistor from the formula.

## 2. Charging current

```
I_charge = 75 000 / R_ICHG     (amps, with R_ICHG in ohms)
```

Replace the resistor on the ICHG pin with **75 kΩ** for 1 A.

| R_ICHG | Current |
|---|---|
| 25 kΩ | 3 A |
| 50 kΩ | 1.5 A |
| **75 kΩ** | **1 A** |

Keep the current at or below the cell maker's recommended charging current.

## 3. ESP32 on/off control

The VINSEN pin also works as an enable input. Above 1.5 V the charger runs, and below 1.3 V it goes into standby.

These parts (Q4, R14, R15) are already on the board. Only a wire from the VINSEN pin to the board's `VINSEN` hole is needed.

- Connect a small N-MOSFET, such as a 2N7002, from VINSEN (drain) to GND (source).
- Drive the gate from GPIO10 through 1 kΩ, with 100 kΩ from gate to GND.
- GPIO10 high turns the charger off.

If the ESP32 fails, the charger stays on and still stops by itself when the pack is full.

The chip also supports I2C, but with 5 V logic and the same `0x75` address as the converter. It is not used here.

## 4. Checks

1. With the power off, check for shorts between VIN, BAT+ and GND.
2. Measure R_lower in place. It should have dropped by about 10 %.
3. Power the module from a current-limited 15 V supply, **without the battery**, and measure the BAT output. A charger can pulse without a battery, so treat this as a rough check. Stop if it goes above 14.0 V.
4. Connect the pack through its BMS and fuse, and watch the whole first charge with a multimeter. Disconnect at once if the pack goes above 14.0 V or any cell goes above 3.6 V.
5. Check that the current is about 1 A, and that charging stops by itself.
6. Check that GPIO10 turns the charger off and on.

## Reference

- [IP2365 datasheet V1.14](https://cdn.semikey.com/upload/pdfs/dd/5b/dd5ba6a46765465c49e9d6dedb8292e4.pdf) (Chinese)

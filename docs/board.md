# Circuit board

> **Revision A has never been made or tested.** Nobody has reviewed it except the automatic checks below. Have someone experienced in switching converters look at it before ordering.

![Top of the board](images/board-top.png)

| Item | Value |
|---|---|
| Size | 150 × 115 mm |
| Layers | 4, with 35 µm (1 oz) outer copper |
| Smallest track and gap | 0.15 mm |
| Smallest hole | 0.2 mm |
| Files | [`hardware/`](../hardware), for KiCad 7 or later |

Manufacturing files are left out on purpose. Export them from KiCad after the checks below.

## Layers

| Layer | Use |
|---|---|
| Top | Parts, power areas, short signals |
| Inner 1 | Unbroken ground |
| Inner 2 | 15 V rail, battery and converter output |
| Bottom | Ground and signals |

- The converter follows the layout example in TI's datasheet: small switching loops, capacitors next to the pins, and a separate quiet ground joined at one point.
- Signals are kept away from the coil, and there is no copper under the ESP32 antenna.
- The current sensors connect directly to the inner edges of their shunts.

## Modules

| Module | How it is fitted |
|---|---|
| LOLIN S3 Mini | Soldered, or plugged into 2.54 mm sockets. Only the connected pins need soldering |
| Mini560 PRO (two) | Taped onto the 33 × 18 mm outline, joined by short wires to the five holes |
| IP2365 charger | Taped onto the 42 × 24 mm outline, joined by short wires to the five holes |

Wires are used because module sizes and pad positions differ between sellers. Use at least 0.75 mm² for power, and keep the charger's heatsink clear of other parts.

## Before ordering

- [ ] The modules have arrived, and they fit their outlines.
- [ ] Print the board at 100 % on paper and place the real parts on it, especially the S3 Mini, fuse holders, terminals, L1 and the large capacitors.
- [ ] Every part in [uups-bom.csv](../hardware/uups-bom.csv) is in stock, and its pin order matches the datasheet.
- [ ] In KiCad, run the schematic (ERC) and board (DRC) checks again with your manufacturer's rules.
- [ ] Someone else has reviewed the schematic and the converter layout.

## Soldering

- **U2 (TPS55289) cannot be soldered with an iron alone.** Its power pads are under the chip. Use solder paste, a stencil and hot air or a hot plate, or have the factory fit the small parts.
- Order a stencil with the board.
- Fit and test in this order, and stop if a step fails:
  1. U2 with its parts, L1 and RS4. Test the converter alone ([test plan](test-plan.md), part 1).
  2. Ideal diodes, fuse holders, load switch and sensors.
  3. The modules. Measure U4 and U5 before joining their outputs.
  4. The S3 Mini, last.

## Checks done

| Check | Result |
|---|---|
| KiCad design rules | No clearance errors and no unconnected pins. The only messages were about footprint libraries missing on the machine that ran it |
| Schematic against board | All 298 connections match |
| Converter values against TI's formulas | See [circuit.md](circuit.md#converter) |
| Manufacturing export | Works |

Not checked: temperature, efficiency, ripple, interference, and stability under real loads.

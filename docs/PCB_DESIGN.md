# LumiMate V2 — PCB Design Requirements

## Mechanical target

| Item | Current target |
|---|---|
| Board grid | 8 × 8 |
| Square pitch | 36 mm × 36 mm |
| Playing-area target | 288 mm × 288 mm |
| Main electronics | One custom PCB |
| Programming connector | USB-C |
| Piece tag | NFC tag under each piece |

These values are design targets and must be checked against the chosen enclosure, piece bases, antenna geometry, connectors, and manufacturing limits.

## Main PCB blocks

Plan the schematic and placement around these functional blocks:

1. ESP32-S3 module and its required support circuitry.
2. USB-C programming and power input.
3. Regulated power rails for logic, NFC readers, storage, and LEDs.
4. NFC reader interfaces and antenna-selection circuitry.
5. PCB antenna loops under the 64 board squares.
6. RGB LED outputs and power distribution.
7. MicroSD interface.
8. Side expansion connectors.
9. Reset, boot, and diagnostic access.

## NFC and antenna layout

- Keep antenna geometry consistent square to square.
- Make the antenna-to-tag distance as small and consistent as the mechanical design allows.
- Evaluate neighboring antenna coupling and unintended tag reads.
- Treat the two-reader scan pattern as a design experiment until measured on a physical prototype.
- Include accessible test points or a test strategy for reader communication and antenna selection.
- Validate the final assembled board, including enclosure, playing surface, tags, and pieces.

## Piece materials

NFC performance can change with nearby conductive materials. Before choosing a metal retention insert, compare read performance with the tag alone and with the final piece construction. Do not assume a metal disc is harmless or that a particular spacing is sufficient without measurements.

## Power and signal integrity

- Calculate the maximum LED current for the selected LED type and brightness.
- Size copper width, connectors, protection, and regulators for the real load.
- Keep logic rails stable during LED brightness changes and NFC scans.
- Plan a common ground and sensible return paths.
- Add decoupling close to each IC and reader power pin.
- Check USB-C power negotiation and input protection requirements for the intended use.

## Manufacturing readiness

Before ordering:
- run ERC and DRC;
- review all footprints and pin numbers against manufacturer datasheets;
- complete a single-prototype design audit covering antenna calculations, all 64 switch branches, RF parasitics, decoder/driver loading, worst-case current, thermal limits, and accessible debug points;
- verify connector orientation and mechanical clearances;
- check antenna geometry and copper keepouts;
- inspect copper zones and current paths;
- generate Gerbers, drill files, BOM, and pick-and-place outputs;
- perform a final 3D board/enclosure fit check.

## Revision discipline

Keep schematic, PCB, BOM, firmware pin map, and mechanical files tied to the same revision. Do not silently change a pin assignment or component footprint after firmware has been tested.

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
4. One NFC reader front-end and antenna-selection circuitry.
5. PCB antenna loops under the 64 board squares.
6. RGB LED outputs and power distribution.
7. MicroSD interface.
8. Side expansion connectors.
9. Reset, boot, and diagnostic access.

## NFC and antenna layout

- Keep antenna geometry consistent square to square.
- Make the antenna-to-tag distance as small and consistent as the mechanical design allows.
- Evaluate neighboring antenna coupling and unintended tag reads.
- Current design direction: one ST25R3916B-AQET reader, 64 differential coils, and the ST AN6121 Figure 7 differential switch branch, selected through nine SN74AHCT138 decoder candidates. The branch requires five MOSFETs per antenna (four DMN10H700S plus one IRLML2030TRPbF) and its own matching/tuning components. The 64-channel RF network remains a high-risk block until the full schematic, matching, parasitics, mutual coupling, boosted gate supply, and gate-drive margins have been reviewed. See docs/NFC_DESIGN_DECISION.md.
- Follow ST AN5240 for reader/matching layout and AN5276 for antenna design and matching workflow. Preserve the RF return path under the matching network and keep unrelated routing away from the antenna region.
- Include accessible SPI/IRQ test points, decoder address/enable test points, a global antenna-disable provision, and RF measurement pads. Use optional tuning footprints only where they do not create harmful RF stubs or parasitics.
- V2 is the one planned physical prototype. Finish calculations, datasheet checks, and independent schematic review before fabrication; do not depend on a second PCB for tuning.
- Validate the final assembled board, including enclosure, playing surface, tags, and pieces.

## Piece materials

NFC performance can change with nearby conductive materials. Before choosing a metal retention insert, compare read performance with the tag alone and with the final piece construction. Do not assume a metal disc is harmless or that a particular spacing is sufficient without measurements.

## Power and signal integrity

- Calculate the maximum LED current for the selected LED type and brightness.
- Size copper width, connectors, protection, and regulators for the real load.
- Keep logic rails stable during LED brightness changes and NFC scans.
- Plan a common ground and sensible return paths.
- Add decoupling close to each IC and reader power pin.
- USB-C VBUS is fixed at 5 V; do not implement USB-PD voltage negotiation.
- Implement Type-C CC current detection, conservative input-current limits, VBUS protection, and the BQ25792 2S battery power path.
- Validate automatic battery supplement and USB-removal switchover under worst-case load.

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

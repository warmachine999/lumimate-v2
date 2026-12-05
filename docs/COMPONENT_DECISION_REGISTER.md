# LumiMate V2 — Component Decision Register

This file is the source of truth for component-level decisions. It separates confirmed architecture choices from parts that still need engineering validation.

**Rule:** A component is not “selected” until its exact part number, KiCad symbol, footprint, electrical limits, and datasheet have been checked. A planned function is not proof that a specific IC or module has been chosen.

## 1. Confirmed architecture decisions

| Item | Current decision | KiCad status |
|---|---|---|
| Main controller platform | ESP32-S3 | Add an MCU/module placeholder; exact module variant is still open |
| PCB architecture | One main custom PCB | Confirmed |
| Programming connection | USB-C | Add connector placeholder; exact receptacle and USB implementation are open |
| Board | 8 × 8 grid | Confirmed design target |
| Square pitch | 36 mm × 36 mm | Confirmed mechanical target |
| Playing area | 288 mm × 288 mm | Derived from 8 × 36 mm; not the final outer PCB dimension |
| Piece identification | NFC tag under each piece | Concept confirmed; tag model is open |
| Antenna array | 64 PCB loop antennas, one per square | Concept confirmed; geometry and tuning are open |
| Board lighting | RGB lighting under the squares | Function confirmed; LED and driver parts are open |
| Storage | MicroSD | Function confirmed; socket and interface are open |
| Games | Chess, checkers, and future custom games | Software direction confirmed |
| Offline behavior | ESP32 owns board state and game calculations; browser is a display/control surface | Confirmed system requirement |
| Connectivity | Local browser access, with configurable Wi-Fi behavior | Confirmed requirement; exact network mode is open |

## 2. Components and blocks to place in the first KiCad planning pass

These are functional placeholders, not final manufacturer part numbers:

1. ESP32-S3 controller/module.
2. USB-C receptacle and programming interface.
3. NFC reader front-end block — **do not finalize the IC yet**.
4. Antenna-selection/switching block — **do not choose a generic mux yet**.
5. 64 antenna coil locations/coil symbols, one for each square; the physical spiral artwork is a PCB-layout task.
6. External NFC tag specification for the pieces — tags are not mounted on the main PCB.
7. RGB LED/driver block.
8. MicroSD socket/interface block.
9. Power-input, protection, and regulated-rail blocks — exact rails and ratings depend on the selected reader, LEDs, and power source.
10. Reset/boot controls and diagnostic test points.

The next KiCad pass will turn each placeholder into an exact library symbol and footprint only after checking the manufacturer's datasheet and the board's electrical/mechanical needs.

## 3. Not finalized — do not order or lock these yet

- Exact ESP32-S3 module variant and footprint.
- NFC front-end IC and reader count (one reader versus two readers).
- Whether the NFC front end remains PN532 or changes to a reader with a documented multi-antenna design.
- 64-coil antenna switching topology and exact switch/multiplexer parts.
- Matching network for each coil and how it is placed/switched.
- NFC tag family, dimensions, and piece construction.
- Any metal insert or retention material inside the pieces.
- RGB LED model, driver/topology, brightness, and power budget.
- MicroSD socket footprint and SPI versus SDMMC interface.
- USB-C power arrangement, protection, and all rail voltages/current ratings.
- Side expansion connector pinout and electrical standard.

## 4. NFC multiplexer engineering note

The antenna selector is an RF design decision, not just a digital address-decoder choice.

- The NXP PN532 datasheet shows TX1 and TX2 driving a tuned antenna network. Its example application circuit includes matching/filter components between the reader and a single loop antenna. See the [official PN532 datasheet, application information](https://www.nxp.com/docs/en/nxp/data-sheets/PN532_C1.pdf).
- ST's [AN6121, “How to implement an NFC coil multiplexer for multi-antenna switching”](https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf), Rev. 2 (November 2025), is an excellent reference for the problem. It explicitly discusses separate antenna matching, antenna selection, parasitic coupling, and grounding the unused coil.
- **Important limitation:** AN6121 lists ST25R200, ST25R3916, ST25R3918, ST25R3916B, ST25R3917B, and ST25R500. Its circuit must not be copied directly into a PN532 design without re-engineering and validation.
- A generic low-voltage 8:1 analog mux is not approved for the antenna path merely because it has enough channels. The RF path, voltage/current limits, on-resistance, capacitance, off-state coupling, matching, and both antenna terminals must all be reviewed.

**Decision gate:** choose the NFC front end first; then design and test one antenna plus its switch and matching network; measure the assembled coil at 13.56 MHz; only after that works should the circuit be replicated across all 64 squares.

## 5. Antenna design and validation rule

An antenna generator can provide a starting spiral, but it cannot guarantee a working NFC antenna on the finished board. Final performance depends on measured coil inductance, parasitic capacitance, matching components, PCB stack-up, nearby copper, the board surface, the tag, and the piece materials.

For every antenna prototype, record:
- spiral dimensions, trace width, spacing, layer, and via details;
- measured inductance and resistance;
- matching-component values;
- resonance/matching result around 13.56 MHz;
- read range and repeatability with the final tag and board surface;
- cross-reading of adjacent squares and leakage from unselected antennas.

The final design must be tested in the actual mechanical stack. A metal insert must remain an open question until the piece is tested with the tag.

## 6. GitHub/KiCad checkpoint sequence

| Checkpoint | Deliverable | Status |
|---|---|---|
| 00 — Architecture baseline | System architecture and this decision register | In progress |
| 01 — KiCad library pass | Exact symbols, footprints, and datasheets for confirmed parts | Not started |
| 02 — Controller and USB | ESP32-S3 module, USB-C programming, reset/boot, and power plan | Not started |
| 03 — NFC front-end decision | Reader IC, reader count, interface, and RF topology selected | Blocked by design choice |
| 04 — One-coil proof | One antenna, its matching network, and one selector channel tested | Not started |
| 05 — 64-coil system | Validated scan topology expanded to the complete 8 × 8 array | Not started |
| 06 — LED and storage | LED/driver and MicroSD circuitry added and tested | Not started |
| 07 — Complete schematic | All blocks connected; ERC reviewed | Not started |
| 08 — PCB layout | Placement, antenna geometry, routing, power distribution, and DRC | Not started |
| 09 — Manufacturing package | BOM, Gerbers, drill, pick-and-place, and revision-matched documentation | Not started |

Every accepted checkpoint should be committed to GitHub with the KiCad project files, the updated decision register, and a short validation note. Never silently replace a selected part or pin assignment; record the change and its reason.

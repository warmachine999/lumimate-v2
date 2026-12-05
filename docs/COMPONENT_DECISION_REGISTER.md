# LumiMate V2 — Component Decision Register

This file is the source of truth for component-level decisions. It separates confirmed architecture choices from parts that still need engineering validation.

**Rule:** A component is not “selected” until its exact part number, KiCad symbol, footprint, electrical limits, and datasheet have been checked. A planned function is not proof that a specific IC or module has been chosen.

## 1. Confirmed architecture decisions

| Item | Current decision | KiCad status |
|---|---|---|
| Main controller platform | ESP32-S3-WROOM-1-N16R8 | Selected module; pin/keepout/thermal audit still required |
| PCB architecture | One main custom PCB | Confirmed |
| Programming connection | USB-C | Add connector placeholder; exact receptacle and USB implementation are open |
| Board | 8 × 8 grid | Confirmed design target |
| Square pitch | 36 mm × 36 mm | Confirmed mechanical target |
| Playing area | 288 mm × 288 mm | Derived from 8 × 36 mm; not the final outer PCB dimension |
| Piece identification | NXP NTAG213 NFC-A / Type 2 inlay under each piece | Tag family selected; inlay dimensions depend on piece base |
| Antenna array | 64 PCB loop antennas, one per square | Concept confirmed; geometry and tuning are open |
| Board lighting | 64 × WS2812B-MINI-V6 (3535) with SN74AHCT125PWR buffer candidate | Parts selected; 5 V current budget and thermal design remain open |
| Storage | MicroSD | Function confirmed; socket and interface are open |
| Games | Chess, checkers, and future custom games | Software direction confirmed |
| Offline behavior | ESP32 owns board state and game calculations; browser is a display/control surface | Confirmed system requirement |
| Connectivity | Local browser access, with configurable Wi-Fi behavior | Confirmed requirement; exact network mode is open |

## 2. Components and blocks to place in the first KiCad planning pass

These are functional placeholders, not final manufacturer part numbers:

1. ESP32-S3 controller/module.
2. USB-C receptacle and programming interface.
3. NFC reader: **ST25R3916B-AQET** (active UFQFPN32 5×5 mm package) selected.
4. Antenna switching: **ST AN6121 Rev. 2 Figure 7 differential switching module** selected as the reference topology; 64-channel scaling remains a major design-review item.
5. 64 antenna coil locations/coil symbols, one for each square; the physical spiral artwork is a PCB-layout task.
6. NXP NTAG213 inlays for the pieces — tags are not mounted on the main PCB.
7. RGB LED/driver block.
8. MicroSD socket/interface block.
9. Power-input, protection, and regulated-rail blocks — exact rails and ratings depend on the selected reader, LEDs, and power source.
10. Reset/boot controls and diagnostic test points.

The next KiCad pass will turn each placeholder into an exact library symbol and footprint only after checking the manufacturer's datasheet and the board's electrical/mechanical needs.

## 3. Not finalized — do not order or lock these yet

- Final release approval of the ST25R3916B implementation after full datasheet, errata, package, and support-circuit review.

- Final antenna matching values and final validation of the 64-channel switching network.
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


## 4.1 Selected 64-square control architecture — hierarchical 8 × 8 decoder

**Architecture decision: one NFC reader, 64 individually tuned coils, hierarchical one-of-64 control.** Do not use 64 NFC reader ICs. The controller sends a six-bit square address: three bits select one of eight banks, and three bits select one coil inside that bank.

### Digital selection tree

Use nine TI SN74HC138 3-to-8 decoders as the initial control-logic candidate:

- U-DEC0 is the first-level bank decoder. Its eight active-low outputs enable one of eight second-level decoders.
- U-DEC1 through U-DEC8 are the eight second-level decoders. They share the three local-address bits and each produce eight one-of-eight outputs.
- Total: 9 decoder ICs, 6 address GPIO signals from the ESP32-S3, and 64 one-hot antenna-enable outputs.
- The SN74HC138 has three address inputs, three enable inputs, and eight active-low outputs. TI documents cascading through its enable inputs. The decoder outputs are logic controls only; they do not connect directly to the NFC RF path or directly drive the antenna switching MOSFET gates.
- Add a hardware global-disable signal so the firmware can turn every antenna off during reset, address changes, and fault handling.

This is a control tree, not a cascade of nine RF multiplexers. It avoids putting several generic analog muxes in series with the 13.56 MHz antenna signal.

### Antenna branch

Each of the 64 coils gets its own matching network and a dedicated RF isolation/unused-coil suppression branch. The selected decoder output operates that branch through a suitable logic/gate-driver stage. Firmware must use break-before-make: disable all coils, allow the switch network to settle, enable exactly one coil, then perform the NFC scan.

ST AN6121 Rev. 2 (November 2025) directly applies to ST25R3916B and shows why this is necessary:
- Each antenna must be individually matched.
- The unused antenna must be isolated and its residual coupling suppressed.
- Its differential switch module in Figure 7 contains two RFO series MOSFETs, two grounding MOSFETs, and a control MOSFET. The earlier simplified description of “two switches per coil” is not a complete description of this differential implementation.
- ST uses an external boosted control supply for the RFO MOSFET gates when scaling beyond four antennas; the note also warns that the cascade supply loads the reader RFO ports and causes losses.
- ST's published prototype is a six-antenna implementation, not proof that a 64-coil array will work without further RF engineering.

**Important:** Do not interpret the 9-decoder tree as a validated 64-coil RF design. It solves the address/control-count problem only. The antenna switch branch, boosted gate supply, RF loading, matching, and cross-coupling remain engineering risks that must be resolved on paper before the single V2 PCB is released. V2 is the one planned physical prototype; the design must not depend on printing separate one-coil or eight-coil boards.

### Parts reviewed for this decision

| Part | Role | Decision |
|---|---|---|
| ST25R3916B | Preferred NFC front-end candidate | **Yellow — selected for prototype evaluation**, not yet electrically validated in this board |
| TI SN74HC138 | 3-to-8 decoder; nine-chip hierarchical control tree | **Yellow — control-logic candidate**; verify exact package/footprint and output-driver interface |
| TI TMUX1208 | General-purpose 8:1 analog mux | **Rejected for direct antenna RF switching**; 5 Ω typical on-resistance, 85 pF typical on-capacitance, 5.5 V maximum signal/supply range and 30 mA maximum continuous signal current make it an unsuitable drop-in NFC coil selector |
| ST AN6121 switching module | RF branch reference | **Reference topology only**; adapt to exact reader mode and validate the complete circuit |

The 85 pF typical on-capacitance of TMUX1208 corresponds to about 138 Ω capacitive reactance at 13.56 MHz. That is a significant shunt load for a tuned antenna network, so its 65 MHz bandwidth headline is not enough to qualify it for this job.

### NFC decision gate — single-board constraint

V2 is the one planned physical prototype. Do not make a second or third PCB a prerequisite. Before release, complete a paper-and-tool design review of the full 64-channel circuit using the ST reference topology, current datasheets, antenna calculations, the actual PCB stack-up, and an explicit parasitic/coupling risk review. Use the one V2 board to validate the complete system after fabrication.

Design-for-debug provisions are mandatory where practical: accessible reader SPI/IRQ test points; global antenna disable; observable decoder address/enable signals; measurement pads around the RF matching network; DNI/alternative tuning footprints where they do not compromise RF behavior; and a safe way to isolate the LED rail from logic during bring-up. These provisions do not replace RF engineering or guarantee that every tuning issue can be corrected without a re-spin.

The one-board release gate must include: (1) antenna geometry and inductance estimate for all 64 identical cells; (2) matching-network calculations from ST's antenna design guidance; (3) a complete selected/unselected coil switch analysis; (4) estimated aggregate parasitic capacitance and mutual coupling; (5) checks of MOSFET voltage, current, gate drive, and switching timing; (6) decoder output loading and driver margins; and (7) documented worst-case power/thermal analysis. Any unresolved item is a release risk, not a test plan that assumes another PCB.

## 4.2 Power and LED research — preliminary, not final selections

The power tree must be sized from a written worst-case budget, not from typical current.

- Espressif's ESP32-S3 hardware schematic checklist recommends a 3.3 V supply capable of at least 500 mA and calls for local decoupling and input protection. Treat 500 mA as the controller supply design floor, not the complete board budget.
- Worldsemi lists WS2812B-MINI-X1-V6 (3535 package) at 12 mA per color channel. At the stated channel maximum, 64 LEDs can draw up to 64 × 3 × 12 mA = **2.304 A at 5 V** for full-white output, before controller, NFC, storage, and conversion losses. Firmware brightness/current limiting is therefore required unless the 5 V system is designed for the full load.
- TI TPS63070 is a buck-boost candidate with a stated 2 A boost output at VIN = 4 V and VOUT = 5 V. That is **not sufficient by itself** for the calculated 2.304 A all-white LED maximum. Do not assign it as the full LED-rail supply.
- TI BQ24074 offers single-cell charging and power-path management, with programmable input-current limits up to 1.5 A and charge current up to 1.5 A. That does not establish that it can support the complete board load while charging; its input/current and thermal limits must be included in the power-tree analysis.
- TI TPS61088-Q1 is a higher-current boost candidate, but its automotive qualification and switch-current rating do not automatically prove the required continuous 5 V output current or thermal performance on this PCB. It is not approved without a full datasheet-based calculation.

**Current power direction:** separate the high-current 5 V LED distribution from the quiet 3.3 V logic/NFC supply, with controlled brightness and local bulk/decoupling. The final charger, boost/buck regulators, USB-C current mode, battery, protection, connector rating, copper width, and thermal design remain open until the complete operating modes and load budget are calculated.

## 5. Antenna design and validation rule

An antenna generator can provide a starting spiral, but it cannot guarantee a working NFC antenna on the finished board. Final performance depends on measured coil inductance, parasitic capacitance, matching components, PCB stack-up, nearby copper, the board surface, the tag, and the piece materials.

Before PCB release, calculate or document:
- spiral dimensions, trace width, spacing, layer, and via details;
- estimated inductance and resistance from the selected geometry and stack-up, plus the method/tool used;
- matching-component values;
- calculated matching values and tuning provision around 13.56 MHz;
- expected read geometry and a clearly identified first-article measurement procedure with the final tag and board surface;
- a coupling/cross-read risk analysis for adjacent squares and inactive antennas, plus first-article acceptance criteria.

The final design must be tested in the actual mechanical stack. A metal insert must remain an open question until the piece is tested with the tag.

## 6. GitHub/KiCad checkpoint sequence

| Checkpoint | Deliverable | Status |
|---|---|---|
| 00 — Architecture baseline | System architecture and this decision register | Complete |
| 01 — KiCad library pass | Exact symbols, footprints, and datasheets for confirmed parts | Not started |
| 02 — Controller and USB | ESP32-S3 module, USB-C programming, reset/boot, and power plan | Not started |
| 03 — NFC front-end decision | ST25R3916B selected design candidate; one-reader / 64-coil hierarchical control; complete RF branch review required before fabrication | In progress |
| 04 — Full NFC design review | Complete 64-channel schematic, antenna calculations, switch analysis, and design-for-debug provisions | Not started |
| 05 — LED and storage | LED/driver and MicroSD circuits with current and signal-integrity budgets | Not started |
| 06 — Complete schematic | All blocks connected; ERC and independent pin-by-pin review | Not started |
| 07 — PCB layout | Placement, antenna geometry, stack-up, routing, power distribution, and DRC | Not started |
| 08 — Pre-fabrication audit | Datasheet/footprint audit, calculations, Gerbers, drill, BOM, and assembly review | Not started |
| 09 — Single V2 first-article validation | Bring-up and full-board test on the one manufactured prototype | Not started |

Every accepted checkpoint should be committed to GitHub with the KiCad project files, the updated decision register, and a short verification note. V2 has one planned PCB fabrication; no checkpoint may assume a separate test-board order. Never silently replace a selected part or pin assignment; record the change and its reason.


## 10. Current exact-part checkpoint

The detailed, sourced NFC component list is maintained in [NFC_DESIGN_DECISION.md](NFC_DESIGN_DECISION.md). The current selected reader is ST25R3916B-AQET. The current 64-channel RF reference branch is ST AN6121 Figure 7: 4 × DMN10H700S plus 1 × IRLML2030TRPbF per antenna. For 64 antennas this is 256 × DMN10H700S and 64 × IRLML2030TRPbF, plus per-antenna matching and switch components. The 9 × SN74HC138PWR tree is the digital one-of-64 control candidate, not an RF mux. The ST8R00WPUR is the gate-control boost candidate. See the detailed document for exact caveats and pre-fabrication checks.

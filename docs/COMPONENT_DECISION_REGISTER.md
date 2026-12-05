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
| Piece identification | NXP NTAG213 NFC-A / Type 2 inlay under each piece | Tag family selected; 32 tags for a standard chess set, up to 64 only if custom-game physical piece count requires it; inlay dimensions depend on piece base |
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

- Final release approval of the ST25R3916B-AQET support circuit and 64-channel RF implementation after full datasheet, errata, package, parasitic, coupling, and gate-drive review.
- 64 antenna spiral geometry, trace width/spacing, layer, inductance, resistance, Q, and self-resonant frequency.
- Final per-antenna matching values and any damping components.
- Final crystal part number and load capacitors after ST AN6134 oscillator-margin review.
- Final NFC tag inlay dimensions and piece construction; NTAG213 family is selected.
- Any metal insert or retention material inside the pieces.
- Final LED brightness limit and 5 V power budget; WS2812B-MINI-V6 3535 is the selected LED candidate.
- MicroSD socket footprint and SPI versus SDMMC interface.
- USB-C power arrangement, protection, battery charger, and all rail current ratings.
- Side expansion connector pinout and electrical standard.
- Exact GPIO pin assignments after boot-strapping, SPI, LED, decoder, and expansion-bus audit.

## 4. NFC multiplexer engineering note

The antenna selector is an RF design decision, not just a digital address-decoder choice.

- The NXP PN532 datasheet shows TX1 and TX2 driving a tuned antenna network. Its example application circuit includes matching/filter components between the reader and a single loop antenna. See the [official PN532 datasheet, application information](https://www.nxp.com/docs/en/nxp/data-sheets/PN532_C1.pdf).
- ST's [AN6121, “How to implement an NFC coil multiplexer for multi-antenna switching”](https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf), Rev. 2 (November 2025), is an excellent reference for the problem. It explicitly discusses separate antenna matching, antenna selection, parasitic coupling, and grounding the unused coil.
- **Important limitation:** AN6121 lists ST25R200, ST25R3916, ST25R3918, ST25R3916B, ST25R3917B, and ST25R500. Its circuit must not be copied directly into a PN532 design without re-engineering and validation.
- A generic low-voltage 8:1 analog mux is not approved for the antenna path merely because it has enough channels. The RF path, voltage/current limits, on-resistance, capacitance, off-state coupling, matching, and both antenna terminals must all be reviewed.

**Decision gate:** choose the NFC front end first; then design and test one antenna plus its switch and matching network; measure the assembled coil at 13.56 MHz; only after that works should the circuit be replicated across all 64 squares.


## 4.1 Selected NFC component direction — one reader / 64 differential coils

The detailed part list, quantities, manufacturer references, and pre-fabrication engineering checks are maintained in [NFC_DESIGN_DECISION.md](NFC_DESIGN_DECISION.md).

**Selected NFC reader:** STMicroelectronics **ST25R3916B-AQET**, active UFQFPN32 5 × 5 mm part. Use SPI and the required 27.12 MHz crystal oscillator. Exact crystal and load capacitors remain open until AN6134 review.

**Selected RF reference topology:** ST AN6121 Rev. 2 Figure 7 differential antenna switching module. It applies to ST25R3916B and includes:
- Q1/Q2/Q3/Q5: four Diodes Inc. **DMN10H700S** MOSFETs per antenna.
- Q4: one Infineon **IRLML2030TRPbF** control MOSFET per antenna.
- R1/R2 reference values 620 kΩ / 8.2 kΩ.
- C1/C4 reference values 180 pF; C2/C3 are DNP in the ST figure.
- A boosted C+ gate-control rail; **ST8R00WPUR** is the active 6–12 V boost candidate.

For 64 coils, the reference branch implies 256 × DMN10H700S, 64 × IRLML2030TRPbF, 128 RF capacitor positions, and 128 resistor positions. The reference R/C values are not automatically the final values for LumiMate's coil geometry.

**Selected digital address tree candidate:** 9 × TI **SN74AHCT138PWR** 3-to-8 decoders, one root plus eight child decoders. Power the AHCT devices from 5 V: their TTL-compatible inputs accept ESP32-S3 3.3 V address bits, while their 5 V outputs provide a defined high level for the IRLML2030 branch-control gates. Six ESP32-S3 GPIO address bits select one of 64 outputs. The AAHCT138 is logic control only, not an RF switch. Use the root active-high enable as global disable and break-before-make scanning. Add 64 × 47 kΩ SW+ pull-ups as a starting value so branch-control gates are defined if decoder outputs are high impedance. This makes the branch-side reference count 192 resistors total (128 ST reference R1/R2 positions plus 64 fail-safe pull-ups), with final values still subject to schematic review.

**Other selected parts:** ESP32-S3-WROOM-1-N16R8 controller module; NXP NTAG213 inlays for the pieces; Worldsemi WS2812B-MINI-V6 3535 RGB LEDs; TI SN74AHCT125PWR 5 V LED data buffer candidate.

**RF scalability evidence:** ST AN6121 Rev. 2 demonstrates a six-antenna hardware proof of concept, but its conclusion states that the architecture can drive up to 84 antennas depending on antenna dimensions and specifically names game boards as an application. Thus 64 is within ST's stated architecture range. This does not validate LumiMate's exact coil geometry, switch loading, coupling, or PCB layout. ST also warns that the boosted gate-control/cascade supply loads the RFO ports and causes losses. See docs/PREFAB_ENGINEERING_CALCULATIONS.md for the first-pass calculations and open gates. Before PCB release, the complete branch, aggregate loading, coil coupling, Q, gate drive, and full board layout must be reviewed. V2 remains the one planned physical PCB; no separate one-coil or eight-coil PCB is assumed.

**Rejected direct RF mux:** TI TMUX1208 is not approved as a direct 13.56 MHz antenna switch. Its on-capacitance and signal limits make it an unsuitable drop-in replacement for the ST topology.

## 4.2 Power and LED research — preliminary, not final selections

The power tree must be sized from a written worst-case budget, not from typical current.

- Espressif's ESP32-S3 hardware schematic checklist recommends a 3.3 V supply capable of at least 500 mA and calls for local decoupling and input protection. Treat 500 mA as the controller supply design floor, not the complete board budget.
- Worldsemi lists WS2812B-MINI-V6 in a 3535 package at 12 mA per color channel. At the stated channel maximum, 64 LEDs can draw up to 64 × 3 × 12 mA = **2.304 A at 5 V** for full-white output, before controller, NFC, storage, and conversion losses. Firmware brightness/current limiting is therefore required unless the 5 V system is designed for the full load.
- TI TPS63070 is a buck-boost candidate with a stated 2 A boost output at VIN = 4 V and VOUT = 5 V. That is **not sufficient by itself** for the calculated 2.304 A all-white LED maximum. Do not assign it as the full LED-rail supply.
- TI BQ24074 offers single-cell charging and power-path management, with programmable input-current limits up to 1.5 A and charge current up to 1.5 A. That does not establish that it can support the complete board load while charging; its input/current and thermal limits must be included in the power-tree analysis.
- TI TPS61088-Q1 is a higher-current boost candidate, but its automotive qualification and switch-current rating do not automatically prove the required continuous 5 V output current or thermal performance on this PCB. It is not approved without a full datasheet-based calculation.

**Corrected power direction:** USB-C is fixed at 5 V only; do not use a 9 V/3 A PD contract. Preferred path candidate is TI BQ25792 for 5 V-input 2S battery charging and NVDC power-path/battery supplement, followed by TI TPS543620RPYR to regulate the BQ25792 SYS rail to 5 V. TI TUSB320LAI is the leading Type-C current-advertisement detector (default / 1.5 A / 3 A). Battery is a protected 2S pack with BMS, balancing and NTC; exact pack SKU remains open. See docs/POWER_ARCHITECTURE_USB5V.md.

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

The detailed, sourced NFC component list is maintained in [NFC_DESIGN_DECISION.md](NFC_DESIGN_DECISION.md). The current selected reader is ST25R3916B-AQET. The current 64-channel RF reference branch is ST AN6121 Figure 7: 4 × DMN10H700S plus 1 × IRLML2030TRPbF per antenna. For 64 antennas this is 256 × DMN10H700S and 64 × IRLML2030TRPbF, plus per-antenna matching and switch components. The 9 × SN74AHCT138PWR tree is the digital one-of-64 control candidate, not an RF mux. The ST8R00WPUR is the gate-control boost candidate. See the detailed document for exact caveats and pre-fabrication checks.


## USB-C and removable storage candidates

- USB-C receptacle: **GCT USB4105-GF-A**, 16-pin USB 2.0 top-mount, 5 A VBUS contact rating. Candidate for 5 V-only USB-C input.
- USB data ESD: **TI TPD2EUSB30DRTR** on D+ / D−. Keep VBUS protection rated for the actual 5 V input and foreseeable transients.
- MicroSD socket: **Molex 104031-0811**, push-pull 8-contact, 1.42 mm profile, card-detect switch, 0.5 A rating.
- MicroSD ESD: **TI TPD4E05U06DQAR**, four low-capacitance channels for SPI signals. The part is active but TI currently lists it out of stock; confirm a source or select an equivalent before BOM freeze.

These are candidates pending schematic-level pinout, protection, footprint, and sourcing checks. See docs/PREFAB_ENGINEERING_CALCULATIONS.md.


## Optional battery path (not frozen)

- Battery concept: protected 2S Li-ion pack, 7.4 V nominal / 8.4 V full, with integrated BMS, cell balancing, and temperature sensing.
- Example sizing: 3 Ah pack (22.2 Wh nominal); 80% usable-energy estimate gives about 0.89 h at 20 W full load or 1.83 h at the 50%-LED study load.
- Charger/power-path candidate: **TI BQ25792**, 1–4 cell buck-boost charger with 5 A charge capability and NVDC power path. Use TUSB320LAI to detect Type-C current advertisement; no USB-PD voltage negotiation is required.
- Pack/BMS continuous rating should be at least 5 A; 6 A is the preferred margin target for the 2S example.
- No battery SKU or charger circuit is approved until the user confirms an internal rechargeable battery and the pack's actual datasheet is selected.


## Corrected 5 V USB-C and battery power path

- USB-C input is **5 V only**. 9 V/12 V PD is explicitly excluded.
- Preferred power-path charger: **TI BQ25792**, configured for a protected 2S battery. It supports 3.6–24 V input, 1–4 cell charging, NVDC power path and battery supplement mode.
- Preferred 5 V system regulator: **TI TPS543620RPYR**, 6 A class buck from the 2S SYS rail.
- Type-C current detection: **TI TUSB320LAI**, sink mode; detects default, 1.5 A or 3 A advertised Type-C current. Legacy USB-A cable behaviour must also be checked.
- Battery: protected 2S pack with BMS, balancing and NTC; exact pack and capacity remain open.
- The battery supplements the USB input if the board load exceeds the source limit. If the source has spare capacity, the charger uses it to charge the battery.
- The ST8R00 remains only the RF switch gate-rail boost, not the main power supply.
- See docs/POWER_ARCHITECTURE_USB5V.md for the corrected power path and current calculations.


## 4.3 Configurable hardware options — adopted for the one-board V2

The single V2 PCB will include controlled solder-jumper / 0-ohm-resistor options where they reduce the risk of uncertain component choices. This is especially useful for documented antenna-matching alternatives and selected power/configuration options.

- Use three-pad A–COM–B solder jumpers for mutually exclusive paths. Never close both sides unless the schematic explicitly permits it.
- Use optional/DNP component footprints for tuning positions; document the default population in the BOM and assembly notes.
- RF jumpers and pads are part of the 13.56 MHz network. Their open/closed parasitics must be included in matching and coupling calculations.
- Never use a simple jumper to connect USB VBUS directly to the battery or parallel regulator outputs.
- The NFC selector must still select one antenna at a time and preserve the safe global-disable / break-before-make sequence.
- Every option must have a silkscreen label, schematic note, default state, and explicit warning if incorrect population can cause a short, detuning, or unsafe state.

The complete implementation rules and proposed option areas are in [CONFIGURABLE_HARDWARE_JUMPERS.md](CONFIGURABLE_HARDWARE_JUMPERS.md). This flexibility does not make an unverified RF circuit safe to fabricate; the default configuration must still pass the full calculations and schematic review.


## 4.4 Critical errata — mandatory before schematic freeze

Read [CRITICAL_DESIGN_ERRATA_AND_RELEASE_GATES.md](CRITICAL_DESIGN_ERRATA_AND_RELEASE_GATES.md) before using any earlier pin map or RF-switch notes. It corrects the ST25R3916B supply-pin directions and explicitly separates the ST25R3916B-AQET UFQFPN32 pinout from the related 3917B/3919B variants. It also marks the AN6121 transistor netlist, matching values, decoder break-before-make behavior, and power-stage sizing as not released. Earlier notes are design history only where they conflict with this errata. **Fabrication remains blocked.**

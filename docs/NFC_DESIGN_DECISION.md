# LumiMate V2 — NFC Architecture and Component Decision

**Document status:** Engineering selection checkpoint — not yet a fabrication release  
**Constraint:** V2 is the one planned physical PCB prototype. The design must be reviewed on paper and against manufacturer documentation before PCBWay fabrication. No separate one-coil or eight-coil PCB order is assumed.

## 1. NFC system requirement

- 8 × 8 playing grid; 64 individual piece-detection locations.
- One NFC tag under each piece.
- One PCB loop antenna assigned to each square.
- The ESP32-S3 scans the 64 locations and maintains the board state locally.
- Only one square antenna should be selected per scan cycle. All unselected antennas must be isolated and suppressed so they do not create unwanted fields or cross-reads.
- The browser is not required for NFC scanning or game-state calculations.

## 2. Selected NFC reader

| Item | Selected part | Status | Reason |
|---|---|---|---|
| NFC front-end | **STMicroelectronics ST25R3916B-AQET** | Selected | Active production part; UFQFPN-32, 5 × 5 mm; NFC-A/B/F/V reader support; SPI up to 10 Mbit/s; 27.12 MHz crystal oscillator; automatic antenna tuning and RF diagnostics |
| Package | UFQFPN32, 5 × 5 mm, 0.5 mm pitch | Confirmed for -AQET | Use the exact AQET package, not the AQWT wettable-flank variant (NRND) |
| Reader clock | 27.12 MHz crystal | Leading candidate: Abracon ABM10W-27.1200MHZ-8-D1X-T3; not yet released | The 8 pF version has 27.12 MHz frequency, ±10 ppm tolerance, ±20 ppm temperature stability, 50 Ω maximum ESR for 20–29.999 MHz, 10–100 µW drive level, and -40 to +85 °C range. These meet AN6134's limits. Initial load-capacitor candidate: 2 × Murata GRM1555C1H4R0BA01D (4 pF ±0.1 pF, 50 V, C0G, 0402), based on C_S≈2 pF and C_IC≈4 pF; actual C_S must be estimated from the final layout and the values must be tuned. AN6134 requires ≥5× ESRmax negative-resistance margin (≥250 Ω), verified on the final oscillator layout |
| Host interface | SPI | Selected | Shared SPI bus with dedicated CS, IRQ, reset/control as needed |

**Why ST25R3916B:** it is a high-performance NFC reader with a documented multi-antenna switching application note (AN6121), antenna design note (AN5276), layout note (AN5240), single-ended matching note (AN5592), and crystal note (AN6134). This gives a much stronger engineering basis than choosing a generic reader module or PN532 for a custom 64-coil board.

## 3. Selected 64-channel RF direction

**Current direction: one ST25R3916B-AQET reader, one differential RF antenna path, 64 individually selectable PCB coils, and the differential per-antenna switching module in ST AN6121 Figure 7.**

The differential approach is preferred over the simpler single-ended option because ST describes differential antennas as having higher linearity and better immunity to supply, temperature, and substrate noise; AN5592 recommends differential topology for low-power applications where better range is desired. LumiMate has a dense RGB LED and digital system, so RF noise immunity and read margin matter more than minimizing the switch count.

### 3.1 Per-antenna switching module — ST AN6121 Figure 7

The reference module contains:

- Q1, Q5: two RFO series MOSFETs — **Diodes Inc. DMN10H700S**
- Q2, Q3: two unused-antenna grounding MOSFETs — **Diodes Inc. DMN10H700S**
- Q4: control MOSFET — **Infineon IRLML2030TRPbF**
- R1: 620 kΩ (reference value)
- R2: 8.2 kΩ (reference value)
- C1, C4: 180 pF (reference values)
- C2, C3: DNP in the ST reference figure
- C+: boosted gate-control supply
- SW+: per-antenna logic control

For 64 antenna branches, the reference topology implies **256 × DMN10H700S and 64 × IRLML2030TRPbF**, plus 128 RF capacitor positions and 128 resistor positions. This is a large circuit, but it follows a published ST topology rather than assuming a generic analog mux can switch the RF signal.

**Important:** the 620 kΩ, 8.2 kΩ, and 180 pF values are the AN6121 reference-module values, not automatically the final values for LumiMate's 36 mm-pitch coils. The final RF matching values depend on the actual coil inductance, resistance, Q, PCB stack-up, and reader matching target. Retain suitable footprints and calculate the values using AN5276 and STSW-ST25R004. Do not copy a demo antenna's values blindly.

### 3.2 Gate-control supply

- Candidate: **STMicroelectronics ST8R00WPUR**, DFN8 4 × 4 mm.
- ST lists it as active and in volume production; adjustable 6–12 V output, input 4–6 V; maximum output current is 0.5 A at 12 V (the 1 A rating applies at 6 V).
- AN6121 specifically uses an ST8R00W-family boost supply to provide the elevated gate-control voltage for the RFO MOSFETs when using more than four antennas.
- Set the gate-control rail according to the exact MOSFET gate requirements and AN6121 design. 12 V is the reference note's stated level for turning on the RFO NMOS path.
- This rail is for RF switch gate control only. It is not the 5 V LED rail or the 3.3 V logic rail.

### 3.3 Digital 64-way address tree

Candidate control logic:

- **9 × TI SN74AAHCT138PWR**, TSSOP-16, 3-to-8 decoder, powered at 5 V so its output-high level can drive the IRLML2030 control gate above its 4.5 V characterized point. Its TTL-compatible inputs accept ESP32 3.3 V logic.
- One root decoder selects one of eight banks.
- Eight child decoders each select one of eight coils in their bank.
- Six ESP32-S3 address GPIOs provide the 3-bit bank address and 3-bit local address.
- The SN74AAHCT138 is powered from 5 V; its TTL-compatible inputs accept the ESP32-S3's 3.3 V address signals, while its 5 V output high provides a fully specified drive level for the IRLML2030TRPbF branch-control MOSFET. Its selected output is active-low. The final schematic must retain a defined high default on every SW+ control node and verify the transistor polarity.
- Use the decoder enable inputs to implement a global antenna-disable state. During every address change: disable all decoder outputs, change the address, wait for logic/RF switching to settle, then enable the selected branch.
- Add a defined pull-up on each SW+ / Q4 gate node (47 kΩ is a starting value) so an unpowered or high-impedance decoder cannot leave the branch-control MOSFET floating. Pull the root decoder's active-high global enable low at reset so all child decoders remain disabled.
- The HC138 is logic selection only. It is not an RF switch and does not carry the 13.56 MHz antenna signal.

### 3.4 RF feasibility and limitations

- AN6121 Rev. 2 explicitly lists ST25R3916B as supported.
- AN6121 says each antenna is individually tuned and that unused antennas need isolation and grounding/suppression because switch parasitic capacitance can cause crosstalk.
- The AN6121 hardware proof of concept uses six antennas. Its conclusion explicitly states that the approach can drive **up to 84 antennas depending on antenna dimensions**, and specifically mentions game boards and sorting tables. Therefore 64 is within ST's stated architecture range, but ST does not claim that every arbitrary 64-coil geometry is guaranteed.
- ST warns that the boosted gate-control/cascade supply can load the RFO ports and cause losses. Unused antennas must also be isolated and suppressed to prevent parasitic fields and cross-reads.
- Therefore, the one-reader/64-coil architecture is supported in principle by ST's published scaling statement, but LumiMate's exact 36 mm-pitch layout is not yet validated. Before PCB release, complete a full circuit review of switch parasitics, aggregate loading, adjacent-coil coupling, Q, gate drive, and the 64-branch physical layout.
- A generic analog mux such as TI TMUX1208 is not approved in the direct RF path.

## 4. NFC piece tags

| Item | Selected part/family | Status |
|---|---|---|
| Tag IC family | **NXP NTAG213** | Selected for V2 piece identification |
| Tag format | 13.56 MHz NFC Forum Type 2 / ISO/IEC 14443-A inlay | Selected |
| UID | Manufacturer-programmed 7-byte UID | Suitable as a piece identifier |
| Memory | 144 bytes user memory | Enough for a small optional piece record; board can use UID as the primary lookup key |
| Tag quantity | 32 for a standard chess set; up to 64 if a supported custom game uses 64 physical pieces | Do not automatically order 64 tags just because the board has 64 antenna coils; the tag count follows the number of physical pieces |

Use NTAG213 inlays with an antenna sized for the actual piece base. The final inlay dimensions and tag antenna must be chosen with the piece mechanical design. NTAG213's UID is an identifier, not a secure anti-cloning credential; this is acceptable for a chess-piece identity system unless anti-counterfeit security becomes a requirement. Avoid metal directly behind the tag antenna unless the final mechanical stack includes a suitable ferrite isolation layer and is validated.

## 5. Main controller and lighting components

| Function | Selected part | Status / notes |
|---|---|---|
| Main MCU module | **Espressif ESP32-S3-WROOM-1-N16R8** | Selected, consistent with the project's N16R8 target; 16 MB flash + 8 MB PSRAM; onboard PCB antenna. Follow Espressif's module antenna keepout. Its specified upper operating temperature is 65 °C for the N8R8/N16R8 variants, so enclosure thermal design matters. |
| Square RGB LED | **Worldsemi WS2812B-MINI-V6, 3535 package** | Selected candidate; 64 pieces. Worldsemi lists 3.3–5.5 V and 12 mA per color channel. |
| LED data buffer | **TI SN74AHCT125PWR** | Selected candidate; power at 5 V, TTL-compatible input accepts ESP32 3.3 V data. One buffer channel can drive the serial LED chain; keep unused inputs defined. |
| LED power budget | 5 V LED rail | At 12 mA per color channel, theoretical 64-LED full-white maximum is 64 × 3 × 12 mA = **2.304 A**, before other board loads. Firmware brightness/current limiting is required unless the rail and input source are designed for the full load. |

## 6. Current component list and quantities

| Ref / function | Part | Quantity | Status |
|---|---|---:|---|
| NFC reader | ST25R3916B-AQET | 1 | Selected |
| 27.12 MHz clock | Crystal matching AN6134 requirements | 1 | Exact PN pending |
| RF series/ground switch FETs | DMN10H700S | 256 | ST AN6121 Figure 7 part |
| RF branch control FET | IRLML2030TRPbF | 64 | ST AN6121 Figure 7 part |
| 3-to-8 decoder | SN74AAHCT138PWR | 9 | Selected control-tree candidate |
| RF gate boost | ST8R00WPUR | 1 | Selected candidate; calculate C+ rail and supply network |
| RF branch resistors | 620 kΩ and 8.2 kΩ | 64 each | AN6121 reference values; confirm in final branch review |
| RF branch capacitors | 180 pF C0G/NP0 | 128 positions | AN6121 reference values; final values must be calculated |
| NFC piece tag | NTAG213 inlay | 64 | Selected family; physical inlay size pending |
| MCU module | ESP32-S3-WROOM-1-N16R8 | 1 | Selected |
| RGB LED | WS2812B-MINI-V6 3535 | 64 | Selected candidate |
| LED buffer | SN74AHCT125PWR | 1 | Selected candidate |

## 7. Parts deliberately not finalized yet

These require actual load, geometry, or interface calculations before selecting exact part numbers:

- NFC antenna spiral dimensions, trace width, spacing, layer, inductance, resistance, Q, and self-resonant frequency.
- Final per-antenna matching network values and any damping resistor.
- Final RF capacitor values and voltage ratings after the coil/antenna model is calculated.
- 27.12 MHz crystal leading candidate: Abracon ABM10W-27.1200MHZ-8-D1X-T3 (8 pF, 50 Ω max ESR). Initial load-capacitor candidate: 2 × Murata GRM1555C1H4R0BA01D, 4 pF C0G 0402, using C_S≈2 pF and C_IC≈4 pF as first-pass assumptions. Final values remain open pending layout parasitic estimate and AN6134 negative-resistance verification.
- 5 V and 3.3 V regulator/charger/battery protection parts after the full power budget is calculated.
- USB-C connector, ESD, fuse, and input-current strategy.
- MicroSD socket and interface support components.
- Side expansion connector and electrical standard.
- Exact ESP32 GPIO pin assignment after the complete bus and boot-strapping audit.

## 8. Pre-fabrication engineering checks

No separate test PCB is assumed. Before the one V2 PCB is sent to PCBWay, document:

1. Reader support circuit and crystal oscillator compliance with DS13541 and AN6134.
2. Differential matching network and 64 branch switch schematic against AN5276 and AN6121.
3. All 64 antenna geometries and inductance estimates from the actual stack-up.
4. Aggregate inactive-antenna parasitics and adjacent-coil mutual coupling analysis.
5. MOSFET voltage ratings, gate-source limits, gate charge, on-resistance, switching state, and control polarity.
6. Boost rail start-up, current, ripple, and fault-safe behavior.
7. Decoder logic levels, active-low behavior, output loading, global disable, and break-before-make timing.
8. RF layout against AN5240, including continuous ground return under matching components and separation from LED switching currents.
9. Full power/thermal budget for ESP32, NFC, LEDs, SD, and battery/USB operating modes.
10. Footprint, pin-number, orientation, and assembly audit for every selected part.

## 9. Manufacturer references

- ST25R3916B product page and DS13541 Rev. 11: https://www.st.com/en/nfc/st25r3916b.html
- ST AN6121 Rev. 2 — multi-antenna switching: https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf
- ST AN5276 Rev. 6 — antenna design and matching: https://www.st.com/resource/en/application_note/dm00591454-antenna-design-for-st25r3916-stmicroelectronics.pdf
- ST AN5240 Rev. 5 — RF PCB layout: https://www.st.com/resource/en/application_note/an5240-layout-recommendations-for-the-design-of-boards-with-the-st25r391616b-1717b-18-19b-and-2020b-devices-stmicroelectronics.pdf
- ST AN5592 Rev. 1 — single-ended antenna matching and topology comparison: https://www.st.com/resource/en/application_note/dm00755008-st25r-single-ended-antenna-matching-stmicroelectronics.pdf
- ST AN6134 Rev. 1 — crystal oscillator design: https://www.st.com/resource/en/application_note/an6134-guidelines-for-crystal-oscillator-design-on-st25-nfc-readers-stmicroelectronics.pdf
- STSW-ST25R004 — antenna matching calculation/simulation tool: https://www.st.com/en/embedded-software/stsw-st25r004.html
- TI SN74AAHCT138: https://www.ti.com/product/SN74AAHCT138
- TI SN74AHCT125: https://www.ti.com/product/SN74AHCT125
- Diodes Inc. DMN10H700S: https://www.diodes.com/part/view/DMN10H700S
- Infineon IRLML2030: https://www.infineon.com/assets/row/public/documents/24/49/infineon-irlml2030-datasheet-en.pdf
- ST8R00: https://www.st.com/en/power-management/st8r00.html
- NXP NTAG213/215/216: https://www.nxp.com/products/NTAG213_215_216
- Espressif ESP32-S3-WROOM-1 datasheet: https://www.espressif.com/sites/default/files/documentation/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf
- Worldsemi WS2812B-MINI-V6: https://www.world-semi.com/products/ws2812b-mini-v6.html

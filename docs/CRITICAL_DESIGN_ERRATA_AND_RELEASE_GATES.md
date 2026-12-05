# LumiMate V2 — Critical Design Errata and Verification Gate

**Updated: 2026-12-05**  
**Release status: NOT fabrication-ready. Do not release Gerbers or order the single V2 PCB.**

This document supersedes any earlier statement in project notes that treats the ST25R3916B support circuit, AN6121 branch wiring, 64-channel decoder, or power tree as fully pinned down. The purpose is to remove unsafe assumptions before schematic capture. It does not claim that the design has been electrically simulated or physically tested.

## 1. ST25R3916B-AQET pinout and supply correction

The selected ordering code ST25R3916B-AQET is the active UFQFPN32 5 × 5 mm package. Use the **UFQFPN32/VFQFPN32 pin-number column** in ST datasheet DS13541 Rev. 11.0 for this package; do not use WLCSP coordinates.

The previous draft statement that every named VDD pin should be tied directly to 3.3 V is incorrect and must not be used. The pin table distinguishes external supply inputs from internal regulator outputs:

| UFQFPN32 pin | Signal | Datasheet type / meaning | Schematic treatment |
|---:|---|---|---|
| 1 | VDD_IO | Positive supply input for peripheral communication | Supply from the chosen logic rail within datasheet limits; decouple locally |
| 3 | VDD_D | Digital regulator output | Do not treat as a generic supply input; use only as specified by ST |
| 4 | XTO | Crystal oscillator output | Crystal network per AN6134 and datasheet |
| 5 | XTI | Crystal oscillator input | Crystal network per AN6134 and datasheet |
| 6 | GND_D | Digital ground | Ground per ST layout guidance |
| 7 | VDD_A | Analog regulator output | Do not tie to 3.3 V as if it were an input |
| 8 | VDD | External positive supply input | Follow ST recommended supply topology and decoupling |
| 9 | VDD_RF | Regulated antenna-driver supply output | Do not tie to 3.3 V as if it were an input |
| 10 | VDD_TX | External positive supply input for TX | Follow ST recommended supply topology and decoupling |
| 11 | VDD_AM | Regulated AM supply output | Do not tie to 3.3 V as if it were an input |
| 12, 16 | GND_DR1, GND_DR2 | Antenna-driver grounds | Ground per ST layout guidance |
| 13, 15 | RFO1, RFO2 | Antenna-driver outputs | Route through the validated RF network only |
| 14 | VDD_DR | Antenna-driver positive supply input | Follow ST recommended supply topology and decoupling |
| 17 | EXT_LM | External load-modulation MOS gate driver | Not an NC pin; handle according to the selected operating mode and datasheet |
| 18, 19 | AAT_A, AAT_B | Automatic antenna-tuning outputs | Use only with a designed AAT network; otherwise follow ST's unused-pin guidance |
| 20 | I2C_EN | I²C interface enable input | Do not assume a logic level until the exact DS13541 Rev. 11 interface-mode description and recommended circuit are checked |
| 21 | VSS | Die substrate ground | Ground per ST layout guidance |
| 22, 23 | RFI1, RFI2 | Receiver inputs | Connect only through the validated differential matching/receiver network |
| 24 | AGDC | Analog reference | Apply the specified external capacitor / layout treatment |
| 25 | TAD2 | Test output | Follow ST unused/test-pin guidance |
| 26 | GND_A | Analog ground | Ground per ST layout guidance |
| 27 | IRQ | Interrupt output | Connect to a compatible ESP32 input; check output type and pull requirements |
| 28 | MCU_CLK | MCU clock output | Optional; follow unused-pin guidance if not used |
| 29 | BSS | Active-low SPI enable | ESP32 chip select |
| 30 | SCLK | SPI clock | ESP32 SPI clock |
| 31 | MOSI | SPI data input | ESP32 MOSI |
| 32 | MISO | SPI data output | ESP32 MISO |
| Exposed pad | GND | Thermal/electrical ground | Connect as ST package/layout guidance requires |

**Important:** ST datasheet pin descriptions identify VDD, VDD_TX and VDD_DR as positive supply inputs; VDD_D, VDD_A, VDD_RF and VDD_AM are regulator outputs. Their exact interconnection, bypass capacitors, voltage-domain limits, and any optional external connections must be copied from the current ST recommended application circuit—not guessed from signal names.

Also, do not apply the ST25R3917B/3919B NC-pin table to ST25R3916B. For ST25R3916B, pins 17–19 are EXT_LM, AAT_A and AAT_B as listed above.

## 2. AN6121 RF switch: reference only, not a released netlist

ST AN6121 Rev. 2 is the correct starting reference for the multi-antenna concept. Its Figure 7 branch must be transcribed from the actual figure, including each MOSFET's source, drain and gate, resistor endpoints, capacitor endpoints, and the C+ connection. Do not infer a transistor's role from its reference designator or the BOM alone.

ST's technical support explanation for this circuit says:
- SW+ LOW selects the antenna: Q4, Q2 and Q3 are off; Q1 and Q5 are on; the RFO signal reaches the coil.
- SW+ HIGH deselects the antenna: the RFO path is high impedance and the unused antenna is pulled to ground through Q2/Q3.

This polarity is useful for reviewing the logic tree, but it is not a substitute for a figure-level schematic audit. The exact MOSFET orientation and branch netlist remain **unverified for LumiMate**. Do not release a fabricated branch based only on prose.

AN6121's listed 180 pF capacitors and 620 kΩ / 8.2 kΩ resistors belong to its reference selector circuit. They are not the final antenna matching values for the LumiMate coil. Keep the antenna matching network separate and derive it from the actual differential antenna interface, extracted parasitics, and measured coil parameters.

The 64-branch BOM quantities are provisional only:
- 4 × DMN10H700S per branch and 1 × IRLML2030TRPbF per branch are the reference candidate devices.
- 64 branches imply 256 and 64 devices respectively only if the validated Figure 7 circuit is retained.
- Do not freeze branch resistor/capacitor values or layout until the exact branch is audited and simulated.

## 3. Decoder tree: one-hot selection is not break-before-make

The SN74AHCT138 has active-low outputs. A 9-device hierarchical tree can decode six address bits, but a combinational decoder does **not** guarantee break-before-make while address bits change. Different GPIO transition times and decoder propagation delays can momentarily produce an unintended output state.

Required design changes before release:
1. Provide a hardware global-disable state that forces every branch to its deselected condition during address changes and reset.
2. Ensure the global disable has a passive safe default while the ESP32 is unpowered or resetting.
3. Firmware sequence must be: disable tree → update all address bits → wait for worst-case propagation margin → enable tree → select/read → disable before next address.
4. Verify the exact SN74AHCT138PWR truth table and cascading with the actual pin numbers and active levels.
5. Check output voltage/current against the actual branch-control device input requirements.
6. Verify that a fault, brownout, boot mode, or disconnected ESP32 leaves all antennas deselected.

Do not describe the decoder as inherently break-before-make. The schematic and firmware together must enforce the safe sequence.

## 4. Antenna matching and geometry

The 26 × 26 mm, four-turn, 0.6 mm trace / 0.6 mm spacing coil and approximately 670 nH inductance are **floorplanning estimates**, not final antenna specifications. The simple LC resonance estimate near 205 pF is not a BOM value.

For each of the 64 coils, the design still needs:
- stack-up-specific inductance, AC resistance, Q and self-resonant frequency;
- parasitic capacitance from the selected switch and PCB routing;
- the correct ST AN5276 differential matching topology and EMC filter;
- per-antenna tuning values and documented DNP tuning positions;
- aggregate inactive-branch loading and mutual-coupling analysis;
- final mechanical stack and tag read validation.

ST AN5276 describes a differential antenna interface with an L matching network that includes one series and two parallel capacitors. The final values depend on the actual antenna and reader implementation; do not substitute a single ideal LC value for that network.

## 5. Power path: retained direction, not final design

Retained architecture candidate:
- USB-C VBUS fixed at 5 V; no USB-PD voltage negotiation.
- BQ25792 as the 2S charger / NVDC power-path candidate.
- TPS543620 as the downstream 5 V buck candidate from SYS.
- A separate 3.3 V regulator sized for ESP32-S3 Wi-Fi bursts, NFC, SD, decoders and other loads.
- Protected 2S pack with balancing, temperature sensing, fuse and suitable continuous-current capability.

Corrections and open work:
- BQ25792 SYS is not a fixed 5 V rail. The downstream buck must tolerate the full programmed SYS operating range and transients.
- TUSB320 detects Type-C current advertisement; it does not negotiate voltage and does not by itself solve USB-A-to-C legacy current detection.
- A 5 V / 3 A source cannot guarantee a 20 W board load. Battery supplement and/or a controlled LED brightness budget is required.
- The 2.2 µH XEL5050-222MEC study part is not approved; its published inductance-drop current is below the prior calculated peak estimate.
- TPS62162 must not be used as a casual 1 A rail assumption. Recalculate the actual 3.3 V peak/RMS load and thermal conditions, then select a regulator with margin.
- Final charger settings, input-current limiting, pack/BMS, fuse, connector, buck inductor, compensation, 3.3 V regulator, TVS/ESD, copper and thermal design are not frozen.

## 6. Status labels to use in all project documents

- **Datasheet-verified:** exact manufacturer document and package/revision support the statement.
- **Calculated:** arithmetic/model result with assumptions shown; not a physical measurement.
- **Assumed / candidate:** design direction only; not approved for fabrication.
- **Physical-test-required:** cannot be signed off without the finished board, final pieces/tags, and measurement.

## 7. Mandatory release gates

Do not mark the design fabrication-ready until all are complete:
1. Figure-level AN6121 branch schematic audit and pin-by-pin netlist.
2. ST25R3916B-AQET support circuit audited against DS13541 Rev. 11 and ST reference design.
3. Crystal selection and load network checked against AN6134.
4. 64-coil antenna and matching design reviewed using the final stack-up and parasitics.
5. Decoder global-disable and break-before-make hardware/firmware sequence proven.
6. Complete power budget, charger configuration, inductor selection, regulator stability and thermal analysis.
7. Full KiCad ERC/DRC, exact footprints, pin mapping, connector checks and independent schematic review.
8. Gerber/BOM/assembly audit for the **single main PCB**.

Even after these desk checks, NFC read range, cross-reads, RF emissions, power transients and thermal performance require first-article physical validation. No claim of guaranteed operation is appropriate before those tests.

## Primary manufacturer references

- ST25R3916B DS13541 Rev. 11.0: https://www.st.com/resource/en/datasheet/st25r3916b.pdf
- ST AN6121 Rev. 2: https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf
- ST AN5276: https://www.st.com/resource/en/application_note/an5276-antenna-design-for-st25r391616b-st25r391717b-st25r3918-st25r3919b-and-st25r392020b-devices-stmicroelectronics.pdf
- ST AN6134: https://www.st.com/resource/en/application_note/an6134-guidelines-for-crystal-oscillator-design-on-st25-nfc-readers-stmicroelectronics.pdf
- TI SN74AHCT138: https://www.ti.com/lit/ds/symlink/sn74ahct138.pdf
- TI BQ25792: https://www.ti.com/lit/ds/symlink/bq25792.pdf
- TI TPS543620: https://www.ti.com/lit/ds/symlink/tps543620.pdf
- TI TUSB320: https://www.ti.com/lit/ds/symlink/tusb320.pdf
- Espressif ESP32-S3 hardware design guidelines: https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/

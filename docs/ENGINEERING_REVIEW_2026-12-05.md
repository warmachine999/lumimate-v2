# LumiMate V2 — Engineering Review Checkpoint (2026-12-05)

**Status: research and first-pass calculations consolidated; NOT a fabrication release.**  
**Prototype constraint:** one complete V2 PCB only. No separate one-coil or eight-coil PCB is assumed.  
**Fixed owner requirements:** 5 V USB-C input only (no USB-PD voltage negotiation), automatic rechargeable-battery backup, one 8×8 board with 36 mm square pitch, and selectable solder-jumper options where they safely reduce first-board risk.

## 1. Decisions retained

| Area | Current direction | Confidence / release status |
|---|---|---|
| Main MCU | ESP32-S3-WROOM-1-N16R8 | Selected module candidate; pin/keepout review still required |
| PCB | One 6-layer custom PCB, 1 oz copper study | Preferred manufacturing direction; exact PCBWay stack-up not frozen |
| USB input | USB-C VBUS fixed at 5 V | Fixed requirement |
| Battery | Protected 2S Li-ion pack, 7.4 V nominal / 8.4 V full | Architecture direction; exact pack/BMS/NTC not selected |
| Charger / power path | TI BQ25792 | Leading candidate; configuration and thermal review required |
| Main 5 V rail | TI TPS543620 from BQ25792 SYS | Leading candidate for 5 V / 4 A target; inductor and power stage not frozen |
| Type-C current detection | TI TUSB320LAI in sink mode | Leading candidate; firmware must translate detected current mode into BQ25792 IINDPM settings |
| 3.3 V rail | TI TPS62162 1 A candidate | Preliminary; verify total peak and thermal budget |
| NFC reader | ST25R3916B-AQET | Selected reader candidate |
| NFC array | One reader + 64 individually switched differential coils | Cost-first candidate; 64-channel RF network not proven |
| NFC switch reference | ST AN6121 Rev. 2 Figure 7 | Reference topology; do not freeze copied R/C values without the final coil model |
| Address logic | 9 × SN74AHCT138PWR | Candidate; TTL-compatible inputs at 5 V and active-low outputs; verify complete schematic truth table |
| RF gate rail | ST8R00WPUR, 6–12 V output | Dedicated switch-gate rail only, never the main system supply |
| RGB lighting | 64 × WS2812B-MINI-V6 | Candidate; firmware brightness/current limiting required |
| Piece tags | NXP NTAG213 inlays | Tag family selected; exact inlay size and mechanical stack remain open |

## 2. USB-C and battery power review

### Intended power path

USB-C 5 V → input protection/current detection → BQ25792 power-path charger → SYS rail → TPS543620 5 V buck → LEDs and 5 V loads.

Protected 2S battery → BQ25792 BAT connection. The charger prioritizes the adapter, charges from remaining input power, and can supplement the system from the battery when input power is insufficient. USB removal should transfer the system to battery without resetting the ESP32, but that behavior must be verified with load transients on the finished design.

**Important BQ25792 detail:** SYS is not a fixed 5 V output. In 2S use it is normally near the battery voltage when the battery is above VSYSMIN; with charging disabled the datasheet describes a typical offset above battery voltage. Below VSYSMIN, the IC regulates SYS around the programmed minimum-system level plus its specified offset. The downstream buck must be checked across the complete SYS range.

### Load arithmetic

- LED full-white theoretical maximum: 64 × 3 × 12 mA = **2.304 A at 5 V**, or **11.52 W**.
- Preliminary 3.3 V logic allowance: 1.0 A output. At 90% assumed conversion efficiency, this is about 0.733 A drawn from 5 V.
- Additional NFC, decoder, buffer and small-load allowance: 0.050 A at 5 V.
- Preliminary subtotal: **3.087 A at 5 V**.
- With 25% margin: **3.859 A**.
- Therefore the preliminary 5 V rail target remains **4.0 A continuous (20 W)**.

A 5 V / 3 A USB source supplies at most 15 W before conversion losses. It cannot guarantee the 20 W rail target by itself. The battery must supplement at high loads, or firmware must reduce LED brightness and other loads to stay within the detected input budget.

At 20 W output and an assumed 90% buck efficiency, the SYS-side power is about 22.22 W. At 6.0 V SYS this is about 3.70 A; applying 25% margin gives about 4.63 A. This supports a preliminary target of at least 5 A continuous battery-path capability, with a 6 A-class BMS/interconnect as the next design target. The actual cells, pack, fuse, connector, and wiring must be checked together.

### Main buck inductor warning

The earlier 2.2 µH Coilcraft XEL5050-222MEC study candidate has a published 10% inductance-drop current of 4.3 A, below the calculated 4.61 A peak estimate. It is **not approved** as the final inductor. Choose a part with adequate saturation margin above worst-case peak current and adequate RMS/thermal rating, then recalculate using the final regulator frequency, input range, current limit, and load.

### USB-C current rules

- TUSB320LAI detects Type-C default / 1.5 A / 3 A current advertisement; it does not negotiate a higher voltage.
- Firmware must set BQ25792 input-current limits conservatively from the detected mode.
- Do not assume every laptop port or cable supports 3 A.
- If USB-A-to-C compatibility is required, Type-C CC detection alone is insufficient; implement the BQ25792 legacy D+/D− detection path or use a conservative fallback limit.
- USB VBUS protection, connector rating, fuse, reverse-current behavior, and thermal design remain open.

## 3. NFC 64-coil review

### One-reader candidate

ST AN6121 Rev. 2 demonstrates a six-antenna proof of concept and states that the approach can scale up to 84 antennas depending on antenna dimensions. That makes 64 a plausible design target, **not a guaranteed 64-coil implementation**. ST also requires individual antenna tuning and warns that the boosted gate-control/cascade supply loads the RFO ports and causes losses.

Current branch count for the one-reader candidate:

- 1 × ST25R3916B-AQET.
- 64 × AN6121-style branches.
- 256 × DMN10H700S (four per branch).
- 64 × IRLML2030TRPbF (one per branch).
- 9 × SN74AHCT138PWR (one root + eight row decoders).
- 64 individual antenna matching networks.
- 64 × 47 kΩ fail-safe SW+ pull-up positions as a provisional starting value.
- 128 reference capacitor positions and 128 reference resistor positions across the branches; final population/value must follow the actual RF model.
- One ST8R00WPUR gate-rail converter candidate.

ST support guidance confirms **SW+ LOW selects** the antenna: Q4/Q2/Q3 are off, Q1/Q5 are on, and the RFO signal reaches the selected coil. SW+ HIGH deselects and grounds/suppresses the unused coil. The AHCT138 selected output is active-low, so the logic polarity is compatible in principle. The final schematic must still prove the transistor pin connections, reset default, and break-before-make behavior.

### Antenna geometry study

- Cell pitch: 36 mm.
- Leading coil envelope: 26 × 26 mm.
- Candidate spiral: 4 turns, 0.6 mm trace, 0.6 mm spacing, 35 µm copper.
- Square-loop estimate: approximately 670 nH.
- Ideal isolated LC resonance reference: approximately 205 pF at 13.56 MHz. This is **not** the final matching capacitor value.
- The 26 mm envelope leaves 5 mm per cell edge and a 10 mm gap between neighboring coil envelopes.
- The idealized mutual-coupling model estimates about 1.68% coupling for nearest-neighbor coplanar reader loops. This is a geometry-only model; it excludes PCB stack-up, switch network, ground islands, tag inlay, enclosure, and real material effects.

The 26 mm coil is a floorplanning candidate, not a proven read-range solution. The complete 64-branch network, shared differential bus, switch parasitics, Q, coupling, tag response, and metal/material stack still require RF model review.

### Alternative if the shared RF bus fails

Keep the one-reader / 64-branch design as the cost-first option. If extracted parasitics or matching show it cannot meet requirements, the fallback study is eleven local six-antenna reader banks (66 available channels, two spare). That alternative stays on the same single PCB but increases reader count, crystals, support circuits, cost, board area, and RF coexistence complexity. It is not selected unless the one-reader design fails its analysis gate.

## 4. Decoder tree and safe default

- Use 9 × SN74AHCT138PWR, not HC138.
- Three address bits select one of eight row decoders; three shared bits select one of eight coils within that row.
- Root active-high G1 is the global enable. Hold it LOW with an external pull-down during reset.
- Change address bits while globally disabled; enable only after the address is stable.
- With the tree disabled, child outputs should remain HIGH, leaving SW+ high and all coils deselected/suppressed.
- Provisional 47 kΩ pull-ups on SW+ keep branch control defined if decoder outputs are high impedance.
- Confirm the exact cascade truth table and all output states in the KiCad schematic before routing.

## 5. Solder-jumper / alternate-component policy

Because V2 is the only planned PCB fabrication, include controlled options where the engineering model identifies a real uncertainty:

- A–COM–B solder jumpers for mutually exclusive signal or component paths.
- 0 Ω resistor options for alternative routes.
- DNP component pads for documented antenna tuning alternatives.
- Test points for rails, reset, decoder addresses, global disable, SPI, and safe RF measurement points.
- A written assembly table stating the default population and every alternate.

Never use jumpers to join two live power sources, bypass protection, connect two antenna coils together, or select between RF networks without modelling the pad/jumper parasitics. Never populate both mutually exclusive options.

## 6. Remaining blockers — do not order the PCB yet

1. Finalize the exact 2S battery pack, BMS, balancing, NTC, fuse, connector, and cell current limits.
2. Complete BQ25792 register/configuration plan: cell count, VSYSMIN, charge voltage/current, IINDPM, VINDPM, thermal settings, and fault handling.
3. Complete TPS543620 design across minimum/maximum SYS: inductor with adequate saturation margin, input/output capacitors after derating, current limit, ripple, startup, loop stability, and thermal rise.
4. Complete USB-C connector, CC routing, VBUS TVS, USB data ESD, fuse, and legacy-source policy.
5. Extract the actual antenna geometry using the confirmed PCBWay stack-up and model all 64 branch/bus parasitics.
6. Verify AN6121 gate-drive rail loading, ST8R00 startup/UVLO, and safe NFC disable when the 5 V rail is out of range.
7. Confirm antenna Q and matching with ST's antenna workflow; verify the 27.12 MHz crystal load and negative-resistance margin on the actual reader layout.
8. Verify the 9-decoder tree electrically, including boot/reset, output polarity, and break-before-make timing.
9. Confirm exact footprints, package pin numbering, assembly clearances, copper current paths, and thermal performance.
10. Complete ERC, DRC, independent schematic review, Gerber inspection, BOM review, and enclosure fit review.

## 7. Primary references

- ST AN6121 Rev. 2: https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf
- ST AN5276: https://www.st.com/resource/en/application_note/dm00591454-antenna-design-for-st25r3916-stmicroelectronics.pdf
- ST AN5240: https://www.st.com/resource/en/application_note/an5240-layout-recommendations-for-the-design-of-boards-with-the-st25r391616b-1717b-18-19b-and-2020b-devices-stmicroelectronics.pdf
- ST AN6134: https://www.st.com/resource/en/application_note/an6134-guidelines-for-crystal-oscillator-design-on-st25-nfc-readers-stmicroelectronics.pdf
- TI BQ25792 datasheet: https://www.ti.com/lit/ds/symlink/bq25792.pdf
- TI TPS543620 datasheet: https://www.ti.com/lit/ds/symlink/tps543620.pdf
- TI TUSB320LAI: https://www.ti.com/product/TUSB320LAI
- TI SN74AHCT138: https://www.ti.com/product/SN74AHCT138
- ST ST8R00: https://www.st.com/en/power-management/st8r00.html
- ST25R3916B: https://www.st.com/en/nfc/st25r3916b.html

**Release statement:** The architecture and first-pass arithmetic are now consolidated and stale 9 V / USB-PD / HC138 references have been corrected in the design documents. The design is not yet ready for schematic freeze or PCBWay fabrication because the full RF network, battery/power-stage details, and independent schematic checks remain open.

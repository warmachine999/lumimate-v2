# LumiMate V2 — Pre-fabrication Engineering Calculations

**Status:** Preliminary calculation checkpoint. Not a fabrication release.  
**Prototype constraint:** One V2 PCB is planned. No separate one-coil or eight-coil PCB is assumed.  
**Rule:** Every numeric result below identifies its assumptions. Estimated values are not measured RF performance.

## 1. Fixed system geometry

| Parameter | Value | Basis |
|---|---:|---|
| Board grid | 8 × 8 | Project requirement |
| Number of squares / reader coils | 64 | 8 × 8 |
| Square pitch | 36 mm | Project mechanical target |
| Active playing-area width | 288 mm | 8 × 36 mm |
| Active playing-area area | 82,944 mm² | 288 × 288 |
| Preferred provisional coil outer envelope | 26 × 26 mm | Layout study; not frozen |
| Clearance between adjacent 26 mm coil envelopes | 10 mm | 36 − 26 |
| Coil-envelope margin to each square-cell edge | 5 mm | (36 − 26) / 2 |

The 288 mm value is the active grid, not the final PCB outline. Connectors, edge margins, mounting holes, and enclosure clearances are additional.

## 2. NFC antenna first-pass calculation

### 2.1 Manufacturer formula

ST AN2972 Rev. 10 gives the square-loop estimate:

\[
L_{ant}=K_1\mu_0N^2\frac{d}{1+K_2p}
\]

For a square spiral:
- \(K_1=2.34\)
- \(K_2=2.75\)
- \(d=(d_{out}+d_{in})/2\)
- \(p=(d_{out}-d_{in})/(d_{out}+d_{in})\)
- \(\mu_0=4\pi\times10^{-7}\ H/m\)
- \(N\) is the number of complete turns.

This is a first-pass self-inductance estimate. It does not replace the ST antenna-design tool or a measured impedance model. Trace width, spacing, copper thickness, substrate, parasitic capacitance, nearby copper, and the assembled mechanical environment must still be included.

### 2.2 Provisional geometry

For a 32 mm outer dimension and an 18 mm inner opening:

\[
d=(32+18)/2=25\ mm=0.025\ m
\]

\[
p=(32-18)/(32+18)=0.28
\]

For four turns:

\[
L_{ant}=2.34(4\pi\times10^{-7})(4^2)
\frac{0.025}{1+2.75(0.28)}
\approx 665\ nH
\]

The ideal isolated LC capacitance that would resonate this estimated inductance at 13.56 MHz is:

\[
C=\frac{1}{(2\pi f)^2L}
\approx 207\ pF
\]

**Important:** 207 pF is an idealized resonance reference, not the final LumiMate matching capacitor value. The ST25R3916B differential network includes EMC filtering, matching, receive-path capacitive division, and Q adjustment. Final values must be calculated from the measured/estimated complex antenna impedance with ST's matching workflow.

### 2.3 Turn-count sensitivity at the same 32 mm / 18 mm geometry

| Turns | Estimated self-inductance | Ideal isolated LC capacitance at 13.56 MHz |
|---:|---:|---:|
| 3 | 374 nH | 368.5 pF |
| 4 | 665 nH | 207.3 pF |
| 5 | 1,038 nH | 132.7 pF |

Four turns is a reasonable geometry candidate for the next detailed antenna model, not a frozen design choice. Its 665 nH first-pass estimate lies inside ST AN5276's stated 200–1500 nH target range for NFC reader loop antennas. The final turn count depends on achievable trace width/spacing, measured Q, resistance, self-resonant frequency, and the reader's required matching target. ST AN5276 also requires the undamped antenna Q to be high enough that it can be reduced with a damping resistor; for NFC-A at 106 kbit/s, it derives a maximum system Q of 41.

### 2.3.1 Trace geometry and DC-resistance sanity check

A practical geometry candidate that fits the 32 mm envelope is:
- 4 turns;
- 0.8 mm copper trace width;
- 1.2 mm spacing between turns;
- 35 µm (1 oz) copper;
- approximately 32.0 mm outer edge and 18.4 mm inner opening.

The radial winding width is:

\[
4(0.8)+3(1.2)=6.8\ mm
\]

So the inner opening is approximately:

\[
32-2(6.8)=18.4\ mm
\]

Using the ST square-loop estimate with 32.0 mm outer and 18.4 mm inner dimensions gives approximately **681 nH**. The ideal isolated LC resonance reference is approximately **202 pF** at 13.56 MHz.

Using an approximate 0.403 m copper path length, copper resistivity \(1.724\times10^{-8}\ \Omega m\), 0.8 mm width, and 35 µm thickness:

\[
R_{DC}=\rho\frac{l}{wt}\approx0.248\ \Omega
\]

The corresponding DC-only idealized Q ratio is about 234 at 13.56 MHz. **This is not the real RF Q.** Skin effect, proximity effect, feed length, vias, switch parasitics, dielectric loss, and nearby copper increase loss and change the antenna model. The DC estimate is only a geometry sanity check; AN5276's measured antenna equivalent-circuit method is still required.

### 2.3.2 Preferred layout candidate: 26 mm coil envelope

The 32 mm coil option leaves only a 2 mm border inside each 36 mm cell. That is too tight for the five-MOSFET antenna branch and its passives. A smaller coil envelope gives the branch electronics a realistic placement corridor.

Candidate geometry:
- Outer antenna size: 26 × 26 mm.
- Four turns.
- Trace width: 0.6 mm.
- Turn spacing: 0.6 mm.
- Copper: 35 µm (1 oz).
- Winding radial width: \(4(0.6)+3(0.6)=4.2\ mm\).
- Inner opening: \(26-2(4.2)=17.6\ mm\).
- Cell border around coil: 5 mm per side.
- Gap between neighboring coil envelopes: 10 mm.

The square-loop estimate gives:

\[
L_{ant}\approx670\ nH
\]

\[
C_{ideal}\approx205\ pF\quad\text{at }13.56\ MHz
\]

The approximate four-turn copper path is 0.349 m. With 0.6 mm width and 35 µm copper, the estimated DC resistance is approximately 0.286 Ω. The DC-only Q ratio is approximately 199; actual RF Q will be lower and must be measured/modelled as described in AN5276.

**Why this is the leading layout candidate:** the 5 mm border can hold a compact row of the five SOT-23 branch MOSFETs and their passives along one side of each square, while the 26 mm loop can be paired with a nominal 20 mm tag-coil study case. The actual tag inlay size has not been selected. This is a geometric packing result, not proof of RF read range. The exact branch placement, coil-to-tag coupling, neighboring coil coupling, and field uniformity still need simulation and first-article verification.

The 32 mm / 18.4 mm / 0.8 mm-trace geometry remains an alternate with approximately 681 nH, but its 2 mm cell border makes the switch-component placement much less practical. It is not the preferred layout direction unless the switch network is moved to a different region/layer and RF impact is proven.

### 2.4 Required antenna model inputs still open

- Exact PCB stack-up, substrate thickness and dielectric constant.
- Copper thickness for the antenna layer.
- Trace width and turn-to-turn spacing.
- Whether antenna is on the top layer only and exact feed geometry.
- Coil DC resistance and AC loss at 13.56 MHz.
- Self-resonant frequency and equivalent stray capacitance.
- Nearby tag dimensions, piece materials, board cover thickness, and coil-to-tag spacing.
- Actual antenna impedance at 13.56 MHz and target Q.

Layout note: ST AN2972 gives a strict no-plane-above/below/surrounding rule for its dynamic-tag antenna use case. For LumiMate's reader coils, the directly applicable ST AN5276 says to place the magnetic loop far from electronics and large ground planes that harm the RF field; ST AN6121's six-antenna prototype also uses a double-sided board with grounded copper islands. Do not blindly apply the tag-antenna rule as an absolute reader-coil rule. Instead, model the exact 64-coil stack-up, nearby copper, switch components, and ground islands using AN5276/AN5240 guidance. Antenna keepouts and routing corridors must be decided from that analysis before PCB release.

## 2.5 Reader crystal candidate check

Leading candidate: **Abracon ABM10W-27.1200MHZ-8-D1X-T3**.

| Parameter | Candidate value | ST AN6134 recommendation | Result |
|---|---:|---:|---|
| Frequency | 27.12 MHz | 27.12 MHz | Match |
| Load capacitance | 8 pF | 4–10 pF (8 pF typical) | Match |
| ESR | 50 Ω max | 100 Ω max | Within limit |
| Initial frequency tolerance | ±10 ppm | ±50 ppm preference range | Better than limit |
| Temperature stability | ±20 ppm | ±20 ppm | At limit |
| Operating temperature | −40 to +85 °C | Reader operating range must be considered | Candidate range; board thermal limit still matters |

AN6134 requires negative resistance of at least five times the crystal's maximum ESR. For a 50 Ω maximum ESR, the oscillator should demonstrate at least:

\[
|R_{neg}| \ge 5\times50\Omega=250\Omega
\]

This is a circuit-level verification, not something that can be proven from the crystal datasheet alone.

The external load capacitors are **not assigned yet**. ST AN6134 gives:

\[
C_L=\frac{C_{L1}C_{L2}}{C_{L1}+C_{L2}}+C_S+C_{IC}
\]

The ST25R3916B datasheet does not provide a clearly stated XTI/XTO input capacitance in the material reviewed, and the actual PCB stray capacitance is not known until layout. Therefore, do not blindly populate two 10 pF capacitors. Calculate the pair from the actual parasitic estimate and verify oscillator start-up/stability. Place the crystal very close to XTI/XTO, use short symmetric routes, and keep high-speed/LED switching signals away.

## 2.5.1 Antenna Q first-pass sanity check

At 13.56 MHz, the 26 mm / 17.6 mm / four-turn geometry has:

\[
\omega L=2\pi(13.56\ MHz)(670\ nH)\approx57.1\ \Omega
\]

Using the approximate DC coil resistance of 0.286 Ω and two DMN10H700S RFO switches at 0.9 Ω each gives a simplified lower-bound series resistance:

\[
R_{series,DC\ model}=0.286+2(0.9)=2.086\ \Omega
\]

The corresponding simplified Q upper bound is:

\[
Q_{upper}\approx\frac{57.1}{2.086}=27.4
\]

This is only a first-pass upper bound: RF copper loss, proximity effect, FET RF resistance, feed traces, and other parasitics increase the effective resistance and reduce Q. The exact Q must be extracted using ST AN5276's antenna equivalent-circuit method.

For a **project target Q of 20** (below the ST AN5276 maximum Q of 41 for NFC-A at 106 kbit/s), the equivalent target parallel resistance is:

\[
R_T=Q\omega L=20(57.1)=1.142\ k\Omega
\]

If the raw antenna-plus-switch Q were 27.4, the equivalent parallel resistance would be about1.564 kΩ. The damping resistor required to reduce it to Q20 would be approximately4.24 kΩ. If raw Q were25, the estimate would be5.71 kΩ; if raw Q were22, it would be12.57 kΩ.

ST AN5276's worked example also has an apparent internal inconsistency: its equation substitutes Q = 8 and obtains about 820 Ω, while nearby prose says the result adjusts Q to 20. Do not copy that example resistor value; use the explicit formula with the actual extracted antenna model and selected target Q.

This wide range proves that **the Q-damping resistor cannot be frozen from the current geometry estimate**. If the actual undamped Q is already below20, a resistor cannot increase it; the antenna/switch loss must be improved or the target Q lowered. The final RQ and matching network must come from the measured/extracted antenna model in ST's matching tool.

## 2.6 Crystal load-capacitor first-pass calculation

Leading crystal candidate: **Abracon ABM10W-27.1200MHZ-8-D1X-T3**:
- 27.12 MHz.
- 8 pF nominal load capacitance.
- 50 Ω maximum ESR for the 20–29.999 MHz band at CL 6/7/8 pF.
- ±10 ppm initial tolerance.
- ±20 ppm temperature stability.
- 10–100 µW drive-level range.
- −40 to +85 °C operating range.

This meets ST AN6134's recommendation limits (27.12 MHz, CL 4–10 pF, ESR ≤100 Ω, temperature stability ±20 ppm, and the recommended frequency tolerance).

For equal load capacitors:

\[
C_L=\frac{C_1C_2}{C_1+C_2}+C_S+C_{IC}
\]

With \(C_1=C_2=C\):

\[
C=2(C_L-C_S-C_{IC})
\]

An ST25R3916-family design discussion uses approximately \(C_{IC}=4\ pF\) and a low PCB stray estimate \(C_S=2\ pF\). Using those as provisional assumptions:

\[
C=2(8-2-4)=4\ pF
\]

Leading initial load-capacitor candidate: **2 × Murata GRM1555C1H4R0BA01D**, 4 pF ±0.1 pF, 50 V, C0G, 0402.

This is not yet final because AN6134 says PCB stray capacitance can vary from about 1 to 5 pF, and the exact assembled layout determines \(C_S\). With \(C_{IC}=4\ pF\), a 4 pF pair gives CL from approximately 7 to 11 pF across that stray range. The oscillator must therefore be laid out with very short symmetric XTI/XTO routes and optional rework/tuning capability. Do not substitute 10 pF capacitors blindly: with \(C_S=2\ pF\) and \(C_{IC}=4\ pF\), two 10 pF capacitors would give an effective load of 11 pF, not 8 pF.

For this crystal's 50 Ω maximum ESR, AN6134's 5× negative-resistance margin means the final oscillator should demonstrate:

\[
|R_{neg}|\ge250\ \Omega
\]

The margin must be verified on the actual reader layout. Also verify crystal drive level stays within 10–100 µW.

## 3. NFC reader and selector arithmetic

| Item | Calculation | Result |
|---|---|---:|
| Reader IC | One ST25R3916B-AQET | 1 |
| Antenna branches | 8 × 8 | 64 |
| RFO switch MOSFETs | 4 per branch × 64 | 256 DMN10H700S |
| Branch control MOSFETs | 1 per branch × 64 | 64 IRLML2030TRPbF |
| Total branch MOSFETs | 5 × 64 | 320 |
| Decoder tree | 1 root + 8 child decoders | 9 SN74AHCT138 |
| Address bits | 3 bank bits + 3 local bits | 6 GPIOs |
| Branch R1 reference positions | 1 per branch | 64 |
| Branch R2 reference positions | 1 per branch | 64 |
| SW+ fail-safe pull-ups | 1 per branch | 64 × 47 kΩ starting value |
| Branch C1/C4 reference positions | 2 per branch | 128 |

The 620 kΩ, 8.2 kΩ, and 180 pF values are copied from the ST AN6121 reference branch for topology accounting only. They are not approved as final values for the LumiMate coil.

The SN74AHCT138 has active-low selected outputs. In the AN6121 branch, the control MOSFET Q4 pulls the RFO switch gates low when its control input is high; when Q4 is off, the C+ rail can raise the RFO switch gates. This suggests an active-low branch select is compatible with the HC138 output, but the exact transistor pin-level net and safe default state must be proven in the final schematic.

A hierarchical decoder must be wired so the root output enables exactly one child decoder, and that child enables exactly one branch. Use the root decoder's active-high G1 input as the global disable: pull it low at reset, change address bits while disabled, then enable it. Each child uses one active-low enable from the root and its other active-low enable tied low; child G1 is tied high. Use a 47 kΩ pull-up from each SW+ / Q4 gate node to 5 V as a starting value, so an unpowered/high-impedance decoder cannot leave Q4 floating. The selected low output then turns Q4 off; the unselected high outputs turn Q4 on and pull the RF switch gates low. Verify this polarity against the actual AN6121 transistor pin wiring before routing.

## 4. ST scalability evidence and remaining RF proof

ST AN6121 Rev. 2:
- demonstrates a six-antenna hardware proof of concept;
- states in its conclusion that the approach can drive up to 84 antennas depending on antenna dimensions;
- specifically identifies game boards and sorting/sorting-table applications;
- requires each antenna to be individually tuned and unused antennas to be isolated/suppressed;
- warns that the boosted gate-control/cascade supply loads the reader RFO ports and causes losses.

Therefore, 64 is within ST's stated architecture range. This does **not** certify LumiMate's exact 64-coil layout. The 32 mm / 18 mm geometry, all 64 branches, coil-to-coil coupling, switch parasitics, boost rail, matching, and PCB routing still need full verification.

## 5. LED arithmetic

For 64 WS2812B-MINI-V6 LEDs at the manufacturer-listed 12 mA per color channel:

\[
I_{LED,max}=64\times3\times12mA=2.304A
\]

\[
P_{LED,max}=5V\times2.304A=11.52W
\]

This is the theoretical full-white channel maximum before MCU, NFC, storage, regulator losses, and wiring losses. It is not a recommended everyday brightness level. Firmware current/brightness limiting is required unless the entire 5 V distribution and input source are designed for the full load.

Illustrative single-cell battery input requirement for the LED load alone, assuming 90% conversion efficiency:

- At 3.7 V battery voltage: \(11.52/(3.7\times0.90)\approx3.46A\).
- At 3.0 V battery voltage: \(11.52/(3.0\times0.90)\approx4.27A\).

These are calculations, not a selected battery or regulator design. They show why the battery, protection, connector, copper, thermal, and charging architecture must be selected together.

## 5.1 Preliminary power-tree calculation

### Load budget

| Load | Design basis | 5 V input contribution |
|---|---|---:|
| 64 RGB LEDs | 2.304 A at full-white maximum | 2.304 A |
| 3.3 V logic rail | 1.0 A output, 90% assumed conversion efficiency | 0.733 A |
| NFC reader, AHCT decoders, LED buffer, RF gate boost and small-load allowance | Preliminary allowance | 0.050 A |
| **Calculated subtotal** | | **3.087 A** |
| **25% design margin** | 3.087 × 1.25 | **3.859 A** |

**Preliminary 5 V rail target: 4.0 A continuous.** This is a design target, not a claim that the PCB copper or connector is already sized for it.

At 4.0 A, the 5 V rail delivers 20 W. The fixed input is 5 V USB-C only. A 5 V / 3 A source provides at most 15 W before conversion losses; the 2S battery must supplement the system whenever load exceeds the detected USB source capability. Full-white LEDs plus logic cannot be promised from USB alone.

### Candidate USB-C power path

- USB-C Type-C current detector candidate: **TI TUSB320LAI**, sink mode; it detects default, 1.5 A and 3 A Type-C source current advertisements without requesting a higher voltage.
- 5 V system buck candidate: **TI TPS543620RPYR**, 4–18 V input, 6 A synchronous buck, fed from the BQ25792 2S SYS rail.
- 3.3 V logic buck candidate: **TI TPS62162DSGR**, 1 A synchronous buck, 5 V input to 3.3 V output.
- 12 V RF gate-control boost candidate: **ST8R00WPUR**, fed from the 5 V rail.

These are promising candidates, not yet released BOM items. The final schematic must include the manufacturer's complete input/output capacitor, bootstrap, feedback, enable, power-good, thermal-pad, and protection requirements.

### 5 V buck first-pass values

For the TPS543620 at 8.4 V maximum 2S SYS input, 5 V output, 4.1 A design load, 1 MHz switching, and a 30% inductor-ripple target:

\[
L=\frac{V_{IN}-V_{OUT}}{I_{OUT}K_{IND}}\times
\frac{V_{OUT}}{V_{IN}f_{SW}}
\approx1.64\ \mu H
\]

The TI 5 V application table recommends 2.2 µH for its 6 A design at 1 MHz. With 2.2 µH:

\[
\Delta I_L\approx0.92\ A_{p-p}
\]

\[
I_{L,peak}\approx4.1+1.01/2=4.61\ A
\]

A study candidate is **Coilcraft XEL5050-222MEC**, 2.2 µH. Its published 10% inductance-drop current is 4.3 A, which is below the calculated 4.61 A peak; therefore it is **not approved as the final inductor** for this load point. Its higher 20% drop current does not remove the need for margin. Select a 2.2 µH part whose saturation curve remains acceptable above the worst-case peak current and whose RMS/thermal rating is adequate at the actual PCB ambient. Recalculate if switching frequency, input range, output current, or ripple target changes.

For a full LED load step of 2.304 A and a 3% 5 V droop allowance (150 mV), TI's transient-capacitance equation gives approximately 24.4 µF minimum. Its load-step-down equation gives approximately 6.4 µF, and its example loop-stability estimate gives approximately 14.1 µF. The load-step-up calculation is the governing one. Use **at least 100 µF effective output capacitance as a preliminary target**, plus distributed local capacitance near LED groups; select actual capacitors only after DC-bias derating, ripple-current, ESR, startup, and loop-stability checks.

### 3.3 V rail

Espressif recommends at least a 500 mA-capable 3.3 V supply for ESP32-S3. The module datasheet lists Wi-Fi transmit peak current up to 355 mA under its specified test conditions. A 1 A 3.3 V buck therefore provides useful headroom for the ESP32-S3, MicroSD, and low-voltage support logic. The ST25R3916B and AHCT decoder tree are planned on 5 V, so they are not included in the 3.3 V current budget.

### Battery status

The USB-C PD path above does not solve battery charging. Battery chemistry, cell count, capacity, desired runtime, charge time, and whether the board must operate while charging are not specified in the current project baseline. Do not choose a charger, battery pack, or battery protection circuit until those requirements are settled. The one-board architecture can reserve a protected battery-input/power-path block, but it must not be treated as a completed design yet.

## 5.1.1 RF gate-control boost calculation

The ST8R00WPUR is powered from the 5 V rail and produces the high-voltage C+ rail used by the AN6121 antenna switches. The device input range is 4–6 V and output range is 6–12 V. ST's AN2627 reference circuit uses a 4.7 µH inductor and 10 µF ceramic input/output capacitors; it recommends an inductor capable of at least 3.5 A. The datasheet output-current limit is 0.5 A at 12 V (1 A is available at 6 V); LumiMate's estimated C+ load is only about 1.25 mA.

### 12 V feedback divider

The ST8R00 feedback reference is nominally 1.22 V, with a 1.195–1.245 V range. For the standard divider:

\[
V_O=V_{FB}\left(1+\frac{R_{TOP}}{R_{BOT}}\right)
\]

Use **82 kΩ top / 10 kΩ bottom**, both 1% as the leading divider candidate:

\[
V_{O,nom}=1.22\left(1+\frac{82}{10}\right)=11.224\ V
\]

Including 1% resistor tolerance and the full VFB range:

\[
V_{O,min}\approx10.80\ V,\qquad V_{O,max}\approx11.66\ V
\]

This keeps the calculated output below the 12 V operating ceiling while providing a gate rail above the 5 V RFO supply. The final switch-FET VGS margin must still be checked at worst-case reader supply and output tolerance.

### Boost output load estimate

Using the AN6121 reference branch values, the unselected branch control path is approximately:

\[
I_{branch}\approx\frac{11.224}{620k+8.2k}=17.9\ \mu A
\]

For 63 unselected branches:

\[
I_{branches}\approx63\times17.9\ \mu A=1.13\ mA
\]

The 82 kΩ / 10 kΩ boost feedback divider adds approximately:

\[
I_{FBdiv}=\frac{11.224}{92k}=122\ \mu A
\]

So the first-pass C+ output load is about **1.25 mA**, excluding switching transients and leakage. ST lists approximately 10 mA typical no-load supply current, so a 20 mA 5 V input allowance is reasonable for this block pending measurement. The existing 50 mA small-load budget covers it.

Leading support candidates:
- Inductor: **Coilcraft XEL5050-472MEC**, 4.7 µH. It has 5.3 A saturation current at 20% inductance drop and 5.9 A RMS at 20 °C rise, above ST's 3.5 A recommendation at the 20% drop point.
- Input and output capacitors: 10 µF X7R ceramic, with at least 10 V rating on the 5 V input and 25 V rating on the 11.2 V output. Confirm effective capacitance under DC bias and ripple/thermal behavior.
- Feedback divider: 82 kΩ / 10 kΩ, 1%, subject to final feedback-current and tolerance review.
- INH must never float. Tie it to VIN for always-on operation, or drive it from a defined logic signal if firmware-controlled shutdown is desired.

### 5.1.2 RFO MOSFET electrical stress and parasitics

The Diodes Incorporated DMN10H700S reference device has:
- 100 V drain-source rating and ±20 V gate-source rating.
- Maximum RDS(on) about 0.9 Ω at the datasheet's 6 V gate test condition.
- Typical gate charge 4.6 nC at 10 V.
- Typical input capacitance 235 pF at VDS = 50 V.
- Typical output capacitance 7 pF at VDS = 50 V.

The two RFO switching MOSFETs in the selected antenna path contribute a first-pass series resistance of about:

\[
R_{path}\approx2\times0.9=1.8\ \Omega
\]

This resistance must be included in the antenna Q and matching model. The actual value at the operating RF voltage and gate drive differs from the datasheet test point.

The 7 pF Coss value is specified at 50 V; it is nonlinear with drain voltage. Do not multiply 7 pF by 256 and assume that is the actual bus capacitance. Extract the complete Figure 7 topology using the transistor SPICE model and calculate the off-state network capacitance seen by RFO, including all 64 branches, the shared bus, and grounding MOSFET states. ST AN6121 explicitly warns that parasitic switch capacitance can create crosstalk and that unused antennas must be grounded/suppressed.

## 5.2 NFC scan-cycle software budget

NFC-A at 106 kbit/s has a raw bit time of:

\[
t_{bit}=1/106000\approx9.434\ \mu s
\]

A 7-byte UID requires two ISO 14443-A cascade levels. A simplified raw exchange estimate for REQA/ATQA plus two anticollision/select levels is approximately 205 transmitted/received bits when byte parity is included, or about 1.93 ms of raw bit time. This simplified count includes one parity bit per transmitted/received byte, but excludes frame start/stop details, frame-delay times, reader command overhead, RF settling, software scheduling, and timeout handling.

Use **5 ms per antenna as a conservative initial firmware timing budget**, not as a guaranteed datasheet timing:

\[
64\times5\ ms=320\ ms
\]

\[
f_{full\ board}=1/0.320\approx3.13\ Hz
\]

| Budget per antenna | Full 64-coil sweep | Approximate full-board update rate |
|---:|---:|---:|
| 3 ms | 192 ms | 5.21 Hz |
| 4 ms | 256 ms | 3.91 Hz |
| 5 ms | 320 ms | 3.13 Hz |

The 5 ms target is a reasonable conservative first software target for a chessboard because piece placement changes do not require video-rate sensing. Firmware should timestamp each square, reject transient reads, and prioritize re-scanning squares that changed. If real tag transactions or empty-square timeouts exceed the budget, the scan rate must be adjusted from measurements.


### Switch-gate transition allowance

The DMN10H700S datasheet lists typical total gate charge of 4.6 nC at 10 V. With the AN6121 reference R1 of 620 kΩ and a C+ rail near 11.2 V, a first-order pull-up current is:

\[
I_{gate}\approx11.2/620k=18.1\\ \mu A
\]

Charging two RFO switch gates (2 × 4.6 nC) through that current takes approximately:

\[
t\approx9.2nC/18.1\\ \mu A=0.51\\ ms
\]

If four MOSFET gates share that slow pull-up path, the estimate doubles to about 1.02 ms. The actual gate network must be read from the final AN6121 branch schematic; this is a conservative timing allowance, not a measured switching time. The 5 ms per-antenna budget leaves room for this gate transition, the approximately 1.93 ms raw 7-byte UID exchange, frame delays, reader command overhead, and timeout handling.

A resonator's amplitude ring-down time constant is approximately \(\tau=Q/(\pi f)\). At 13.56 MHz and the NFC-A 106 kbit/s maximum-Q limit of 41, \(5\tau\approx4.8\ \mu s\). This suggests a few microseconds of RF settling can be a starting point, but switch transient behavior and field recovery must be checked on the complete branch network.

## 5.3 USB-C, programming, and MicroSD connector candidates

| Function | Candidate | Check |
|---|---|---|
| USB-C receptacle | GCT **USB4105-GF-A** | 16-pin USB 2.0 top-mount receptacle; VBUS pins rated 5 A collectively, voltage rating 48 V. The fixed 5 V USB-C input is within the connector's voltage and current rating. |
| USB data ESD | TI **TPD2EUSB30DRTR** | Two low-capacitance channels, 0.7 pF typical, 5.5 V working voltage; use on USB D+ / D− only. Do not use the USBLC6-2 VBUS clamp directly on a 9 V PD VBUS rail. |
| MicroSD socket | Molex **104031-0811** | Push-pull, 8 contacts, 1.42 mm height, card-detect switch; rated 0.5 A. |
| MicroSD signal ESD | TI **TPD4E05U06DQAR** | Four channels, 0.5 pF typical, 5.5 V working voltage; candidate for SPI SCK/MOSI/MISO/CS protection. TI currently lists this exact orderable device as ACTIVE but out of stock, so confirm sourcing or select a second-source equivalent before BOM freeze. |

USB-C D+ and D− duplicate pins must be joined correctly at the receptacle. CC1/CC2 go to the TUSB320LAI; no USB-PD voltage negotiation is used. VBUS pins and ground pins must all be tied as specified by the connector drawing. The USB data ESD part belongs close to the receptacle, with a short ground return. The MicroSD ESD array belongs close to the card socket.

The MicroSD uses SPI mode in the current pin plan, sharing SCK/MOSI/MISO with the ST25R3916B and using a separate CS. Start at 10 MHz or lower because the ST25R3916B SPI interface is specified up to 10 Mbit/s. Confirm that both devices release MISO when deselected and that the ST25R3916B interrupt-status errata workaround is observed.

## 6. Board-size and placement risks

- The leading 26 mm coil envelope leaves a 5 mm border in each 36 mm cell and a 10 mm gap between neighboring coil envelopes.
- The five-SOT-23 switch branch plus passives can be geometrically arranged along a 5 mm cell-edge strip, but exact footprint packing and RF impact still need KiCad review.
- The earlier 32 mm coil envelope leaves only a 2 mm border and is not the preferred layout because it makes branch-component placement impractical.
- Components, planes, and routing beneath/above antenna windows can alter the magnetic field. The design needs an antenna-window placement strategy before the PCB is considered routable.
- A four-layer stack-up is only a candidate. Do not lock it until the all-layer antenna keepouts, internal routing, RF return path, power distribution, and mechanical construction are reviewed together.

## 6.1 Stack-up and board-area check

A 26 mm × 26 mm antenna window occupies:

\[
\frac{26\times26}{36\times36}=0.5216=52.16\%
\]

of each 36 mm × 36 mm cell. The remaining corridor fraction is approximately 47.84%. This supports starting with PCBWay's six-layer 1.6 mm, 1 oz stack-up using the **50% inner-layer residual-copper option** rather than the 70% option, provided the final ground/power fills achieve the required balance. The 50% choice must be confirmed with PCBWay after the actual keepout and copper-fill files are generated.

A 288 mm active grid plus a 20 mm electronics edge zone and 5 mm perimeter margins gives a provisional outline:

\[
W=288+20+2(5)=318\ mm
\]

\[
H=288+2(5)=298\ mm
\]

The 318 × 298 mm outline is within PCBWay's published maximum board dimensions. This is a floorplanning estimate; USB-C insertion clearance, SD-card access, mounting holes, and enclosure geometry may increase the final outline.

## 7. What is not yet mathematically closed

The following cannot be truthfully marked complete from current project information:
1. Final coil inductance, resistance, Q, and self-resonant frequency.
2. Final matching/EMC/receive-divider component values.
3. Exact crystal and load-capacitor selection after AN6134 oscillator margin checks.
4. Full NFC switch loss, parasitic loading, and mutual-coupling model for all 64 positions.
5. Complete USB-C/battery/charger/5 V/3.3 V power budget and thermal calculations.
6. Copper widths, via counts, connector current ratings, and thermal rise.
7. Exact GPIO assignments after module boot-strapping and bus conflicts are checked.
8. MicroSD socket, ESD, and interface timing.
9. PCB stack-up and antenna keepout-compatible placement/routing.

These are explicit open engineering gates, not silently assumed values.

## 8. References

- ST AN6121 Rev. 2 — https://www.st.com/resource/en/application_note/an6121-how-to-implement-an-nfc-coil-multiplexer-for-multiantenna-switching-stmicroelectronics.pdf
- ST AN2972 Rev. 10 — https://www.st.com/resource/en/application_note/an2972-how-to-design-an-antenna-for-dynamic-nfc-tags-stmicroelectronics.pdf
- ST AN5276 Rev. 6 — https://www.st.com/resource/en/application_note/dm00591454-antenna-design-for-st25r3916-stmicroelectronics.pdf
- ST AN5592 Rev. 1 — https://www.st.com/resource/en/application_note/dm00755008-st25r-single-ended-antenna-matching-stmicroelectronics.pdf
- ST25R3916B — https://www.st.com/en/nfc/st25r3916b.html
- Worldsemi WS2812 family — https://www.world-semi.com/web/index.php?classid=302&lanstr=en&topclassid=16


## 5.4 Corrected power architecture — fixed 5 V USB-C

The earlier 9 V / 3 A USB-PD calculations are superseded. The user's fixed requirement is **5 V USB-C only**.

Preferred path:
- 5 V USB-C VBUS → input protection/current detection → **BQ25792** charger/power path.
- Protected 2S battery → BQ25792 BAT/BATP.
- BQ25792 SYS (2S system voltage) → **TPS543620** synchronous buck → regulated 5 V main rail.
- **TUSB320LAI** detects Type-C default, 1.5 A or 3 A current advertisement; BQ25792 input dynamic power management enforces the source limit.
- If the system load exceeds available USB power, BQ25792 battery supplement mode supplies the difference. If input power is sufficient, it powers the system and charges the battery.
- ST8R00 remains a separate 5 V-to-approximately-11–12 V RF gate-rail boost.

For 2S SYS between approximately 6.0 V and 8.4 V, the TPS543620 remains inside its 4–18 V input range. At 8.4 V input, 5 V output, 4.1 A, 1 MHz and 30% ripple target, the first-pass inductance is approximately 1.64 µH. A 2.2 µH candidate gives approximately 0.92 A peak-to-peak ripple at 8.4 V; verify the full input range, current limit, thermal rise and loop stability in the final design.

A 5 V / 3 A USB source provides 15 W nominal before losses. The theoretical LED full-white load alone is 11.52 W. Firmware must limit LED brightness to the detected input budget and use battery supplement when necessary. Laptop ports may advertise less current than a power bank.


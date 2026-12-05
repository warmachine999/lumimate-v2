# LumiMate V2 — Corrected 5 V USB-C and Battery Power Architecture

**Owner requirement (fixed):** USB-C VBUS is 5 V only. No 9 V/12 V USB-PD contract. The board must operate from a 5 V USB-C laptop port or power bank and include a rechargeable battery with automatic backup/supplement.

**Status:** Architecture selected for detailed schematic design; exact passive values, battery pack, thermal design and power-stage layout remain to be calculated.

## 1. Required behaviour

1. USB-C 5 V is the preferred input source.
2. When USB-C is present, the power-path charger supplies the system first and charges the battery from any remaining available input power.
3. If the system load exceeds the USB source's safe input limit, the battery supplements the system automatically. This protects the laptop/power bank from overload.
4. When USB-C is removed, the battery seamlessly supplies the system.
5. The ESP32-S3 and game state must not reset during a normal source transition.
6. The firmware reads source/current/thermal status and reduces LED brightness if the input source cannot support the requested load.

The battery is a rechargeable energy store, not literally a supercapacitor. Functionally it acts as an automatic backup and peak-load supplement.

## 2. Preferred topology

**Leading power-path IC: TI BQ25792.**

The BQ25792 is a 1–4 cell buck-boost charger with NVDC power-path management. Its input range starts at 3.6 V, so it supports legacy 5 V USB. It supports up to 3.3 A input-current regulation and automatically uses battery supplement mode when system power exceeds the input source rating. It supports 1S–4S packs and up to 5 A charge current, subject to input power, thermal and configuration limits.

Proposed path:

USB-C VBUS (5 V)
→ input protection / current and voltage sensing
→ BQ25792 VBUS
→ BQ25792 SYS power path
→ 5 V synchronous buck regulator (candidate: TI TPS543620, 6 A class)
→ 5 V system rail (LEDs and peripherals)

Battery:
→ protected 2S Li-ion pack with cell balancing and temperature sensor
→ BQ25792 BAT / BATP connections

The BQ25792 automatically prioritizes adapter power and uses the battery to supplement load if the 5 V USB source cannot support it. In 2S operation, SYS is not a fixed 5 V output: when the battery is above VSYSMIN it is normally near battery voltage (the datasheet gives a typical offset of about 200 mV in PWM when charging is disabled); when the battery is below VSYSMIN, the IC regulates SYS around VSYSMIN plus its specified offset. The downstream TPS543620 buck must therefore be designed for the complete SYS range, not for a fixed 7.4 V input.

**Important:** TPS543620 accepts 4–18 V and is rated up to 6 A, so it is a suitable class of buck converter for a 2S SYS rail feeding 5 V. Its inductor, switching frequency, compensation/layout, output capacitors, current limit and thermal design still require calculation. A 6 A IC rating does not mean a design automatically delivers 6 A continuously.

## 3. USB-C source capability detection

Leading Type-C CC controller: **TI TUSB320LAI** configured as a sink. It detects the Type-C source's advertised current mode (default, 1.5 A, or 3 A) without USB-PD voltage negotiation.

The BQ25792 also supports legacy USB input detection through D+/D− (BC1.2) and input dynamic power management. For a USB-A-to-USB-C cable, the legacy USB charging detection path must be implemented and verified. Never assume every laptop port or cable can supply 3 A.

Input current must be limited to the detected and permitted source capability. Unknown/legacy sources start at a conservative limit. The board must not draw 3 A merely because the connector is USB-C.

## 4. Power arithmetic

### LED load

The current LED candidate is WS2812B-MINI-V6 at up to 12 mA per colour channel. At full white:

\[
I_{LED}=64\times3\times12\ mA=2.304\ A
\]

\[
P_{LED}=5\ V\times2.304\ A=11.52\ W
\]

This is the LED-only theoretical maximum.

### USB source ceilings

| 5 V source capability | Maximum input power before conversion losses |
|---:|---:|
| 0.5 A | 2.5 W |
| 0.9 A | 4.5 W |
| 1.5 A | 7.5 W |
| 3.0 A | 15.0 W |

At an illustrative 90% conversion efficiency, a 5 V / 3 A source yields about 13.5 W for the system and charging combined. After the 11.52 W full-white LED load, only about 1.98 W remains for the ESP32, NFC reader(s), storage, conversion losses outside this simplified estimate, and battery charging. Therefore full-white LEDs plus normal system activity may require battery supplement even with a 3 A source.

**Firmware requirement:** global LED brightness/current limiting must be linked to detected USB input capability, battery state, and thermal status. Full-white at 100% is not a guaranteed USB-only operating mode.

## 5. Why the 2S battery is preferred for this power level

A protected 2S pack has a nominal voltage around 7.4 V and a full-charge voltage of 8.4 V. It reduces battery-side current compared with a 1S design for the same power. The BQ25792 can charge 2S from a 5 V input because it is a buck-boost charger.

For a 20 W 5 V rail and 90% buck efficiency, the upstream SYS power is approximately:

\[
P_{SYS}=20/0.90=22.22\ W
\]

At 6.0 V SYS (illustrative low 2S operating point):

\[
I_{SYS}=22.22/6.0=3.70\ A
\]

A 25% current margin gives:

\[
I_{design}=3.70\times1.25=4.63\ A
\]

This suggests a protected 2S pack/BMS and wiring rated for at least 5 A continuous, with 6 A preferred as a preliminary target. The exact pack, cells, BMS, connector, fuse, and thermal envelope must be selected together. Do not use loose unprotected cells.

## 6. Preliminary component shortlist

| Function | Part | Status |
|---|---|---|
| USB-C CC current detection | TI TUSB320LAI | Leading candidate; verify sink configuration and legacy-cable behaviour |
| Power-path charger | TI BQ25792 | Preferred architecture candidate; 5 V input, 1S–4S buck-boost charger, NVDC battery supplement |
| 5 V regulator from 2S SYS | TI TPS543620 | Leading 6 A buck candidate; full power-stage calculation/layout still open |
| Battery | Protected 2S pack with BMS, balancing and NTC | Pack capacity and exact SKU not selected |
| USB input ESD | Low-capacitance USB-C/CC/VBUS protection set | Exact part selection open |
| Input fuse / reverse protection | Sized after connector and source-current limits are fixed | Open |
| Current / temperature monitoring | BQ25792 ADC plus optional external monitor | Firmware interface to be defined |

## 7. ST8R00 RF gate rail

The ST8R00 is not the main board power supply. It remains a separate small boost converter powered from the 5 V rail to generate the approximately 11–12 V C+ gate-control rail required by the AN6121 switch network. Keep its switching loop physically away from the reader matching network and antenna feeds.

## 8. Required design gates before schematic freeze

- Program and verify BQ25792 2S cell count, VSYSMIN, charge voltage/current, input-current limit, VINDPM, and thermal regulation from the datasheet and actual source capability.
- Validate the battery-supplement transition and SYS voltage during charge enabled/disabled conditions.
- Set a conservative 5 V USB current limit for default, 1.5 A and 3 A Type-C modes.
- Verify legacy USB-A adapter detection if that cable type is intended.
- Calculate TPS543620 inductor, ripple, output capacitors, current limit, compensation and thermal rise.
- Calculate 2S pack current, BMS rating, connector rating, fuse and copper widths.
- Verify seamless USB removal/insertion with a transient model and worst-case load.
- Add battery NTC, undervoltage lockout, overcurrent protection, and safe charge/discharge limits.
- Test source transitions and current limiting in firmware.

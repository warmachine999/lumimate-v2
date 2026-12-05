# LumiMate V2 — Battery and 5 V USB-C Power-Path Study

**Fixed input requirement:** USB-C VBUS is 5 V only. No 9 V/12 V USB-PD.

## 1. Required behaviour

- USB-C is the preferred power source.
- The charger/power-path IC powers the system and charges the battery when input power is available.
- If the board load exceeds the USB source's safe limit, the battery automatically supplements the system.
- When USB-C is removed, the battery continues powering the system without resetting the ESP32.
- Firmware limits LED brightness according to available source current, battery condition and temperature.

## 2. Preferred architecture

- **TI BQ25792**: 5 V-compatible 1–4 cell buck-boost charger with NVDC power path and battery supplement mode.
- **Protected 2S Li-ion pack**: 7.4 V nominal / 8.4 V full, with integrated BMS, balancing and temperature sensing.
- **TI TPS543620**: 4–18 V input, 6 A class synchronous buck, converting the BQ25792 SYS rail to the board's 5 V rail.
- **TI TUSB320LAI**: detects Type-C default, 1.5 A and 3 A current advertisement without negotiating a higher voltage.
- 5 V VBUS input protection, current sensing, fuse and thermal monitoring are required.

The BQ25792 supports legacy 5 V USB input and automatically uses battery supplement mode when the system load exceeds the input source rating. The SYS rail follows the battery voltage when appropriate; the TPS543620 then maintains the 5 V system rail.

## 3. USB input power limits

| Source capability | Maximum nominal input power |
|---:|---:|
| 5 V / 0.5 A | 2.5 W |
| 5 V / 0.9 A | 4.5 W |
| 5 V / 1.5 A | 7.5 W |
| 5 V / 3.0 A | 15.0 W |

These are source ceilings, before conversion losses. The device must detect or conservatively limit the input current. A laptop port may offer less power than a power bank.

## 4. LED load

The current WS2812B-MINI-V6 candidate is rated up to 12 mA per colour channel.

\[
I_{LED}=64\times3\times12\ mA=2.304\ A
\]

\[
P_{LED}=5\ V\times2.304\ A=11.52\ W
\]

At 90% conversion efficiency, a 5 V / 3 A source supplies about 13.5 W of downstream power. After full-white LEDs, only about 1.98 W remains for the ESP32, NFC, storage and other loads. Therefore full-white operation at 100% brightness cannot be promised from every 5 V source; the battery may supplement and firmware must enforce a safe power budget.

## 5. Battery-side sizing example

For a 20 W 5 V rail and 90% buck efficiency:

\[
P_{SYS}=20/0.90=22.22\ W
\]

At a conservative 6.0 V 2S SYS/battery point:

\[
I_{SYS}=22.22/6.0=3.70\ A
\]

With 25% margin:

\[
I_{design}=3.70\times1.25=4.63\ A
\]

This suggests a protected 2S pack/BMS and interconnect rated for at least 5 A continuous, with 6 A as a preliminary target. Exact pack capacity, discharge rating, dimensions, fuse and connector must be chosen from a real battery datasheet. The earlier 3 Ah capacity is only an example and is not selected.

## 6. Runtime example only

A hypothetical 2S, 3 Ah pack has nominal energy:

\[
E=7.4\ V\times3.0\ Ah=22.2\ Wh
\]

At 80% usable energy, estimated usable energy is 17.76 Wh. Runtime is approximately 0.89 h at 20 W or 1.83 h at 9.68 W. These are simplified estimates, not a guaranteed runtime; actual results depend on the selected pack, temperature, ageing, efficiency and LED brightness.

## 7. Open calculations before schematic freeze

- Confirm the exact BQ25792 2S configuration, minimum SYS setting, charge current and input-current limit.
- Select a real protected 2S battery pack and verify BMS, balancing and NTC requirements.
- Calculate TPS543620 inductor, ripple current, output capacitors, current limit, compensation and thermal rise.
- Calculate USB-C input protection, current sensing and connector/fuse ratings.
- Verify USB source transitions and battery supplement under worst-case LED load.
- Define LED current limiting for default, 1.5 A and 3 A Type-C sources.

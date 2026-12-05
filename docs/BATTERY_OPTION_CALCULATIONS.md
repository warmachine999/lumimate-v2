# LumiMate V2 — Optional Battery Power Calculations

**Status:** Optional power-path study. Battery is not yet approved or frozen. Use a certified protected battery pack; do not design around loose, unprotected cells.

## 1. Why a 2S pack is the leading option

The 5 V rail is budgeted for 4 A (20 W). A single-cell battery would need a high boost ratio and very high input current near its low-voltage limit. A 2S lithium-ion pack is a better match for a 5 V / 4 A board because its voltage stays above the 5 V rail over most of its usable range.

Study assumptions:
- 2S lithium-ion pack.
- 7.4 V nominal, 8.4 V full.
- 6.0 V low operating point for calculation.
- 3.0 Ah example capacity.
- Certified pack with integrated BMS, cell balancing, over-current/short-circuit/over-voltage/under-voltage protection, and temperature sensing.

These are design assumptions, not a selected battery SKU.

## 2. Battery current

At a 20 W 5 V system load and 90% conversion efficiency:

\[
P_{battery}=20/0.90=22.22\ W
\]

At 7.4 V nominal:

\[
I_{battery}=22.22/7.4=3.00\ A
\]

At 6.0 V low operating point:

\[
I_{battery}=22.22/6.0=3.70\ A
\]

With 25% current margin:

\[
I_{design}=3.70\times1.25=4.63\ A
\]

A protected 2S pack and BMS rated for at least 5 A continuous is the minimum candidate; 6 A continuous provides more margin. The actual pack's temperature, wiring, connector, and discharge ratings must be checked.

## 3. Runtime examples

Nominal pack energy:

\[
E=7.4\ V\times3.0\ Ah=22.2\ Wh
\]

Using 80% of nominal energy as a conservative usable-energy estimate gives 17.76 Wh.

| Operating case | Approximate system power | Estimated runtime |
|---|---:|---:|
| Full theoretical LED output plus logic | 20.0 W | 0.89 h |
| 50% LED brightness plus logic | 9.68 W | 1.83 h |
| 25% LED brightness plus logic | 6.80 W | 2.61 h |

These are estimates, not guaranteed runtimes. Actual runtime depends on battery quality, temperature, age, LED patterns, NFC duty cycle, Wi-Fi activity, and conversion efficiency.

## 4. USB-C charging while operating

A 9 V / 3 A USB-C PD source provides 27 W at the connector. At 90% conversion efficiency, approximately 24.3 W is available to the system and charging path.

- At 20 W system load, about 4.3 W remains for charging. After charger losses, this is roughly 0.46 A into an 8.4 V battery.
- At 9.68 W system load, about 14.6 W remains before charger losses, or approximately 1.57 A at 8.4 V after a 90% charging-efficiency assumption.

The charge current must be dynamically limited so the USB-C source is not overloaded. Full-white LED operation while charging will charge the battery slowly.

## 5. Charger/power-path candidate

**TI BQ25792** is a leading charger candidate:
- 1–4 series-cell Li-ion/Li-polymer support.
- 3.6–24 V input operating range.
- 5 A maximum charge-current capability.
- Up to 3.3 A input-current limit.
- NVDC power-path management and battery supplement mode.
- Integrated ADC for battery/system voltage, current, and temperature monitoring.
- 29-pin 4 × 4 mm QFN.

Pair it with the STUSB4500 for the 9 V USB-C PD sink contract. BQ25792 does not replace the USB-C PD sink controller. The BQ25792's 2S battery voltage regulation target is 8.4 V; charge current should be configured to match the chosen pack's datasheet.

The TPS543620 5 V buck can be supplied from the BQ25792 SYS output, which tracks the 2S battery/system voltage. Its 4–18 V input range covers the 2S operating range.

## 6. Battery safety and open decisions

- Use a certified protected 2S pack with cell balancing and temperature sensing.
- Do not bypass the pack's protection circuit.
- Include a correctly rated battery connector, fuse/protection, NTC connection, and a safe service/disconnect method.
- Verify the BQ25792 charge profile against the exact battery manufacturer's limits.
- Verify thermal rise during simultaneous full system load and charging.
- Battery capacity, pack dimensions, runtime target, and charge-time target are not yet specified. The 3 Ah pack is only a sizing example.

The battery architecture remains optional until the project owner confirms that an internal rechargeable battery is required.

# LumiMate V2 — Physical Layout Study

**Status:** Preliminary floorplanning concept, not a routed PCB.  
**Prototype rule:** This layout is intended for the one V2 PCB. No separate RF test PCB is assumed.

## 1. Cell geometry

- 8 × 8 cells.
- 36 mm pitch.
- Active grid: 288 × 288 mm.
- Leading coil envelope: 26 × 26 mm, centered in each 36 mm cell.
- Remaining border: 5 mm on each side.
- Gap between neighboring coil envelopes: 10 mm.

The 26 mm loop is preferred over the earlier 32 mm envelope because the 32 mm option leaves only 2 mm around the coil, which is not a realistic component-placement corridor for the five-MOSFET switch branch.

## 2. Per-cell placement concept

Each 36 × 36 mm cell is divided into:
1. A centered 26 × 26 mm reader loop.
2. A 5 mm-wide edge strip for that antenna's switch branch.
3. A central area for the RGB LED only if EM analysis shows its package and copper do not cause unacceptable detuning.

The switch branch contains five SOT-23 MOSFETs, two ST reference resistors, two ST reference capacitors, and one provisional 47 kΩ SW+ pull-up. A 5 × 36 mm strip provides 180 mm². The nominal component body areas fit geometrically, but exact pad clearances, RF trace widths, solder-mask rules, and the coil-to-component spacing must be checked in KiCad.

Keep the branch components outside the loop conductor where possible. Do not place a large ground plane beneath the antenna by assumption. Apply ST AN5276 reader-antenna guidance and model nearby copper, LEDs, and switch components.

## 3. Decoder placement concept

Use a hierarchical 9-decoder tree:
- One root decoder near the ESP32-S3 / NFC reader area.
- Eight child decoders, one per row of eight cells.
- The three row-address bits select the child decoder.
- The three local-address bits are shared by the eight child decoders.
- Each child decoder drives the eight SW+ controls for its row.

This keeps the eight branch-control traces local to each row and avoids routing 64 separate control lines back to the root. The root decoder's active-high G1 input is the global disable; hold it low during reset and address changes.

The decoder candidate is TI SN74AHCT138PWR powered at 5 V. Its AHCT TTL-compatible inputs accept ESP32-S3 3.3 V logic; its active-low outputs match the AN6121 SW+ selection polarity when the branch transistor wiring is implemented as shown by ST. Its TTL-compatible inputs accept ESP32-S3 3.3 V signals; its 5 V outputs provide a defined high level for the IRLML2030 branch-control MOSFETs. Verify exact pin-level cascade logic and SW+ polarity against the final schematic.

## 4. Shared RF bus concept

Each local antenna switch branch connects its selected coil to one shared differential RF bus pair. The inactive branches must isolate their coils. The shared bus should be routed as a balanced pair with short, controlled branch connections and kept away from the ESP32 antenna, LED data line, and high-current switching nodes.

This reduces the number of long RF routes: each coil connects locally to its switch; the switched outputs tap into the shared pair. It does not eliminate parasitic loading from the bus, inactive branches, or board geometry. The complete 64-branch network still needs an RF model and AN5276 matching review.

## 5. Power distribution concept

Full-white theoretical LED current is 36 mA per LED:
- 8 LEDs per row: 0.288 A per row.
- 8 rows: 2.304 A total.

Provisional distribution:
- One 5 V high-current bus along the board edge.
- Feed the bus near its midpoint so current divides toward both ends.
- Feed each row separately from the edge bus.
- Use local bulk capacitance at each row entry and local decoupling near LED groups.
- Keep LED return currents out of the NFC reader's analog/RF return path.

### Copper resistance sanity check

For 35 µm copper, using copper resistivity 1.724 × 10⁻⁸ Ω·m:

A 5 mm-wide, 288 mm-long, 1 oz bus has approximately 28.4 mΩ end-to-end resistance. If the 2.304 A load were forced through the full length, the one-conductor drop would be about 65 mV. With the 5 V source at the midpoint, each half is 144 mm and carries approximately half the total current at its near end; a conservative full-half-current estimate gives about 16.4 mV per conductor to the far end. The actual distributed-load profile is lower than the full-half-current bound.

A 1 mm-wide, 288 mm-long, 1 oz row rail has approximately 142 mΩ end-to-end resistance. With 0.288 A distributed uniformly along the row, the idealized one-conductor drop is about 20.4 mV (average current along the rail is approximately half the row total). The positive and return path together are approximately 40.8 mV before connector/contact losses.

These are first-order DC estimates. Final trace widths and copper weights must include temperature rise, connector/contact resistance, via resistance, LED transient current, manufacturing tolerances, and the actual feed topology. Verify with the PCBWay stack-up and a field solver / PCB current-density review.

## 6. Main electronics edge zone

Reserve an edge zone outside the 288 mm active grid for:
- USB-C 5 V-only receptacle, CC current detector (TI TUSB320LAI), and input protection.
- BQ25792 5 V-input / 2S battery power-path charger, followed by the TPS543620 5 V buck from SYS.
- ST8R00 6–12 V boost dedicated to the NFC switch-gate rail.
- 3.3 V logic buck.
- 12 V RF gate-control boost.
- ESP32-S3-WROOM-1-N16R8, with its 2.4 GHz antenna at the board edge and the Espressif keepout respected.
- ST25R3916B reader and its crystal/matching network.
- MicroSD socket.
- Root decoder and row-decoder routing entry points.
- Debug pads and test points.

The final PCB outline will therefore be larger than the 288 × 288 mm active grid. The required edge-zone width and mounting-hole positions are still open.

## 7. Layout blockers before release

1. EM simulation or a credible field model of the 26 mm coil with the tag, LED, switch branch, and nearby coil.
2. 64-coil mutual coupling and inactive-coil isolation model.
3. Exact switch-branch footprint packing with design-rule clearances.
4. Shared differential RF bus topology and parasitic model.
5. Six-layer versus four-layer stack-up comparison, including RF return paths and split/keepout planes.
6. LED power and ground distribution, including return-current isolation from the reader.
7. ESP32 module antenna keepout and reader crystal placement.
8. Thermal review of the 5 V / 4 A power stage and connector.

The 26 mm floorplan is the current leading layout candidate because it makes the switch strip and row decoder placement plausible. It is not yet a final board layout or a guarantee of NFC read performance.

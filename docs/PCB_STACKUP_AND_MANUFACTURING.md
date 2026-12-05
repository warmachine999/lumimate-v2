# LumiMate V2 — PCB Stack-up and Manufacturing Plan

**Status:** Preferred manufacturing direction for the one V2 PCB. Not a fabrication release.

## 1. Recommended board target

| Parameter | Preliminary target |
|---|---|
| Layer count | 6 layers |
| Finished thickness | 1.6 mm nominal |
| Copper | 1 oz finished outer and inner layers |
| Material | Standard FR-4, with exact PCBWay stack-up dielectric values recorded for RF modelling |
| Active grid | 288 × 288 mm |
| Provisional edge electronics zone | 20 mm on one side |
| Provisional board outline | Approximately 318 × 298 mm |
| Antenna cell pitch | 36 mm |
| Preferred coil envelope | 26 × 26 mm |

The approximate board outline includes a 20 mm electronics edge zone and 5 mm perimeter margins. Mounting holes, enclosure walls, USB-C insertion clearance, SD-card access, and connector overhang may increase it.

PCBWay's published maximum board size is 508 × 762 mm, so this approximate outline is within its stated size capability. Confirm the exact order configuration and price before release.

## 2. Why six layers

A 64-coil array has three routing groups that must coexist:
- 13.56 MHz differential RF bus and local antenna branches.
- Six address bits plus row-decoder outputs and other digital control.
- A 5 V rail designed for 4 A, plus 3.3 V logic and the RF gate-control rail.

A four-layer board is possible in principle but leaves less freedom to route the RF bus, control tree, and power distribution while respecting antenna clearances. Six layers are the preferred one-board compromise.

## 3. Proposed layer roles

| Layer | Role | Rules |
|---|---|---|
| L1 — Top | 64 antenna loops, local switch branches, RGB LEDs, selected top-side components | Keep high-current switching nodes away from antenna feeds; keep each antenna loop geometry identical |
| L2 | Ground reference in routing corridors | Use antenna-window keepouts; preserve a clean local ground reference around the reader matching network |
| L3 | Differential RF bus pair and decoder/control routing | Keep RF pair balanced; route short branch taps; avoid LED data and switching-node crossings |
| L4 | 5 V / 3.3 V / 12 V distribution and selected signals | Use wide pours/rails in corridors; no uncontrolled plane overlap beneath coil windows |
| L5 | Ground return/reference in routing corridors | Maintain return continuity around antenna windows; avoid noisy LED return current through reader analog ground |
| L6 — Bottom | USB-C PD, ESP32-S3 module, MicroSD, power components, connectors, debug pads, low-speed routing | Keep components out from directly under antenna windows where possible; respect ESP32 module antenna keepout |

This is a floorplanning proposal. The actual RF return path and the exact amount of copper allowed under/around each loop must be confirmed using ST AN5276/AN5240 guidance and the complete stack-up.

## 4. Antenna-window strategy

The current leading geometry uses 26 mm × 26 mm coils inside 36 mm cells, leaving 10 mm between neighboring coil envelopes. A conservative first layout pass should reserve the full 26 mm × 26 mm antenna window on all layers. The remaining 10 mm corridors form a connected routing grid.

Do not treat the all-layer keepout as a permanent rule until the RF model shows whether limited signal traces or copper islands can be placed beneath/inside the loop without unacceptable detuning. Conversely, do not place a solid ground plane under every coil merely because the board has six layers.

The ST25R3916B matching network needs a compact, continuous local ground return near the reader. This local RF ground region is separate from the antenna-window routing policy.

## 5. PCBWay stack-up choice

PCBWay publishes a 6-layer, 1.6 mm stack-up with 1 oz finished outer and inner copper. It lists 50% and 70% inner-layer residual-copper variants. Because the proposed antenna windows remove copper from a large portion of the active area, start with the **50% residual-copper stack-up** and ask PCBWay to confirm the residual-copper balance after the antenna-window keepouts and power pours are applied.

Do not select 2 oz outer copper for this first design. The antenna loops are part of the RF system; changing their copper thickness changes resistance, Q, parasitic behaviour, and the final matching. The power-distribution calculations currently use 1 oz copper and wide routing, so a 2 oz change is not required yet.

PCBWay recommends designing above 6 mil (0.15 mm) trace width and spacing to reduce manufacturing cost. The provisional antenna uses 0.6 mm trace and 0.6 mm spacing, well above that recommendation. Other RF/control traces should also avoid minimum process limits unless routing proves it necessary.

## 6. Manufacturing data to freeze before Gerbers

- Exact PCBWay six-layer stack-up code and finished thickness.
- Copper thickness on each layer.
- Dielectric thickness and Dk/Df values for the RF model.
- Minimum trace/space, via drill, annular ring, solder-mask dam, and edge clearance.
- Controlled-impedance requirements if the final RF bus geometry needs them.
- Board outline, mounting holes, edge connector/USB-C mechanical clearance.
- Surface finish (ENIG is a candidate for assembly reliability; confirm cost and suitability).
- Test coupons or accessible RF test points where practical.
- Fabrication drawing showing antenna-window keepouts and any intentional copper islands.

The stack-up is not released until PCBWay confirms the exact laminate construction and the RF model uses those actual values.

# LumiMate V2 — Validation Plan

This plan separates calculations/document reviews from measured first-article results. LumiMate V2 has one planned PCB fabrication; do not make separate one-coil or eight-coil PCB builds prerequisites. Complete the pre-fabrication gates below before sending the single board to manufacture. Mark a test complete only after recording the evidence.

## Stage 0 — Pre-fabrication design verification

- [ ] Confirm exact ESP32-S3 module variant, memory, antenna keepout, pin availability, and reference schematic.
- [ ] Confirm exact NFC reader, clock/crystal network, supply rails, interface pins, and package footprint.
- [ ] Review the complete 64-coil selector schematic, including every selected and unselected RF path.
- [ ] Calculate antenna geometry/inductance from the actual board stack-up and copper geometry.
- [ ] Calculate matching-network starting values using ST antenna guidance; document assumptions and tolerances.
- [ ] Review parasitic capacitance, mutual coupling, inactive-coil suppression, switch voltage/current, gate drive, and decoder loading.
- [ ] Complete LED worst-case current, power distribution, regulator, connector, copper-width, and thermal budgets.
- [ ] Complete USB-C input, battery charging/protection, reverse-current, and rail sequencing review.
- [ ] Verify every footprint against the manufacturer's package drawing and pin numbering.
- [ ] Add practical test points, global disable, and safe rail-isolation provisions.
- [ ] Independent schematic review and ERC/DRC review completed before PCBWay order.

## Stage 1 — Controller and power

- [ ] Confirm ESP32-S3 module and memory configuration.
- [ ] Verify USB-C programming and boot behavior.
- [ ] Verify each regulated voltage rail.
- [ ] Measure idle and active current.
- [ ] Check reset and recovery behavior.

## Stage 2 — NFC and antennas (single V2 board)

- [ ] Read each tag repeatedly at every square.
- [ ] Test tags with the final piece base and board surface.
- [ ] Check neighboring-square cross-reads.
- [ ] Measure read success across the complete 8×8 area.
- [ ] Compare antenna scan orders and log per-square read performance.
- [ ] Test the final piece material and any retention insert.
- [ ] Confirm a missing or unreadable tag is reported clearly.

## Stage 3 — Board state

- [ ] Identify every square reliably.
- [ ] Detect piece movement between squares.
- [ ] Detect captures and occupied-square changes.
- [ ] Recover the board state after a restart.
- [ ] Confirm the browser mirror matches the physical board.

## Stage 4 — LEDs

- [ ] Test every RGB output.
- [ ] Verify square-to-LED mapping.
- [ ] Test legal-move and warning indications.
- [ ] Measure current at representative brightness levels.
- [ ] Check for controller resets or NFC read errors during LED activity.

## Stage 5 — Offline games and AI

- [ ] Test chess rules, including castling, en passant, and promotion.
- [ ] Test checkmate, stalemate, and draw handling.
- [ ] Test checkers rules.
- [ ] Verify the local AI runs without internet.
- [ ] Verify game state remains on the ESP32 when the browser disconnects.

## Stage 6 — Storage and connectivity

- [ ] Save and reload game logs on MicroSD.
- [ ] Test behavior when the card is missing or full.
- [ ] Test recovery after an interrupted write.
- [ ] Connect through the local access point.
- [ ] Test optional configured Wi-Fi.
- [ ] Confirm local play works without cloud access.

## Stage 7 — PCB release

- [ ] ERC clean or documented exceptions reviewed.
- [ ] DRC clean or documented exceptions reviewed.
- [ ] Footprints and component orientations verified.
- [ ] BOM and manufacturer part numbers reviewed.
- [ ] Gerber and drill outputs inspected.
- [ ] Enclosure and board fit verified.
- [ ] Single V2 first article powered up with current-limited test equipment.
- [ ] Full-board validation completed.

## Test record

For each test, record:
- PCB revision;
- firmware commit;
- component/tag/reader setup;
- test conditions;
- measured result;
- pass/fail;
- issue link and next action.

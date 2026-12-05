# LumiMate V2 — 64-Antenna NFC Scaling Decision

**Requirement:** 64 individually addressable 13.56 MHz coils, one under each 36 mm square.

## 1. What ST actually states

ST application note **AN6121 Rev. 2** says:
- Its demonstrated system is built with six antennas as a proof of concept.
- It states that it is possible to drive up to 84 antennas, depending on antenna dimensions.
- Each antenna has its own switching element and individual matching network.
- ST warns that the cascade supply loads the RFO ports and causes losses when more than four antennas are used.
- ST's six-antenna reference uses the same five-MOSFET switching element per antenna.

Therefore, 64 antennas are within ST's stated theoretical range, but a 64-antenna LumiMate implementation is not a demonstrated ST reference design. "Up to 84" is conditional, not a guaranteed operating point.

## 2. Option A — one reader, 64 repeated switch branches

- 1 × ST25R3916B-AQET.
- 64 repeated AN6121 antenna switch branches.
- 64 individual matching networks.
- Shared RF path and C+ gate rail.
- Decoder tree selects exactly one branch. The current logic candidate is 9 × SN74AHCT138PWR: one root plus eight row decoders. The AHCT TTL input thresholds accept 3.3 V ESP32-S3 signals at a 5 V supply; active-low selected outputs are compatible with ST's SW+ LOW selection polarity, subject to the final transistor-level net review.
- Each unused antenna is grounded/suppressed by its own switch element.

Advantages:
- Lowest reader-IC count and likely lowest BOM cost.
- Closest to ST's AN6121 architecture and its 84-antenna scalability statement.
- One reader firmware driver and one RF matching front end.

Risks:
- All 64 branch parasitics load the shared RF network.
- Every antenna needs individual tuning.
- Shared bus routing, switch capacitance, coil coupling, ground return and RF loss must be modelled.
- ST's 84 statement depends on antenna dimensions; it does not mean every 64-coil layout works.

This remains the **cost-first candidate**, not yet a released design.

## 3. Option B — eleven six-antenna reader banks

- 11 × ST25R3916B-AQET.
- Each reader serves a local group of six AN6121-style switched coils.
- 64 positions use 10 full six-coil banks plus one four-coil bank (two unused positions), or an equivalent physical grouping.
- Readers share SPI with separate chip selects and IRQ handling.
- Only one reader/RF field is enabled at a time unless RF coexistence is independently proven.

Advantages:
- Each reader sees only a local six-antenna switch bank, matching the scale of ST's demonstrated proof-of-concept.
- Avoids placing all 64 antenna branches on one reader's RF path.
- Easier to isolate and tune each local RF bank.

Risks:
- 11 reader ICs, 11 crystals, 11 local matching/EMI networks and more support components significantly increase cost and board area.
- Adjacent banks still have mutual coil coupling.
- Reader-to-reader RF interference must be prevented by a strict time schedule and hardware RF disable.
- The 11-reader architecture itself is not a published ST 64-square reference design.

This is the **lower shared-RF-loading candidate**, but it is not automatically guaranteed to work and may be too expensive.

## 4. Recommendation

Do not buy 11 reader ICs yet. Keep Option A as the first design candidate because ST explicitly describes scaling the AN6121 approach up to 84 antennas, and it minimizes BOM cost. However, do not freeze the one-reader/64-branch schematic until the full 64-branch RF model proves that the reader sees acceptable load, matching, Q and off-state parasitics.

If the shared RF model fails, the fallback is Option B (11 six-antenna banks), not adding random extra MOSFETs to the same shared bus.

## 5. Decoder logic correction

The existing 9 × SN74AHCT138 decoder tree is digital selection logic only. It does not isolate RF. Keep a global antenna-disable signal and use break-before-make selection:
1. Disable all branches.
2. Change the decoder address.
3. Allow gate and RF settling.
4. Enable one antenna branch.
5. Perform the NFC transaction.
6. Disable it before selecting the next branch.

The exact active polarity and boot-safe states must follow the finalized AN6121 transistor circuit. The 64 branch control lines and decoder output loading need a separate logic fanout audit.

## 6. Next RF calculations

Before releasing Option A:
- Extract all 64 branch FET parasitics using the exact transistor models.
- Calculate shared RFO loading for selected and unselected branch states.
- Include all matching networks, bus trace lengths, and 64 antenna coil impedances.
- Calculate each antenna's Q and resonance with the actual PCB stack-up.
- Verify selected branch drive level and receiver voltage limits against the ST25R3916B datasheet.
- Estimate cross-coupling between all nearest-neighbour coils and across bank boundaries.
- Verify the gate rail's worst-case load and settling time.
- Review whether the six-bit address decoder tree can reliably drive all 64 branch controls.

Do not release Gerbers until these checks pass. The single V2 board must not be used as a substitute for pre-fabrication RF analysis.

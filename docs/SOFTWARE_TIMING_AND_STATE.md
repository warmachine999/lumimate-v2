# LumiMate V2 — Firmware Timing and State Budget

**Status:** Software architecture and memory budget proposal. Hardware timing must be measured on the one V2 board.

## 1. Runtime ownership

- ESP32-S3 owns the authoritative board state, NFC scanning, move detection, game rules, and optional local AI.
- The browser is a display and control client. It must not be required for board scanning, move validation, or game calculations.
- MicroSD is for persistent logs, PGN/export, and optional saved settings. Runtime operation must continue if the card is absent.
- The browser may disconnect at any time; the ESP32 continues scanning and processing.

## 2. Scan schedule

The current scan budget is 5 ms per antenna:
- 64 antennas × 5 ms = 320 ms per complete sweep.
- Approximate full-board update rate = 3.13 Hz.
- The scan loop is sequential: select branch, wait for RF/gate settling, poll NFC-A, record UID or empty result, move to the next branch.
- A full 7-byte UID requires two ISO 14443-A cascade levels. The raw frame estimate is about 1.93 ms before frame timing, reader overhead, gate transition, and timeouts.
- The DMN10H700S gate-charge estimate suggests roughly 0.51 ms to charge two RFO switch gates through the AN6121 620 kΩ pull-up, so the scan budget must not be set from protocol bitrate alone.

Firmware must measure actual per-square scan time and maintain a worst-case budget. If a read or timeout exceeds 5 ms, the scheduler must record it and adapt the scan cycle rather than silently skipping work.

## 3. Square-state memory

A compact per-square record can use:
- 7 bytes: NFC UID.
- 1 byte: occupancy / tag-valid flags.
- 1 byte: piece type.
- 1 byte: piece color or side.
- 4 bytes: last-seen timestamp.

Total: 14 bytes per square.

\[
64\times14=896\ bytes
\]

Even after confidence counters, duplicate-UID flags, and move-detection metadata, the live 64-square state remains only a few kilobytes. The ESP32-S3 has ample memory for this; the important constraint is reliable RF scanning, not RAM.

## 4. Suggested scan-state logic

1. Disable the root decoder.
2. Set the six address bits.
3. Enable the root decoder.
4. Wait for branch/gate transition and RF settling.
5. Poll for NFC-A.
6. If a UID is found, verify it is not simultaneously assigned to another square.
7. Store UID, timestamp, and confidence.
8. If no UID is found, update the square's empty confidence.
9. Disable the root decoder before changing the address.
10. Continue to the next square.

Use two levels of confidence:
- A new UID should be confirmed by a quick re-read before committing a move.
- An empty square should not immediately delete a piece during a short lift/move transition; track a pending-empty state and resolve it when the destination square is detected.

The exact confirmation count and timeout must be tuned from real move sequences on the completed board.

## 5. Browser communication

- ESP32 maintains the game and board state without an active browser connection.
- A connected browser receives snapshots and incremental square updates.
- Browser commands request actions (new game, game mode, settings, reset) but do not own the chess rules.
- Reconnecting clients request a fresh full snapshot.
- Web UI animation rate can be smooth even though the physical board scan rate is approximately 3 Hz.

## 6. Storage budget

The 64-square live state is under 1 kB. A move log can store compact records (move number, source, destination, piece UID, timestamp, result). The MicroSD is not required for live board operation. If the SD card fails or is removed, the current game remains in ESP32 RAM and the firmware reports storage unavailable.

## 7. Firmware release checks

- Test all 64 squares and confirm no duplicate/ghost UIDs.
- Measure worst-case per-antenna scan time with empty and occupied squares.
- Confirm the 320 ms full-sweep target under normal load.
- Test piece lift-and-place transitions and avoid false moves.
- Verify the browser can disconnect/reconnect without losing the game state.
- Verify the ST25R3916B interrupt-status SPI errata workaround.
- Verify MicroSD sharing on the SPI bus and card-removal behavior.

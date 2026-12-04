# LumiMate V2 Firmware

The firmware will be developed separately from LumiChess V1.

## Planned responsibilities

- ESP32-S3 board initialization and diagnostics.
- NFC reader and antenna scan control.
- Reliable 8×8 piece identification.
- Authoritative board state and game rules.
- Offline chess and checkers engines.
- Local AI processing.
- RGB LED control.
- MicroSD game and settings storage.
- Local web server and browser API.
- Optional configurable Wi-Fi connection.

## Offline-first requirement

The ESP32-S3 must own the live game state and calculations. The browser may display and control the system, but a browser disconnect must not stop the game engine.

## Development rule

Do not copy V1 reed-switch scanning code into this firmware as the V2 sensing implementation. Shared utilities may be reused only after their hardware assumptions are reviewed.

No production firmware is included yet. Add source only after the controller, NFC topology, pin map, and board revision are sufficiently stable to define a reproducible build.

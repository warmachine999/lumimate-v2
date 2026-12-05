# LumiMate V2 — System Architecture

## Design principle

LumiMate V2 is an offline-first smart board. The ESP32-S3 owns the game state, rules, AI processing, sensor scanning, LED output, and persistent data. The browser is a remote screen and control surface.

## Main blocks

### 1. Piece identification

- NFC tags are planned for the underside of the game pieces.
- Antennas are planned as PCB traces under the board squares.
- The current selected direction is one ST25R3916B-AQET reader with 64 individually selected differential PCB coils. The reference RF branch is ST AN6121 Rev. 2 Figure 7, controlled by a hierarchical 8 × 8 tree using nine SN74HC138 decoders. The complete per-antenna branch uses four DMN10H700S and one IRLML2030TRPbF MOSFET in the ST reference circuit, plus matching components.
- This is a documented reference topology scaled to 64 channels, not a proven 64-coil RF implementation. The full 64-channel parasitic, coupling, boosted-gate, and loading analysis must be completed before the single V2 PCB is ordered. See [NFC_DESIGN_DECISION.md](NFC_DESIGN_DECISION.md).
- V2 is the one planned physical prototype. The design workflow must not require separate one-coil or eight-coil PCB prototypes.

### 2. Main controller

The ESP32-S3 is responsible for:
- scanning and decoding piece identities;
- maintaining the logical 8×8 board state;
- applying game rules;
- running the selected local game engine and AI;
- controlling RGB square lighting;
- recording game history;
- serving the local browser interface.

### 3. Lighting

RGB LEDs under the squares can show:
- selected squares;
- legal destinations;
- last move;
- warnings and game status;
- startup and status animations.

LED power distribution must be designed separately from signal GPIOs and sized for the actual LED current.

### 4. Storage

MicroSD is planned for:
- saved games and move logs;
- settings backups;
- custom game data;
- diagnostics and optional test logs.

Use safe file handling and recoverable writes so a power interruption does not corrupt the entire game archive.

### 5. Browser interface

The browser can:
- display the physical board;
- show the current game and status;
- change supported settings;
- select game modes;
- request actions from the ESP32.

The ESP32 must continue operating when no browser is connected. Do not place the only game engine or authoritative game state in browser JavaScript.

## Connectivity

The project should support a local browser connection and configurable Wi-Fi behavior. A standalone local access point is useful for setup and direct access. A configured external Wi-Fi connection may be an option, but the board must retain its offline capabilities.

Do not commit Wi-Fi passwords, tokens, or private network credentials to this repository.

## Expansion

Side connectors may support future expansion boards. Their voltage, pinout, detection method, and hot-plug behavior need a separate electrical specification before implementation.

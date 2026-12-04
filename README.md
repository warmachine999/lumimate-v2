<div align="center">

# LumiMate V2

### Offline AI Smart Board Game System

**A standalone, multi-game smart board built around a custom PCB, local intelligence, physical piece detection, and a browser-based control interface.**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue)
![Mode](https://img.shields.io/badge/Operation-Offline%20First-success)
![Board](https://img.shields.io/badge/Board-8%C3%978-purple)
![PCB](https://img.shields.io/badge/Hardware-Single%20Custom%20PCB-orange)

</div>

---

## Project identity

**LumiMate V2** is the next-generation smart board platform. It grows beyond a chess-only board into a standalone offline system for chess, checkers, and future custom board games.

The V2 design is separate from **LumiChess V1**. It is not a revision of the V1 reed-switch firmware. It has its own PCB, sensing system, firmware architecture, and software plan.

## Main goals

- One main custom PCB for the board electronics.
- ESP32-S3 as the primary controller, programmed over USB-C.
- NFC-based piece identification experiments with antennas integrated into the PCB.
- A planned multi-reader scan architecture to reduce interference between nearby squares.
- Offline chess and checkers, with room for custom games.
- Local AI and game calculations running on the ESP32-S3.
- MicroSD storage for game logs and saved data.
- RGB lighting under the squares for move guidance and game feedback.
- Browser interface for viewing the board, changing settings, and controlling the active game.
- The board continues its game logic when the browser disconnects.

## System overview

```mermaid
flowchart TD
  A[Chess / game pieces with NFC tags] --> B[PCB antenna array]
  B --> C[NFC reader and scan control]
  C --> D[ESP32-S3]
  D --> E[Local game engine and AI]
  D --> F[RGB square lighting]
  D --> G[MicroSD game storage]
  D <--> H[Local Wi-Fi interface]
  H <--> I[Phone / PC browser]
```

The browser is a display and control client. It is not intended to be the only place where game state or AI calculations exist.

## Planned hardware

| Subsystem | Current direction |
|---|---|
| Main controller | ESP32-S3 |
| Programming | USB-C |
| Main board | One custom PCB |
| Piece sensing | NFC tags and PCB antennas |
| NFC scanning | Two-reader concept under evaluation |
| Board | 8 × 8, 36 mm square target |
| Target playing area | 288 × 288 mm |
| Lighting | RGB LEDs under the squares |
| Storage | MicroSD |
| Connectivity | Local browser interface; configurable Wi-Fi |
| Game logic | Local/offline on the ESP32-S3 |

These are project design targets, not a statement that the PCB or firmware has already been validated.

## Browser and offline behavior

- The board should run its own game state and AI locally.
- A phone or computer should be able to connect to the board's local interface.
- The browser should show board state, settings, and game controls.
- Losing the browser connection must not stop the board's internal game logic.
- Normal operation should not require a cloud service or permanent home-internet connection.

## Repository structure

```text
lumimate-v2/
├── README.md
├── docs/
│   ├── ARCHITECTURE.md
│   ├── PCB_DESIGN.md
│   └── VALIDATION_PLAN.md
└── firmware/
    └── README.md
```

## Design questions still requiring validation

- NFC reader placement, scan timing, and antenna switching.
- Coupling and interference between neighboring antenna loops.
- Read reliability through the final board and piece materials.
- Whether any metal retention insert changes NFC performance.
- Power and thermal budget for the full LED array and controller.
- ESP32-S3 memory and processing budget for the chosen offline engine.
- MicroSD reliability during repeated game-log writes.

## Relationship to V1

- **[LumiChess V1](https://github.com/warmachine999/lumichess-v1)** — the original ESP32-WROOM-32U, reed-switch, magnetic-piece chessboard.
- **LumiMate V2** — the new ESP32-S3, NFC, offline-AI, multi-game platform.

Keep their firmware, pin maps, and hardware assumptions separate.

## Project status

This repository is the V2 design and development home. The architecture and validation plan are documented; final schematic, PCB layout, firmware, antenna performance, and complete hardware testing remain future milestones.

# LumiMate V2

### Offline AI Smart Board Game System

**A standalone multi-game smart board built around a custom PCB, NFC piece identification, local game logic, and a browser-based control interface.**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3-blue)
![Design](https://img.shields.io/badge/Design-Offline--first-success)
![Board](https://img.shields.io/badge/Board-8%C3%978-purple)
![Electronics](https://img.shields.io/badge/Electronics-One%20custom%20PCB-orange)

> The images in this README are external hardware references from other projects and vendors. They are not photos, renders, or PCB artwork of LumiMate V2.

![ESP32-S3 development board reference](https://shopapi.schukat.com/medias/2400Wx2400H-Default-WorkingFormat-Espressif-ESP32-S3-DevKitC-1.png?context=bWFzdGVyfHBpbWFzc2V0c3wyMjk1NjYzfGltYWdlL3BuZ3xhREk1TDJnek5DOHhNRFV6TXpBMU1qZzBNakF4TkM4eU5EQXdWM2d5TkRBd1NGOUVaV1poZFd4MExWZHZjbXRwYm1kR2IzSnRZWFJmUlhOd2NtVnpjMmxtWDBWVFVETXlMVk16TFVSbGRrdHBkRU10TVM1d2JtY3wyZGFjMGFmZGNmZWQxMjI3OGEzMDdiZjAwNThkYzQ4NmMxNDNiMjZkYzhmMmI5NjU2YjA5ODY4ZTAxOTA1MTdl)

<sub>ESP32-S3-DevKitC-1 vendor photo, shown as a controller-development reference only. [Product image source](https://shop.schukat.com/de/de/EUR/Espressif-Systems/ESP32-S3-DEVKITC-1-N8R8/p/81097) · [Espressif development-board information](https://www.espressif.com/en/products/devkits/esp32-devkitc/overview).</sub>

![NFC PCB antenna prototype reference](https://image.3001.net/images/20251013/1760365270_68ed0ad6a7aaa5e233bd2.jpg)

<sub>External NFC antenna PCB prototype reference using an ESP32-S3 and a planar loop. It is another maker's NFC hardware, not the LumiMate antenna design. [Source article](https://www.anquanke.com/post/id/312592).</sub>

---

## Project vision

LumiMate V2 is the next-generation smart-board platform. It expands beyond a chess-only board into a standalone system for chess, checkers, and future custom board games.

The central idea is simple: **the physical board owns the game**. The ESP32-S3 should maintain the board state, run the selected rules and local AI, control the LEDs, and save game data. A phone or PC browser is a screen and control surface—not the only place where the game exists.

LumiMate V2 is a separate hardware/software generation from [LumiChess V1](https://github.com/warmachine999/lumichess-v1).

## Engineering decision log

The current NFC reader and 64-coil switching component decisions are recorded in [docs/NFC_DESIGN_DECISION.md](docs/NFC_DESIGN_DECISION.md). First-pass geometry, antenna, selector, and LED calculations are in [docs/PREFAB_ENGINEERING_CALCULATIONS.md](docs/PREFAB_ENGINEERING_CALCULATIONS.md). ST AN6121 Rev. 2 states that its multi-antenna approach can support up to 84 antennas depending on antenna dimensions; LumiMate's exact 64-coil geometry and PCB layout still require full engineering verification. These documents are design checkpoints, not a fabrication release.

## Planned system architecture

~~~mermaid
flowchart TD
  A[Game pieces with NFC tags] --> B[PCB antenna array under squares]
  B --> C[NFC readers and antenna selection]
  C --> D[ESP32-S3 controller]
  D --> E[Local game rules and AI]
  D --> F[RGB square lighting]
  D --> G[MicroSD game storage]
  D <--> H[Local Wi-Fi interface]
  H <--> I[Phone or PC browser]
~~~

The browser may view the board, change settings, select a game, and send user actions. The ESP32-S3 remains responsible for the live board state and game calculations.

## Current design targets

| Subsystem | Current direction | Status |
|---|---|---|
| Main controller | ESP32-S3 | Selected platform |
| Programming | USB-C | Design target |
| Main electronics | One custom PCB | Architecture decision |
| Piece sensing | NFC tags in pieces | Under development |
| Antennas | PCB traces under the squares | Under development |
| Reader layout | One ST25R3916B reader with 64 individually switched coils | Engineering direction; full board verification pending |
| Board grid | 8 × 8 | Planned |
| Square pitch | 36 × 36 mm | Mechanical target |
| Playing area | 288 × 288 mm | Derived target |
| Lighting | RGB LEDs beneath squares | Planned |
| Storage | MicroSD | Planned |
| Games | Chess, Checkers, custom modes | Software roadmap |
| AI | Offline local engine | Research / implementation pending |
| Connectivity | Direct local browser connection; optional configured Wi-Fi | Architecture target |

These are project targets, not claims that a finished PCB, reader array, firmware, or AI engine has already been built and validated.

## One-board PCB strategy

The current architecture aims to keep the board electronics on **one main custom PCB**. The schematic and placement will be organized into functional blocks:

1. ESP32-S3 module and support circuitry.
2. USB-C programming and power input.
3. Power regulation and distribution for logic, NFC, storage, and LEDs.
4. NFC reader interfaces and antenna-selection circuitry.
5. The 64 PCB antenna loops under the board squares.
6. RGB LED outputs and their power distribution.
7. MicroSD interface.
8. Side expansion connectors and test points.

The PCB must be designed around the selected one-reader ST25R3916B architecture, 64 switched antenna branches, enclosure, piece tags, and final LED load. The 64-coil RF network remains a pre-fabrication engineering gate until matching, parasitics, coupling, and layout are reviewed.

## NFC and piece identification

The current mechanical direction places an NFC tag underneath each piece. Antenna traces are planned beneath the corresponding board squares.

Design questions that still need measured answers include:

- Antenna-to-tag distance through the final board surface.
- Coupling and cross-reading between adjacent antennas.
- Scan timing and the one-reader, 64-branch switching schedule.
- Read performance with the final piece base and any retention materials.
- Whether a metal insert changes read distance or reliability.
- How the firmware identifies a missing, unreadable, or unexpected tag.

Do not assume that a tag or antenna will work through the finished material stack until the final pieces and prototype board are tested.

## Offline-first software

The ESP32-S3 should own:

- NFC scanning and piece identification.
- The authoritative 8×8 board state.
- Chess and checkers rules.
- Local AI calculations.
- RGB square feedback and animations.
- MicroSD game logs and settings.
- The local browser API.

The browser should display and control the system. A browser disconnect must not stop a running game or erase the ESP32's authoritative board state.

## Power and validation priorities

Before a PCB release, measure and validate:

- Maximum LED current and power-distribution voltage drop.
- Logic-rail stability during LED and NFC activity.
- NFC antenna tuning and neighboring-square cross-reads.
- ESP32-S3 memory and processing headroom for the selected engine.
- MicroSD behavior during repeated writes and interrupted power.
- Connector orientation, thermal behavior, mechanical fit, and recovery access.

Run ERC and DRC, verify every footprint against its datasheet, inspect antenna keepouts and copper current paths, then review manufacturing outputs and the enclosure fit.

## Relationship to LumiChess V1

| Project | Identity |
|---|---|
| [LumiChess V1](https://github.com/warmachine999/lumichess-v1) | ESP32-WROOM-32U, reed-switch matrix, magnetic pieces, 64 RGB LEDs, physical chessboard |
| LumiMate V2 | ESP32-S3, one custom PCB, NFC piece identification, offline AI, multi-game platform |

Keep the firmware, pin maps, sensor design, and hardware assumptions separate.

## Project status

This repository is the V2 design and development home. The architecture and PCB requirements are documented. The final schematic, PCB layout, antenna array, firmware, local game engines, and full hardware validation remain development milestones.

## Project documents

- [System architecture](docs/ARCHITECTURE.md)
- [Component decision register](docs/COMPONENT_DECISION_REGISTER.md)
- [PCB design requirements](docs/PCB_DESIGN.md)
- [Validation plan](docs/VALIDATION_PLAN.md)
- [External reference images and credits](docs/REFERENCES.md)
- [Firmware roadmap](firmware/README.md)

## Image and source credits

- ESP32-S3-DevKitC-1 reference image: [Schukat product page](https://shop.schukat.com/de/de/EUR/Espressif-Systems/ESP32-S3-DEVKITC-1-N8R8/p/81097), with platform details from [Espressif](https://www.espressif.com/en/products/devkits/esp32-devkitc/overview).
- NFC antenna PCB prototype reference: [Anquanke article](https://www.anquanke.com/post/id/312592), credited by that source to hediandian.

These external references are included for context only. LumiMate V2 is an independent design and does not claim ownership of the pictured hardware.


## Engineering calculation checkpoints

- [Pre-fabrication engineering calculations](docs/PREFAB_ENGINEERING_CALCULATIONS.md)
- [Physical layout study](docs/PHYSICAL_LAYOUT_STUDY.md)

- [ESP32-S3 pin map](docs/ESP32_PIN_MAP.md)

- [PCB stack-up and manufacturing plan](docs/PCB_STACKUP_AND_MANUFACTURING.md)

- [NFC mutual-coupling model](docs/NFC_COUPLING_MODEL.md)

- [Software timing and board-state budget](docs/SOFTWARE_TIMING_AND_STATE.md)

- [Optional battery power calculations](docs/BATTERY_OPTION_CALCULATIONS.md)

- [Corrected 5 V USB-C and battery power architecture](docs/POWER_ARCHITECTURE_USB5V.md)
- [64-antenna NFC scaling decision](docs/NFC_64_ANTENNA_SCALING.md)
- [Configurable hardware and solder-jumper strategy](docs/CONFIGURABLE_HARDWARE_JUMPERS.md)
- [Engineering review checkpoint — 2026-12-05](docs/ENGINEERING_REVIEW_2026-12-05.md)


## Critical design errata

- [Critical design errata and fabrication release gates](docs/CRITICAL_DESIGN_ERRATA_AND_RELEASE_GATES.md) — supersedes any older unverified pinout, RF-switch, decoder-timing, antenna-matching, or power-path assumptions. **Do not order the PCB yet.**

# TR-2 Motor Controller v1

One board that drives every CAN motor and servo on **TR-2**, the rover TSUKUBA ROVER TEAM is building for the University Rover Challenge 2027 and the Tottori Rover Challenge 2027.

This board combines our CAN controller board and servo motor board into one PCB, and adds a CAN hub for RobStride motors. Manufactured and assembled by [PCBWay](https://www.pcbway.com/).

![Block diagram](docs/block_diagram.png)

## Overview

| Section | Microcontroller | What it does |
|---|---|---|
| CAN controller | STM32G474 | 3 CAN buses: CAN1 → motors M1–M4, CAN3 → motors M5–M8, CAN2 → rover CAN bus (RJ45) and the servo section. USB-C (CH340E) serial |
| Servo | STM32G431 | 4 servo channels with photocoupler isolation (TLP293-4). 24 V servo power up to 20 A via XT60 and a 20 A blade fuse. MR30 connectors. USB-C (CH340E) serial |
| RobStride CAN hub | – | One USB–CAN adapter to 6 RobStride motors. Separate ground, jumper-selectable 120 Ω termination |

## Board specification

- 2 layers, 140 × 75 mm, 1.6 mm, 1 oz copper
- Lead-free HASL, green solder mask
- Top-side assembly only
- The 24 V servo power plane is placed on both layers and stitched with 76 vias

## Files

| Path | Contents |
|---|---|
| `kicad/` | KiCad project (schematic: 3 sheets, PCB, custom footprints and 3D models) |
| `production/TR-2_MotorController_v1_gerber.zip` | Gerber and drill files |
| `production/bom.csv` | Bill of materials |
| `production/positions.csv` | Component placement |
| `docs/schematic.pdf` | Schematic (PDF) |
| `docs/block_diagram.png` | Block diagram |

Designed with KiCad 9.

## About us

TSUKUBA ROVER TEAM is a student team from Tsukuba, Japan, that designs and builds planetary rovers.

- Website: https://tsukuba-rover-team.com/
- Instagram: https://www.instagram.com/tsukuba_rover/
- X: https://x.com/TsukubaRover
- YouTube: https://www.youtube.com/@TsukubaRoverTeam

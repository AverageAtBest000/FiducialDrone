<div align="center">

# FiducialDrone

A drone flight-controller board designed from scratch: an STM32 to fly, an ESP32-P4 to see.

![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicadstudio&logoColor=white) ![STM32F405](https://img.shields.io/badge/STM32F405-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white) ![ESP32-P4](https://img.shields.io/badge/ESP32--P4-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Status in progress](https://img.shields.io/badge/Status_in_progress-D29922?style=flat-square) [![License GPL-3.0](https://img.shields.io/badge/License_GPL--3.0-blue?style=flat-square)](LICENSE)

</div>

## What it is

A custom drone circuit board, designed in KiCad, that splits the work across two processors:

| Job | Chip | Why |
| --- | --- | --- |
| Flight control | STM32F405 | A common, proven flight-controller chip |
| Vision | ESP32-P4 | Fast enough for image processing, such as finding fiducial markers |

Each processor gets its own 3.3 V supply, and the vision supply has its own enable pin.

## Progress

- [x] Power input and battery protection
- [x] 5 V buck converter and 3.3 V supplies (inductors, capacitors, feedback resistors)
- [ ] Wire up the STM32F405 and ESP32-P4
- [ ] PCB layout
- [ ] Order and assemble the board

## Files

```
PCB/
├── Drone.kicad_pro   KiCad project
├── Drone.kicad_sch   schematic
└── Drone.kicad_pcb   board layout
```

Open `PCB/Drone.kicad_pro` in KiCad 9 or later.

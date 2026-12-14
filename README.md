<p align="center">
  <img src="Images/AURALUX_Logo_Transparent.png" alt="AURALUX" width="650">
</p>


## Overview

AURALUX is a custom Ethernet-connected, audio-reactive lighting platform built around the STM32H743ZIT6. It is designed to translate real-time acoustic information into dynamic RGBW lighting effects using digital signal processing and deterministic LED timing.

The project combines a custom six-layer PCB, a digital MEMS microphone, a switched 5 V LED supply and an embedded networking interface. Hardware development is the current focus; firmware development and hardware validation will follow prototype assembly.

## Hardware

| Subsystem | Implementation |
| --- | --- |
| MCU | STM32H743ZIT6 (Arm Cortex-M7) |
| Ethernet | LAN8742A, 10/100BASE-T, RMII |
| Audio input | IM67D120A digital PDM MEMS microphone |
| External memory | S25FL064L, 64 Mbit (8 MiB) Quad-SPI NOR flash |
| LED interface | SK6812 RGBW, TIM1 PWM with DMA, 5 V level shifting |
| LED power | TPS22997 load switch, external regulated 5 V / 8 A supply budget |
| Logic power | TPS74201 3.3 V LDO |
| Debug | SWD/SWO ARM 10 pin and four discrete status LEDs |

## Planned firmware TODO

- PDM audio acquisition using DFSDM and DMA
- Real-time FFT and frequency-band analysis
- Audio-reactive and static RGBW lighting effects
- Ethernet networking and a web-based configuration interface

## Repository structure

```text
Auralux/
├── Hardware/
│   ├── Altium/          # Editable schematics, PCB and project files
│   ├── Datasheets/      # Component reference documents or links
│   └── Manufacturing/   # Revision-specific fabrication and assembly files
├── Firmware/
│   └── STM32CubeMX/     # MCU configuration (.ioc) TODO: Firmware
├── Documentation/       # Architecture, engineering notes and validation
├── Images/              # Logos, PCB renders and photographs
├── .gitignore
└── README.md
```

## Project status

ToDo:

-[x] Order PCB
-[ ] Write FW  
-[ ] Finish Documentation, Uploading Datasheets...

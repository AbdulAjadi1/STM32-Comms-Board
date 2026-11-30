# Custom STM32G474 Multi-Protocol Communications Board

A custom-designed 4-layer embedded communications board based on the STM32G474RET6 microcontroller, featuring industrial communication interfaces, differential analog inputs, controlled-impedance routing, and robust signal and power integrity practices.

---

<p align="center">
  <img src="documentation/images/STM32-Comms-Board.png" alt="STM32G474 Communications Board 3D Render" width="900">
</p>

## Overview

This project is a custom STM32-based hardware development platform supporting multiple communication protocols commonly used in embedded systems, industrial automation, and data acquisition.

The design emphasizes reliable communication, analog signal acquisition, ESD protection, flexible bus termination, manufacturability, and practical board-level engineering.

## Project Status

- ✅ Schematic design completed
- ✅ PCB placement and routing completed
- ⏳ Manufacturing and assembly
- ⏳ Hardware bring-up and interface validation

## KEY FEATURES:

- STM32G474RET6 ARM Cortex-M4 microcontroller
- USB 2.0 Full-Speed interface via USB-C
- CAN FD interface (TCAN1042V)
- RS-485 interface (THVD1450)
- SPI, I²C and UART interfaces
- Differential analog inputs for ADC measurements
- Selectable CAN FD and RS-485 bus termination
- ESD protection for external communication interfaces
- SWD programming and debugging interface
- USB DFU and USART bootloader support
- Selectable BOOT0 configuration
- External 8 MHz crystal
- General-purpose GPIO headers

## DESIGN GOALS:

- Follow STM32 hardware design guidelines
- Implement proper decoupling, grounding, and power distribution
- Maintain controlled-impedance routing for differential communication interfaces
- Minimize noise coupling between analog and digital circuits
- Implement robust industrial communication interfaces
- Ensure compatibility with low-cost PCB manufacturing and assembly

## POWER TREE:

**Input source:**

- 5 V USB-C

**Generated rails:**

- 3.3 V — MCU and digital peripherals
- VDDA — Ferrite bead-filtered analog supply

## PCB DESIGN DETAILS:

- 4-layer FR-4 PCB
- 1.6 mm board thickness
- Dedicated ground and power planes
- Ground via stitching
- Localized decoupling capacitor placement
- Differential analog signal routing
- Dedicated analog supply filtering and reference decoupling

**Layer stackup:**

- L1 — Signal
- L2 — Ground
- L3 — Power
- L4 — Signal

**Controlled-impedance routing targets:**

- USB 2.0 — 90 Ω differential ±10%
- CAN FD — 120 Ω differential ±10%
- RS-485 — 120 Ω differential ±10%

## INTENDED USE CASES:

- Industrial communication gateways
- CAN FD motor control and monitoring
- RS-485 Modbus communication
- Differential analog signal acquisition
- Embedded sensor interfacing
- Multi-protocol communication development and validation

## TOOLS USED:

- KiCad 10 — Schematic capture and PCB layout
- STM32CubeMX — MCU configuration
- STM32CubeIDE — Firmware development
- PCB Toolkit — Signal integrity calculations
- JLCPCB impedance calculator
- JLCPCB manufacturing and assembly tools
- Manufacturer datasheets and reference designs

---

## Author

Designed and documented by Abdul Ajadi

Electronics / Hardware Engineer

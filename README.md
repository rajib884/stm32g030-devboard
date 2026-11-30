# STM32G030 DevBoard

A compact **52 × 40 mm, four-layer STM32G030F6P6 development board** with USB-C power and serial, SWD debug, selectable 3.3 V / 4.7 V I/O headers, and labeled breakouts for I²C, SPI, UART, and ADC.

<p align="center">
  <img src="docs/board-top.png" alt="STM32G030 DevBoard top view" width="49%">
  <img src="docs/board-bottom.png" alt="STM32G030 DevBoard bottom view" width="49%">
</p>

<p align="center">
  <img src="docs/layer-L1-top.png" alt="L1 top copper" width="49%">
  <img src="docs/layer-L2-pwr.png" alt="L2 PWR plane" width="49%">
  <br>
  <img src="docs/layer-L3-gnd.png" alt="L3 GND plane" width="49%">
  <img src="docs/layer-L4-bottom.png" alt="L4 bottom copper" width="49%">
</p>

<p align="center"><sub>3D renders (top/bottom) and copper layer plots: L1 top, L2 PWR, L3 GND, L4 bottom</sub></p>

<p align="center">
  <a href="docs/STM32G030-DevBoard-schematic.pdf">Schematic PDF</a> ·
  <a href="docs/STM32G030-DevBoard-pcb.pdf">PCB PDF</a> ·
  <a href="docs/STM32G030-DevBoard-layers.pdf">Layer plots PDF</a> ·
  <a href="fabrication/">Fabrication notes</a>
</p>

## Overview

This is a small STM32G030 development board designed in Altium Designer. It can be powered from USB-C or a 12 V barrel jack, and combines the power stage with a CH340N USB-UART bridge, an SWD debug header, a reset button, and clearly labeled headers for the most useful peripherals.

The main MCU is an **STM32G030F6P6**: an Arm Cortex-M0+ running at up to 64 MHz with 32 KB of flash and 8 KB of SRAM in a 20-pin TSSOP package. The board runs from 3.3 V, while a separate 4.7 V rail is available on the I²C and UART headers for level compatibility.

The Altium project keeps the original name `STM32_DevKit`; the repository/product name is **STM32G030 DevBoard**.

## Highlights

- **STM32G030F6P6** — Arm Cortex-M0+, 64 MHz, 32 KB flash, 8 KB SRAM, TSSOP-20
- **USB-C + CH340N** USB-UART bridge with USBLC6-2 ESD protection
- **USB-C or 12 V DC input** — 12 V feeds an RY8310 4.7 V synchronous buck; RY6212 LDO provides 3.3 V
- **SWD header** and onboard reset button
- **I²C1 / I²C2** headers with 10 kΩ pull-ups and jumper-selectable 3.3 V / 4.7 V VCC
- **UART1** header with jumper-selectable 3.3 V / 4.7 V VCC
- **SPI1 / SPI2** breakout header
- **6 ADC channels** plus a separate 6-pin GND header
- Power, USB-VBUS, and UART TX/RX LEDs
- **52 × 40 mm**, four-layer PCB with dedicated power and ground planes
- Complete Altium source, schematic/PCB PDFs, and fabrication notes

## Headers and pinout

| Interface | Header | Signals |
|---|---|---|
| SWD | 4-pin | 3V3, SWCLK (PA14), SWDIO (PA13), GND |
| I²C1 | 4-pin | VCC (3.3 V / 4.7 V selectable), GND, SCL (PB7), SDA (PB9) |
| I²C2 | 4-pin | VCC (3.3 V / 4.7 V selectable), GND, SCL (PA11), SDA (PA12) |
| UART1 | 4-pin | VCC (3.3 V / 4.7 V selectable), GND, TX (PB3), RX (PB7) |
| SPI | 6-pin | SPI1: MOSI PA7, MISO PA6, SCK PA1<br>SPI2: MOSI PA4, MISO PB0, SCK PB7 |
| ADC | 6-pin + GND | PA0, PA1, PA4, PA5, PA6, PA7; separate 6-pin GND header |
| USB serial | USB-C | CH340N ↔ USART2 (PA2/PA3) |
| Power | CN1 / USB-C | 12 V DC barrel jack, or 5 V USB-C with the `USB_5V` jumper fitted |

> Pin names above are the schematic net labels. The 4.7 V rail is intended for the header VCC pins and I²C pull-ups; verify compatibility with the devices and MCU pins you connect before enabling it.

### I²C / UART voltage selection

Each I²C and UART header has a VCC pin that can be connected to either the **3.3 V** or **4.7 V** rail using the adjacent 2-pin jumpers. The I²C buses also have 10 kΩ pull-ups with **TAP** jumpers so the pull-ups can be disconnected when they are not wanted.

## Power

| Ref | Part | Function |
|---|---|---|
| CN1 | 5.5 × 2.1 mm barrel jack | 12 V DC input |
| U1 | RY8310 | Synchronous buck converter → 4.7 V |
| D1 | — | Backfeed-blocking diode between the buck rail (+4V7) and the system rail (+4V7D) |
| U2 | RY6212 | Low-noise LDO → 3.3 V |
| J1 | USB4105-GF-A-060 | USB-C connector |
| USB_5V | 2-pin jumper header | Connects USB-C VBUS to +4V7D when fitted |
| U3 | CH340N | USB-UART bridge |
| U5 | USBLC6-2SC6 | USB ESD protection |
| SW1 | Tactile switch | Reset |

**Power inputs:** the board can be powered from the **12 V barrel jack (CN1)** or from **USB-C**. To power it from USB-C, fit a shunt on the 2-pin `USB_5V` jumper, which connects VBUS to the `+4V7D` system rail. D1 isolates the buck output from that rail, so the two inputs can be connected at the same time without backfeeding the buck; in that case the rail runs from USB VBUS (≈5 V) rather than 4.7 V. Keep this in mind for anything powered from the 4.7 V header pins. LD1 indicates USB VBUS presence.

## Key components

| Ref | Part | Role |
|---|---|---|
| U4 | STM32G030F6P6 | Main microcontroller |
| U1 | RY8310 | 4.7 V buck converter |
| U2 | RY6212 | 3.3 V LDO |
| U3 | CH340N | USB-UART bridge |
| U5 | USBLC6-2SC6 | USB ESD protection |
| J1 | USB4105-GF-A-060 | USB-C receptacle |
| CN1 | 5.5 × 2.1 mm jack | 12 V power input |

## Repository layout

```text
.
├── hardware/        Altium project, schematics, PCB, OutJob
├── docs/            Schematic/PCB/layer PDFs and board renders
├── fabrication/     Fabrication notes and export instructions
├── LICENSE
└── README.md
```

## Opening the design

1. Install **Altium Designer 24.10.1** or newer.
2. Open [`hardware/STM32_DevKit.PrjPcb`](hardware/STM32_DevKit.PrjPcb).
3. The source documents are:
   - [`hardware/Power.SchDoc`](hardware/Power.SchDoc)
   - [`hardware/STM32_MCU.SchDoc`](hardware/STM32_MCU.SchDoc)
   - [`hardware/STM32_Dev.PcbDoc`](hardware/STM32_Dev.PcbDoc)
4. The OutJob is [`hardware/STM32_DevKit.OutJob`](hardware/STM32_DevKit.OutJob). Its paths are relative to the project, and its PDF output is configured for `../docs`.

The original integrated library is not included; the components are embedded in the schematic. Generated project logs, history, previews, and output folders are ignored by git.

## Fabrication

The board is **52 × 40 mm and four layers**:

| Layer | Function |
|---|---|
| L1 — Top | Components and signal routing |
| L2 — PWR | Split power plane: +12 V, +3.3 V, +4.7 V, and +4.7 V switched |
| L3 — GND | Ground plane |
| L4 — Bottom | Components and signal routing |

The stack uses a 1.6 mm FR-4 core, 2.8 mil prepregs, and 1 oz copper on all four layers. Confirm the final stackup, finished thickness, copper weight, and surface finish with your fabricator.

## Programming

- Connect an ST-Link (or compatible SWD probe) to the 4-pin SWD header.
- Use STM32CubeProgrammer, OpenOCD, or your preferred SWD tool.
- The USB-C port is a serial console through the CH340N, not a native USB connection to the MCU. The STM32G030F6P6 has no USB peripheral. With the `USB_5V` jumper fitted, USB-C also powers the board.
- Press **SW1** to reset the MCU.

## License

Released under the **MIT License**. See [`LICENSE`](LICENSE).

Copyright © 2026 rajib884.

The design is provided as-is. Verify schematic, layout, and fabrication outputs before manufacturing.

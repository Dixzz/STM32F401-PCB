# Custom USB Pendrive — STM32F401RET6

A self-contained USB Mass Storage Device built on a custom 2-layer PCB. Plugs directly into a PC USB port and appears as a removable drive. Designed end-to-end: firmware, schematic, PCB layout, and manufacturing files.

![Schematic](images/schematic.png)

---

## Project Overview

| Phase | Description | Status |
|-------|-------------|--------|
| **Phase 1** | USB Pendrive — Custom PCB with STM32F401 + microSD card | 🚧 PCB designed, pending fabrication |

This repository contains the USB Mass Storage PCB designs for pendrive functionality.

---

## Hardware

| Component | Part | Package |
|-----------|------|---------|
| **MCU** | STM32F401RET6 | LQFP-64 |
| **Storage** | microSD card | TF-CARD-9P socket |
| **Interface** | USB 2.0 Full-Speed Device | USB-A male connector |
| **Power** | AMS1117-3.3 LDO | SOT-223 |
| **Clock** | 25 MHz crystal | HC-49S |
| **Debug** | SWD header (4-pin) | 2.54mm |
| **Recovery** | UART bootloader pads | PA9/PA10 + BOOT0 |

### Pinout

#### SD Card (SDIO 4-bit Mode)
| SDIO Signal | STM32 Pin | TF Card Pin |
|-------------|-----------|-------------|
| SDIO_D0 | PC8 | DAT0 (pin 7) |
| SDIO_D1 | PC9 | DAT1 (pin 8) |
| SDIO_D2 | PC10 | DAT2 (pin 1) |
| SDIO_D3 | PC11 | DAT3 (pin 9) |
| SDIO_CLK | PC12 | CLK (pin 5) |
| SDIO_CMD | PD2 | CMD (pin 2) |

#### USB
| USB Signal | STM32 Pin | USB-A Pin |
|------------|-----------|-----------|
| USB_DM | PA11 | D- (pin 2) |
| USB_DP | PA12 | D+ (pin 3) |
| VBUS | — | 5V (pin 1) |
| GND | — | GND (pin 4) |

#### SWD Programming
| SWD Header | STM32 Pin |
|------------|-----------|
| VDD (pin 1) | 3.3V |
| SWDIO (pin 2) | PA13 |
| GND (pin 3) | GND |
| SWCLK (pin 4) | PA14 |

#### UART Bootloader Recovery
| Signal | STM32 Pin |
|--------|-----------|
| USART1 TX | PA9 |
| USART1 RX | PA10 |
| BOOT0 | Jumper to 3.3V for bootloader mode |

---

## PCB Layout

**2-layer board, 1.6mm thickness, LQFP-64 footprint.**

![PCB Top](images/top.png)
![PCB Bottom](images/bottom.png)
![3D Top](images/3d_top.png)
![3D Bottom](images/3d_bottom.png)

---

## Firmware Stack

| Layer | Component | Description |
|-------|-----------|-------------|
| **Application** | USB MSC + FatFs | Presents SD card as USB drive |
| **Middleware** | STM32 USB Device Library | Mass Storage Class |
| **Middleware** | FatFs R0.12c | exFAT support for large cards |
| **HAL** | STM32F4 HAL | SDIO, USB OTG FS, SPI |
| **Bootloader** | AN3155 UART Protocol | Firmware recovery without SWD |

### Firmware Features
- USB 2.0 Full-Speed (12 Mbps) Mass Storage Device
- exFAT/FAT32 file system support
- SDIO 4-bit mode for SD card access
- UART bootloader for field firmware updates

## Bill of Materials

| # | Component | Value | Qty |
|---|-----------|-------|-----|
| 1 | STM32F401RET6 | — | 1 |
| 2 | TF-CARD-9P socket | — | 1 |
| 3 | AMS1117-3.3 LDO | — | 1 |
| 4 | USB-A male connector | — | 1 |
| 5 | 25 MHz crystal | — | 1 |
| 6 | Capacitor | 20pF | 2 |
| 7 | Capacitor | 2.2µF (VCAP) | 1 |
| 8 | Capacitor | 0.1µF | 4 |
| 9 | Resistor | 10kΩ | 1 |
| 10 | SWD header | 4-pin | 1 |

See [bom.xlsx](bom.xlsx) for LCSC part numbers.

---

## Manufacturing

1. Upload `gerber.zip` to [JLCPCB](https://jlcpcb.com)
2. Use `bom.xlsx` to order components from [LCSC](https://lcsc.com)
---

## What's Next

- [ ] PCB fabrication and assembly
- [ ] USB enumeration test
- [ ] SD card read/write benchmarks over SDIO
- [ ] Enclosure design (3D printed case)
# AD9959 4-Channel 500MSPS DDS Signal Generator Module

![AD9959 Module](board.jpg)

An independently designed, bench-tested 4-channel Direct Digital Synthesizer (DDS) module built around the **Analog Devices AD9959** (500 MSPS, 10-bit DACs) by **Datatime**.

> **Disclaimer:** This module is independently designed and manufactured by Datatime. It is not an official Analog Devices product and is not affiliated with or endorsed by Analog Devices, Inc.

🛒 **Available on Tindie:** [Tindie Link](https://www.tindie.com/products/45371/)
---

## Key Features
* **4 Independent, Phase-Coherent Channels:** Fine tuning of frequency, phase, and amplitude across CH0–CH3.
* **Symmetrical RF Layout:** Edge-mount SMA connectors with generous ground-plane via stitching to minimize crosstalk and spurious noise.
* **Onboard Output Conditioning:** Dedicated multi-stage LC low-pass filter and active buffering/amplification stage on every channel.
* **Clean Power & Clock:** +5V DC barrel jack input with onboard LC filtering, low-noise LDO regulation (`+1.8V_PG` test point), and an onboard **25.000 MHz** crystal oscillator.
* **Rugged Control Interface:** 16-pin (2×8) shrouded IDC header with **49.9Ω series damping resistors** on digital lines to keep signal edges clean.

---

## Quick Specifications
| Parameter | Value |
| :--- | :--- |
| **Core IC** | Analog Devices AD9959 (4-Ch, 10-bit DAC, up to 500 MSPS) |
| **Onboard Reference Clock** | 25.000 MHz crystal oscillator |
| **RF Outputs** | 4× SMA connectors (CH0–CH3) with onboard LC low-pass filters |
| **Control Interface** | 16-pin (2×8) shrouded IDC header (SPI, 3.3V logic) |
| **Power Supply** | +5V DC via 5.5×2.1mm barrel jack (center positive) |
| **Dimensions** | 99.8mm × 57.6mm |

---

## Control Header Pinout (16-Pin Shrouded IDC)
All control signals are clearly labeled on the PCB silkscreen next to the 2×8 IDC header:

* **SPI & Control:** `CS`, `SCK`, `UPD` (I/O Update), `RST` (Reset)
* **Serial Data (Single/2-bit/4-bit modes):** `SD0`, `SD1`, `SD2`, `SD3`
* **Profile Select:** `PS0`, `PS1`, `PS2`, `PS3`
* **Ground / Reference:** *(Connect GND between your MCU/FPGA and the module)*

*(Note: Refer to the PCB silkscreen for exact pin positions. Logic level is 3.3V.)*

---

## Quick Start
1. **Power:** Connect a **+5V DC** bench power supply using the included DC-to-bare-wire pigtail cable (Red = `+5V`, Black = `GND`).
2. **Control:** Connect your MCU or FPGA (STM32, Arduino, Raspberry Pi, Zynq, etc.) to the 16-pin header using the included straight-through IDC ribbon cable.
3. **RF Output:** Connect CH0–CH3 SMA outputs to your oscilloscope, spectrum analyzer, or target circuit (50Ω load recommended).
4. **Programming:** Configure the AD9959 registers over SPI per the [AD9959 Datasheet](https://www.analog.com/en/products/ad9959.html) and pulse `UPD` to latch frequency/phase/amplitude updates.

---

## Package Contents
* 1× AD9959 4-Channel 500MSPS DDS Module
* 1× DC Barrel Plug to Bare Wire Pigtail Cable (5.5×2.1mm)
* 1× 16-Pin (2×8) Straight-Through IDC Ribbon Cable

---

## Support
If you have any questions about wiring, SPI configuration, or using the board, please feel free to reach out via **Tindie Messaging** on my store page for the fastest response.

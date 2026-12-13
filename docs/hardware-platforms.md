
# Hardware Platforms

## 1. Overview

This document describes the FPGA development platforms
used throughout this portfolio.

It provides information about the hardware specifications,
development environments, configuration requirements
and platform-specific considerations.

The purpose is to document the hardware environment
used for project development and enable designs to be
reproduced across supported FPGA platforms.

---

## 2. Hardware Inventory

This portfolio uses multiple FPGA development platforms.

| Platform | FPGA Device | Manufacturer | Status |
|---|---|---|---|
| ICEBreaker | iCE40UP5K | 1BitSquared | Available |
| Basys 3 | XC7A35T-1CPG236C | Digilent | Available |
| DE10-Lite | 10M50DAF484C7G | Terasic | Available |
| DE25-Nano | A5EB013BB23BE4SR1 | Terasic | Available |
| Kria Kr260 | XCK26-C | Xilinx | Available |

Detailed specifications for each platform are
documented in the following sections.

---

## 3. Development Environments

### 3.1 Vivado

Used for:
- RTL development
- Functional simulation
- Synthesis
- Implementation
- Timing analysis
- Bitstream generation
- Hardware programming

Version: 2025.2

### 3.2 Quartus Prime

Used for:
- RTL development
- Synthesis
- Fitting and implementation
- Timing analysis
- Device programming

Version: 16.1

### 3.3 Quartus Prime Pro

Used for:
- RTL development
- Synthesis
- Fitting and implementation
- Timing analysis
- Device programming

Version: 25.3.1

### 3.4 Apio

Used for:
- RTL development
- Functional simulation
- Build
- Hardware upload

version: 0.1.8

### 3.4 Additional Tools

| Tool | Purpose |
|---|---|
| Questa / ModelSim | RTL simulation |
| Verilator | RTL simulation and linting |
| GTKWave | Waveform inspection |

---

## 4. Platform Specifications

### 4.1 Platform 1: ICEBreaker

**Manufacturer:** 1BitSquared

**FPGA Device:** iCE40UP5K

**FPGA Family:** iCE40

**Development Tool:** Apio

#### Hardware Specifications

| Specification | Value |
|---|---|
| FPGA device | iCE40UP5K |
| Logic resources | 5280 Logic Cells (4-LUT + Carry + FF) |
| Block RAM | 128 KBit Dual-Port Block RAM |
| DSP resources | 8 DSPs (16x16 multiply + 32 bit accumulate) |
| Clock sources | 12 MHz XTAL oscillator, 10 KHz internal, 48 MHz internal |
| External memory | 1 MBit (128 KB) Single-Port RAM |
| Communication interfaces | UART |
| Expansion interfaces | Pmod |

#### Available Interfaces

- RGB LED
- UART
- LED
- Clock Pin
- Push Button
- Pmod

#### Clock Configuration

|Clock Frequency|Source|Management|
|---|---|---|
| 12 MHz | External | PLL |
| 10 KHz | Internal | None |
| 48 MHz | Internal | None |

#### Pin Constraints

Platform-specific pin assignments and timing
constraints are stored within the relevant project.

---

### 4.2 Platform 2: Basys 3

**Manufacturer:** Digilent

**FPGA Device:** XC7A35T-1CPG236C

**FPGA Family:** Artix-7

**Development Tool:** Vivado

#### Hardware Specifications

| Specification | Value |
|---|---|
| FPGA device | XC7A35T-1CPG236C |
| Logic resources | 33,280 logic cells in 5200 slices (each slice contains four 6-input LUTs and 8 flip-flops) |
| Block RAM | 1,800 Kbits of fast block RAM |
| DSP resources | 90 DSP slices |
| Clock sources | onboard 100 MHz oscillator |
| External memory | None |
| Communication interfaces | UART, JTAG, HID |
| Expansion interfaces | Pmod |

#### Available Interfaces

- LED
- Pmod
- XADC Pmod
- Four digit 7-segment display
- Slide switch
- Pushbutton
- USB Host
- VGA
- Shared UART/JTAG USB

#### Clock Configuration

|Clock Frequency|Source|Management|
|---|---|---|
| 100 MHz | Internal | PLL |

#### Pin Constraints

Platform-specific pin assignments and timing
constraints are stored within the relevant project.

---

### 4.3 Platform 3: DE10-Lite

**Manufacturer:** Terasic

**FPGA Device:** 10M50DAF484C7G

**FPGA Family:** Max 10

**Development Tool:** Quartus Prime

#### Hardware Specifications

| Specification | Value |
|---|---|
| FPGA device | 10M50DAF484C7G |
| Logic resources | 50K programmable logic elements |
| Block RAM | 50K programmable logic elements |
| DSP resources | 144 18 × 18 Multiplier |
| Clock sources | 2x 50 MHz external, 10 MHz external ADC, ~55-116 MHz uncalibrated internal |
| External memory | 64MB SDRAM, x16 bits data bus |
| Communication interfaces | JTAG |
| Expansion interfaces | 2x20 GPIO Header, Arduino Uno R3 Connector, including six ADC channels |

#### Available Interfaces

- GPIO
- Arduino Uno R3 Connector w/ ADC
- VGA
- LED
- Slide switch
- Pushbutton
- 7-segment display
- JTAG USB

#### Clock Configuration

|Clock Frequency|Source|Management|
|---|---|---|
| 2x50 MHz | External | PLL |
| 10 MHz | External | PLL |
| ~55-116 MHz | Internal | None |

#### Pin Constraints

Platform-specific pin assignments and timing
constraints are stored within the relevant project.

---

### 4.4 Platform 4: DE25-Nano

**Manufacturer:** Terasic

**FPGA Device:** A5EB013BB23BE4SR1

**FPGA Family:** Agilex 5

**Development Tool:** Quartus Prime Pro

#### Hardware Specifications

| Specification | Value |
|---|---|
| FPGA device | A5EB013BB23BE4SR1 |
| Logic resources | 138K programmable logic elements |
| Block RAM | 8.42 Mbit embedded memory |
| DSP resources | 376 18-bit ×19-bit multipliers |
| Clock sources | 3x 50 MHz external, 25 MHz external for HPS, 2x 166.666MHz external for LPDDR4 |
| External memory | 128MB (32M×16) SDRAM on FPGA, 1GB (2×16M×32) LPDDR4 on shared HPS and FPGA, Micro SD card socket on HPS |
| Communication interfaces | UART, JTAG, SPI, Ethernet, I2C |
| Expansion interfaces | Two 40-pin DE-GPIO expansion headers, One 10-pin ADC input header |

#### Available Interfaces

- GPIO
- UART/JTAG USB
- SPI ADC
- I2C HDMI
- MIPI
- Button
- Switch
- LED
- Accelerometer
- Temperature sensor

#### Clock Configuration

|Clock Frequency|Source|Management|
|---|---|---|
| 3x50 MHz | External | PLL |
| 25 MHz | External | None |
| 2x166.666MHz | External | PLL |

#### Pin Constraints

Platform-specific pin assignments and timing
constraints are stored within the relevant project.

---

### 4.5 Platform 5: Kria Kr260

**Manufacturer:** Xilinx

**FPGA Device:** XCK26-C

**FPGA Family:** Ultrascale+ MPSOC

**Development Tool:** Vivado

#### Hardware Specifications

| Specification | Value |
|---|---|
| FPGA device | XCK26-C  |
| Logic resources | 256K System logic cells  |
| Block RAM | 144 Block RAM blocks, 64 UltraRAM blocks |
| DSP resources | 1.2K DSP slices |
| Clock sources | 100 MHz internal, 33.33 MHz external, 32.768 kHz external, 2x 25 MHz external, 156.25 MHz external, 74.25 MHz external |
| External memory | 4GB (4 x 512Mb x 16 bit) |
| Communication interfaces | Ethernet, SFP+, UART, JTAG |
| Expansion interfaces | Raspberry Pi HAT, Pmod |

#### Available Interfaces

- Ethernet
- SFP+
- UART/JTAG USB
- USB
- Display Port
- Pmod
- SLVS-EC

#### Clock Configuration

|Clock Frequency|Source|Management|
|---|---|---|
| 100 MHz | Internal | PLL/MMCM |
| 33.33 MHz | External | PLL/MMCM |
| 32.768 kHz | External | PLL/MMCM |
| 25 MHz | External | PLL/MMCM |
| 25 MHZ | External | None |
| 156.25 MHz | External | None |
| 74.25 MHz | External | None |

#### Pin Constraints

Platform-specific pin assignments and timing
constraints are stored within the relevant project.

---

## 5. Project Usage

The following table identifies which hardware platforms
are used for the projects in this portfolio.

| Project | Platform 1 | Platform 2 |
|---|---|---|
| UART Controller | ICEBreaker | Basys 3 |
| FIFO Buffer | ICEBreaker | DE10-Lite |
| VGA Controller | Basys 3 | DE10-Lite |
| RISC-V Processor | Basys 3 | DE10-Lite |
| DSP Accelerator | Kria kr260 | DE25-Nano |
| Neural Network Accelerator | Kria kr260 | DE25-Nano |


---

## 6. Platform-Specific Considerations

Document differences between platforms, including:

- Clock frequencies
- Reset polarity
- Available memory resources
- DSP block capabilities
- I/O voltage requirements
- Pin assignment differences
- Supported IP cores
- Timing constraints

---

## 7. Programming and Debugging

Document the methods used to configure and debug
the FPGA platforms.

Examples:
- JTAG programming
- Bitstream generation
- Integrated Logic Analyzer (ILA)
- Signal Tap
- UART-based debugging
- External logic analyser

---

## 8. References

Links to each platform's documentation:
- icebreaker-fpga (no date) icebreaker, Codeberg.org. Available at: https://codeberg.org/icebreaker-fpga/icebreaker (Accessed: 13 December 2026).
- Basys 3 Reference Manual - Digilent Reference (no date). Available at: https://digilent.com/reference/programmable-logic/basys-3/reference-manual (Accessed: 13 December 2026).
- Technologies, T. (no date) Terasic - DE Boards - MAX - DE10-Lite Development and Education Board. Available at: https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=234&No=1021&PartNo=4#contents (Accessed: 13 December 2026).
- Technologies, T. (no date) Terasic - DE Boards - Agilex - DE25-Nano Development and Education Board. Available at: https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=115&No=1384&PartNo=4#contents (Accessed: 13 December 2026).
- Kria™ KR260 Robotics Starter Kit (2022). Available at: https://www.mouser.co.uk/xilinx-kria-kr260-kit (Accessed: 13 December 2026).
- Finding Additional Documentation • Vivado Design Suite User Guide: Designing with IP (UG896) • AMD Technical Information Portal (no date). Available at: https://docs.amd.com/r/2025.2-English/ug896-vivado-ip/Finding-Additional-Documentation (Accessed: 13 December 2026).
- Quartus Prime Software User Guides | Altera (no date). Available at: https://www.altera.com/developers/software/quartus-user-guides (Accessed: 13 December 2026).
- ‘FPGAwars/apio’ (2026). FPGAwars. Available at: https://github.com/FPGAwars/apio (Accessed: 13 December 2026).

# Overview
The HiFive1 is a RISC-V based, open-source CPU, Arduino compatible development kit.  This board features the Freedom 310 CPU from SiFive, the first commercially available RISC-V System on Chip.

![](https://www.sifive.com/assets/images/products/hifive1/hifive1-tilted-view.png)


# Documentation 

## HiFive1 Features & Specifications
* Microcontroller: SiFive Freedom E310 (FE310)
* * SiFive E31 RISC-V Core
* * Architecture: 32-bit RV32IMAC
* * Speed: 320+ MHz
* * Performance: 1.61 DMIPs/MHz, 2.73 Coremark/MHz
* * Memory: 16 KB Instruction Cache, 16 KB Data Scratchpad
* * Other Features: Hardware Multiply/Divide, Debug Module, Flexible Clock Generation with on-chip oscillators and PLLs
* Operating Voltage: 3.3 V and 1.8 V
* Input Voltage: 5 V USB or 7-12 VDC Jack
* IO Voltages: Both 3.3 V or 5 V supported
* Digital I/O Pins: 19
* PWM Pins: 9
* SPI Controllers/HW CS Pins: 1/3
* External Interrupt Pins: 19
* External Wakeup Pins: 1
* Flash Memory: 128 Mbit Off-Chip (ISSI SPI Flash)
* Host Interface (microUSB): Program, Debug, and Serial Communication
* Dimensions: 68 mm x 51 mm
* Weight: 22 g

[Where to Buy](https://www.sifive.com/products/hifive1/)

[HiFive1 Getting Started Guide](https://www.sifive.com/documentation/boards/hifive1/hifive1-getting-started-guide/)

[HiFive1 Schematics](https://www.sifive.com/documentation/boards/hifive1/hifive1-schematics/)

[Freedom FE310 Manual](https://www.sifive.com/documentation/chips/freedom-e310-g000-manual/)

[Freedom FE310 Datasheet](https://www.sifive.com/documentation/chips/freedom-e310-g000-datasheet/)

## Setup and Build instructions for HiFive1 RIOT Build on Windows

* Follow steps for RIOT builds on Windows: https://github.com/RIOT-OS/RIOT/wiki/Build-RIOT-on-Windows-OS
* Download latest RISC-V GCC tools for Windows: https://github.com/gnu-mcu-eclipse/riscv-none-gcc/releases
* Download latest RISC-V OpenOCD tools for Windows: https://github.com/gnu-mcu-eclipse/openocd/releases/
* Place RISC-V GCC tools in riscvgcc\ folder
* Place OpenOCD tools in openocd\ folder
* Add to PATH environment variable the full directory paths to riscvgcc\bin and openocd\bin
* Clone RIOT repository to a local folder
* Open Mintty window and cd to /_drive_/_path_/RIOT/examples/default
* Build the application:  make BOARD=hifive1





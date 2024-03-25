See https://www.riot-os.org/boards.html

The following table lists the platforms currently supported by RIOT:


| Board | Supplier | MCU (cpu) | Radio | Family | Vendor | Status |Maintainer|
|-------|----------|-----------|-------|--------|--------|--------|----------|
| [native](https://github.com/RIOT-OS/RIOT/wiki/Board:-native) | RIOT | Linux/OSX on x86 | Ethernet/tap | [native](https://github.com/RIOT-OS/RIOT/wiki/Family:-native) | n/a | full support |[Ludwig Ortmann](https://github.com/LudwigOrtmann)|
| [IoT-LAB M3 node (FIT)](https://github.com/RIOT-OS/RIOT/wiki/Board:-IoT-LAB_M3) | HiKoB | STM32F103RE | Atmel AT86RF231 | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | partly supported ||
| [Samr21-xpro](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Samr21-xpro) | Atmel / various | ATSAMR21G18A | Atmel AT86RF233 | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Atmel | full support |[bapclenet](https://github.com/bapclenet)|
| [arduino-due](https://github.com/RIOT-OS/RIOT/wiki/Board:-Arduino-Due) | Arduino | SAM3X8E | n/a | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Atmel | full support |[Peter Kietzmann](https://github.com/PeterKietzmann)|
| HiKoB Fox | HiKoB | STM32F103RE | Atmel AT86RF231 | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | full support ||
| [UDOO](https://github.com/RIOT-OS/RIOT/wiki/Board:-UDOO) | UDOO | SAM3X8E | n/a | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Atmel | basic support ||
| [CC2538DK](https://github.com/RIOT-OS/RIOT/wiki/Board:-CC2538DK) | TI | CC2538 | n/a | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | TI | basic support ||
| [OpenMote](https://github.com/RIOT-OS/RIOT/wiki/Board:-OpenMote) | OpenMote | CC2538 | n/a | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | TI | basic support ||
| [stm32f0discovery](https://github.com/RIOT-OS/RIOT/wiki/Board:-STM32F0discovery) | STM | STM32F051R8 | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | good support |[Hauke Petersen](https://github.com/haukepetersen)|
| [stm32f3discovery](https://github.com/RIOT-OS/RIOT/wiki/Board:-STM32F3discovery) | STM | STM32F303VC | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | good support |[Hauke Petersen](https://github.com/haukepetersen)|
| [stm32f4discovery](https://github.com/RIOT-OS/RIOT/wiki/Board:-STM32F4discovery) | STM | STM32F407VG | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | good support |[Peter Kietzmann](https://github.com/PeterKietzmann)|
| [pca10000](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-nrf51822) | Nordic | NRF51822QFAA | BLE | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Nordic | radio support missing |[Hauke Petersen](https://github.com/haukepetersen)|
| [pca10005](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-nrf51822) | Nordic | NRF51822QFAA | BLE | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Nordic | radio support missing |[Hauke Petersen](https://github.com/haukepetersen)|
| [Mulle](https://github.com/RIOT-OS/RIOT/wiki/Board:-Mulle) | (Eistec) | MK60DN512VLL10 | AT86RF212B | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Freescale | LPM in progress |[Joakim Gebart](https://github.com/gebart)|
| [PhyWAVE Board pba-d-01-kw2x](https://github.com/RIOT-OS/RIOT/wiki/Board:-Phytec-phyWAVE-KW22) | Phytec GmbH | MKW2x family | internal | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Freescale | LPM in progress |[Johann Fischer](https://github.com/jfischer-phytec-iot)|
| [yunjia-nrf51822](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-yunjia-nrf51822) | Yunjia/ebay | NRF51822QFAA | BLE | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Nordic | radio support missing |[Hauke Petersen](https://github.com/haukepetersen)|
| [Arduino Mega2560](https://github.com/RIOT-OS/RIOT/wiki/Board:-Arduino-Mega2560) |Arduino / others | ATmega2560 | n/a | AVR/[ATmega](https://github.com/RIOT-OS/RIOT/wiki/Family:-ATmega) | Atmel | LPM/SPI missing ||
| [STM32 Nucleo32-F031](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo32-F031) |STM | STM32F031K6 | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/abadie)|
| [STM32 Nucleo32-F042](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo32-F042) |STM | STM32F042K6 | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Vincent Dupont](https://github.com/vincent-d)|
| [STM32 Nucleo32-F303](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo32-F303) |STM | STM32F303K8 | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/abadie)|
| [STM32 Nucleo-F030](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo-F030) |STM | STM32F030R8 | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/abadie)|
| [STM32 Nucleo-F070](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Nucleo-F070) |STM | STM32F070RB | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo-F072](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-Nucleo-F072) |STM | STM32F072RB | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing ||
| [STM32 Nucleo-F091](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo-F091) |STM | STM32F091RC | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Hauke Petersen](https://github.com/haukepetersen)|
| [STM32 Nucleo-F103](https://github.com/RIOT-OS/RIOT/wiki/Board:-Nucleo-F103) |STM | STM32F103RB | n/a | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing ||
| [STM32 Nucleo-F302](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f302) |STM | STM32F302R8 | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo-F303](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f303) |STM | STM32F303RE | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Kaspar Schleiser](https://github.com/kaspar030)|
| [STM32 Nucleo-F334](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f334) |STM | STM32F334R8 | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Kaspar Schleiser](https://github.com/kaspar030)|
| [STM32 Nucleo-F401](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f401) |STM | STM32F401RE | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing ||
| [STM32 Nucleo-F410](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f410) |STM | STM32F410RB | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo-F411](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f411) |STM | STM32F411RE | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo-F446](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-f446) |STM | STM32F446RE | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo-L476](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo-l476) | STM | STM32L476xx | n/a | [ ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | [LPM in Alpha](https://github.com/josephnoir/riot/tree/topic/pm-nucleo-l476) | |
| [STM32 Nucleo144-F207](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo144-f207) |STM | STM32F207ZG | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Vincent Dupont](https://github.com/vincent-d)|
| [STM32 Nucleo144-F413](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo144-f413) |STM | STM32F413ZH | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Vincent Dupont](https://github.com/vincent-d) |
| [STM32 Nucleo144-F429](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo144-f429) |STM | STM32F429ZI | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| [STM32 Nucleo144-F446](https://github.com/RIOT-OS/RIOT/wiki/Board:-nucleo144-f446) |STM | STM32F446ZE | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | LPM missing |[Alexandre Abadie](https://github.com/aabadie)|
| msb-430 | FU Berlin | MSP430x16x | cc1020 | MSP430 | TI | partly supported ||
| msb-430h | FU Berlin | MSP430x16x | cc1100 | MSP430 | TI | basic support ||
| chronos | TI | CC430 | cc1100 | MSP430 | TI | basic support ||
| telosb | Memsic | MSP430x16x | cc2420 | MSP430 | TI | basic support ||
| wsn430-v1_3b | INRIA | MSP430x16x | cc1100 | MSP430 | TI | basic support ||
| wsn430-v1_4 | INRIA | MSP430x16x | cc2420 | MSP430 | TI | basic support ||
| [Z1](https://github.com/RIOT-OS/RIOT/wiki/Board:-Zolertia-Z1) | (Zolertia) | MSP430x16x | cc2420 | MSP430 | TI | basic support ||
| [RE-Mote](https://github.com/RIOT-OS/RIOT/wiki/Board:-Zolertia-remote) | Zolertia | CC2538 | CC2538 / CC1200 | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | TI | partly supported ||
| avsextrem | FU Berlin | LPC2387 | cc1100 | [ARM7](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | baisc support ||
| [msba2](https://github.com/RIOT-OS/RIOT/wiki/Board:-MSBA2) | FU Berlin | LPC2387 | cc1100 | [ARM7](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | basic support ||
| pttu | ? | LPC2387 | cc1100 | [ARM7](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | ? |
| [mbed_lpc1768](https://github.com/RIOT-OS/RIOT/wiki/Board:-mbed_lpc1768) | embed | LPC1768 | ethernet (on die) | [ARM Cortex-M3](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | partly supported ||
| [SODAQ-autonomo](https://github.com/RIOT-OS/RIOT/wiki/Board:-sodaq-autonomo) | SODAQ | ATSAMD21J18A | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Atmel | basic support |[keestux](https://github.com/keestux) |
| [Arduino Zero](https://github.com/RIOT-OS/RIOT/wiki/Board:-arduino-zero) | Arduino / Genuino | ATSAMD21G18A | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Atmel | basic support | |
| [micro:bit](https://github.com/RIOT-OS/RIOT/wiki/Board%3A-micro%3Abit) | BBC | nRF51822 | BLE | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Nordic | good support |[Hauke Petersen](https://github.com/haukepetersen)|

Where the supplier is in brackets it is no longer available.
Additionally there are a number of platforms for which support is planned or currently in progress:

| Board | Supplier | MCU (cpu) | Radio | Family | Vendor | Status |
|-------|----------|-----------|-------|--------|--------|--------|
| betty | various suppliers | LPC2220 | cc1100 | [ARM7](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | NXP | planned |
||
| f4vil | FU Berlin | STM32F415RG | ? | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | STM | in progress |
||
| [XMC2Go](https://github.com/RIOT-OS/RIOT/wiki/Board:-XMC2Go) | Infineon | xmc1100-64 | n/a | [ARM Cortex-M0](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Infineon | progress stalled |
| [Teensy 3.1](http://www.pjrc.com/teensy/teensy31.html) | PJRC | MK20DX256VLH7 | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Freescale | in progress |
| [mchck](https://github.com/RIOT-OS/RIOT/wiki/Board:-mchck) | mchck | MK20DX32VLF5 | n/a | [ARM Cortex-M4](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM) | Freescale | in progress |
| [HiFive1](https://github.com/RIOT-OS/RIOT/wiki/Board:-HiFive1) | SiFive | FE-310 (RISC V) | n/a | [RISC V](https://github.com/RIOT-OS/RIOT/wiki/Family:-RISCV) | SiFive | mostly working |

## Deprecated 

The following is a list of boards whose integration process or support were removed from RIOT.

| Board | Supplier | MCU (cpu) | Radio | Family | Vendor | Status |
|-------|----------|-----------|-------|--------|--------|--------|
| [galileo](https://github.com/RIOT-OS/RIOT/wiki/Board:-Intel-Galileo) | Intel | quark | IEEE 802.3 | x86 | Intel | Board officially discontinued  |

---

"Supplier" denotes a source for purchasing, "Vendor" is the MCU manufacturer (i.e. the source for data sheets).
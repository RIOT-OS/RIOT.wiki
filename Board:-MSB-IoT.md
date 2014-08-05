## Overview

The MSB-IoT was developed at FU Berlin and is based on a STM32F415RG MCU. For a quick getting started guide you can stick to the steps explained on [this page](https://github.com/RIOT-OS/RIOT/wiki/Getting-started-with-STM32F%5B0%7C3%7C4%5Ddiscovery-boards). Just make sure to use "msbiot" as the respective board name.

## Hardware

### MCU
| MCU 		| STM32F415RG		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M4 	|
| Vendor	| ST Microelectronics	|
| RAM		| 192Kb (128Kb RAM + 64Kb CCMRAM)	|
| Flash		| 1024Kb				|
| Frequency	| up to 168MHz |
| FPU		| yes				|
| Timers	| 14 (12x 16bit, 2x 32bit [TIM2 + TIM5])	|
| ADCs		| 3x 12-bit (16 channel)			|
| UARTs		| 6 (4 USART, 2 UART) 				|
| SPIs		| 3					|
| I2Cs		| 3 				|
| Vcc		| 1.8V - 3.6V			|
| Datasheet 	| [Datasheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00035129.pdf) |
| Reference Manual | [Reference Manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/reference_manual/DM00031020.pdf) |
| Programming Manual | [Programming Manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/programming_manual/DM00046982.pdf) |

### RIOT pin mapping

Please refer to [this document](https://docs.google.com/spreadsheets/d/1RLn1j5h7VIQ1zezRs5Z3A7SYCMvEukHaKjhcsyrDz6g/pubhtml) for the RIOTs pin mapping for the MSB-IoT (Please note that the document only lists ports where a PIN is mapped). The pin mapping is chosen completely arbitrary and can be altered by editing the `boards/msbiot/include/periph_conf.h` header file.

### User Interface

3 Buttons:

| NAME	| User Button T1 	| User Button T2 	| T RESET|
|:----- |:----- |:--------- |:------|
| Pin 	| PB13 | PA0	| NRST|

3 user controllable LEDs:

| NAME	| LED_RED	| LED_YELLOW	| LED_GREEN	| 
| -----	| -----	| -----	| -----	| -----	| -----	| -----	| -----	| -----	|
| Color	| red	| yellow | green |
| Pin	| PB8	| PB14	| PB15	|

There is also a yellow charge LED on the board indicating the charging process of the battery.

### Sub-1GHz RF Transceiver 

The board has a Sub-1GHz RF Transceiver.

| Product	| CC1101		|
|:------------- |:--------------------- |
| Type		| Sub-1GHz RF Transceiver |
| Vendor	| Texas Instruments	|
| Datasheet	| [Datasheet](http://www.ti.com/lit/ds/symlink/cc1101.pdf)		|
| Errata Sheet  | [Errata Sheet](http://www.ti.com/lit/er/swrz020d/swrz020d.pdf) |
| Other Technical Documents | [TI Webpage](http://www.ti.com/product/CC1101/technicaldocuments) |
| RIOT Device	| SPI_0			|
| MCU Device	| SPI1   		|
| SCL		| PA5	|
| MISO		| PA6	|
| MOSI		| PA7		|
| CS		| PB12		|
| GDO0		| PC4		|
| GDO2		| PC5		|

## Supported Toolchains

For using the MSB-IoT we strongly recommend the usage of the [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded) toolchain.

## Using UART
Step 1: Connect your usb tty to RX<=>PA02, TX<=>PA03 and GND<=>GND

Step 2: Done. The MCUs USART2 is used as STDIO.
## Overview

The CY8CKIT-050 PSoC® 5LP Development Kit enables you to evaluate, develop and prototype high precision analog, low-power and low-voltage applications powered by Cypress’s CY8C58LP high precision analog device family.

**MCUs CAN’T. PSoC CAN.**

PSoC devices employ a highly configurable system-on-chip architecture for embedded control design, offering a flash-based equivalent of a field-programmable ASIC without lead-time or NRE penalties. PSoC devices integrate configurable analog and digital circuits, controlled by an on-chip microcontroller, providing both enhanced design revision capability and component count savings. A single PSoC device can integrate as many as 100 peripheral functions saving customers design time, board space and power consumption while improving system quality and reducing system cost.

See [this page](http://www.cypress.com/?rID=51577) for CY8CKIT-050 Development Kit details.

See [this page](http://www.cypress.com/?docID=46948) for a quick getting started guide.

## Hardware

![PSOC 5LP image](http://community.arm.com/servlet/JiveServlet/showImage/102-7933-3-6497/pastedImage_0.png)


### MCU
| MCU 		| PSoC® 5LP 		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M3 	|
| Vendor	| Cypress Semiconductor	|
| RAM		| 64Kb           	|
| Flash		| 256KB + 32KB Flash for ECC |
| EEPROM	| 2KB                   |
| Frequency	| up to 80MHz           |
| FPU		| no		        |
| DMA		| 24 channel	        |
| UDB		| 24	                |
| Timers	| 4 x 16-bit, 8, 16, 24, 32 bit Timers with Programmable HW Blocks (UDB) |
| ADCs, DACs	| Configurable 8- to 20-bit delta-sigma ADC, Up to two 12-bit SAR ADCs, 4 x 8-bit DACs	|
| UARTs		| Default 0. Create UARTs with Programmable HW Blocks (UDB)  |
| SPIs		| Default 0. Create SPI HW Blocks with Programmable HW Blocks (UDB)  |
| I2Cs		| Default 0. Create I2C HW Blocks with Programmable HW Blocks (UDB)  |
| Vcc		| 1.71V - 5.5V		|
| Datasheet 	| [Datasheet](http://www.cypress.com/?docID=49437) |
| Board Manual	| [Board Manual](http://www.cypress.com/?docID=46949)|

## Porting Details
PSoC 5LP has an ARM Cortex M3 core but addition to processor core PSoCs contains programmable Digital and Analog HW Blocks. In this way, Custom ICs which specialized for custom requirements can be created with PSoCs. 

As default, PSoC 5LP does not contains some HW blocks which required by RIOT. For example; 32 bit timer and UART. For RIOT, a 32-bit timer and a UART HW Block is added to HW design in PSoC. Please see initial HW design for RIOT;

![RIOT HW Design](https://drive.google.com/file/d/0B-Cf-jidQYvNTGF3dXlZb3V6bXc/view?usp=sharing)
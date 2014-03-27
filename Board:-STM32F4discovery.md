## Overview


## Hardware

![STM32F4discovery image](http://www.st.com/st-web-ui/static/active/en/fragment/product_related/rpn_information/board_photo/stm32f4_discovery.jpg)

### MCU
| MCU 		| STM32F407VGT6		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M4 	|
| Vendor	| ST Microelectronics	|
| RAM		| 192Kb 	|
| Flash		| 1024Kb			|
| Frequency	| up to 168MHz |
| FPU		| yes				|
| Timers	| 14 (12x 16bit, 2x 32bit [TIM2 + TIM5])	|
| ADCs		| 3x 16 channel 6 to 12-bit			|
| UARTs		| 6 				|
| SPIs		| 3					|
| I2Cs		| 3 				|
| Vcc		| 2.0V - 3.6V			|
| Datasheet 	| [Datasheet](http://www.st.com/web/en/resource/technical/document/datasheet/DM00037051.pdf) |
| Reference Manual | [Reference Manual](http://www.st.com/web/en/resource/technical/document/reference_manual/DM00031020.pdf) |
| Programming Manual | [Programming Manual](http://www.st.com/web/en/resource/technical/document/programming_manual/DM00023388.pdf) |
| Board Manual	| [Board Manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00039084.pdf)|


### User Interface

2 Buttons:

| NAME	| USER 	| RESET 	|
|:----- |:----- |:--------- |
| Pin 	| PA0 (IN) | NRST	|

4 LEDs:

| NAME	| LD3	| LD4	| LD5	| LD6	| LD7   | LD8    |
| -----	| -----	| -----	| -----	| -----	| ----- | ------ |
| Color	| orange| green	| red   | blue	| green | red    |
| Pin	| PD13	| PD12	| PD14	| PD15	| PA9   | PD5    |

LEDs LD7 and LD8 are used by the USB connector for over-current (LD8) and data (LD7) indication.
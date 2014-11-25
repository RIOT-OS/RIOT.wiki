## Hardware

![Stm32f0discovery with RIOT pin names](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/stm32f0discovery_pinout_R)


### MCU
| MCU 		| STM32L152RE
|:------------- |:--------------------- |
| Family	| ARM Cortex-M3 	|
| Vendor	| ST Microelectronics	|
| RAM		| 80Kb	|
| Flash		| 512Kb				|
| Frequency	| 32MHz (no external oscilator connected) |
| FPU		| no				|
| Timers	| 8 (8x 16-bit, 1x 32-bit [TIM5])	|
| ADCs		| 1x 42-channel 12-bit			|
| UARTs		| 3 				|
| SPIs		| 2					|
| I2Cs		| 2 				|
| Vcc		| 1.65V - 3.6V			|
| Datasheet 	| [Datasheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00098321.pdf) |
| Reference Manual | [Reference Manual](http://www.st.com/web/en/resource/technical/document/reference_manual/CD00240193.pdf) |
| Programming Manual | [Programming Manual](http://www.st.com/web/en/resource/technical/document/programming_manual/CD00228163.pdf) |
| Board Manual	| [Board Manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/user_manual/DM00105823.pdf)|

### User Interface

2 Button:

| NAME	| USER 	| RESET 	|
|:----- |:----- |:--------- |
| Pin 	| PC13 (IN) | NRST	|

1 LEDs:

| NAME	| LD2	|
| -----	| -----	|
| Color	| green	|
| Pin	| PA5	|


## Supported Toolchains

For using the st-nucleo-l1 board we strongly recommend the usage of the [GNU Tools for ARM Embedded Processors](https://launchpad.net/gcc-arm-embedded) toolchain.


## Using UART

1. connect your usb tty to the st-link header as mared 
2. done
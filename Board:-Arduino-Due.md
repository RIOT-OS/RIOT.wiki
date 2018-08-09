**WARNING: This entry will be deprecated.** All content has been moved to [doc.riot-os.org](http://doc.riot-os.org/group__boards.html)
 
## Overview

The Arduino Due is one of the newest members of the Arduino family. It is the first ARM Cortex-M based board supported by Arduino, using the same pin layout and being mostly compatible to the existing shields (be careful for the changed pin voltage - 3V3 instead of 5V).

NOTE: In case you are wondering if flashing RIOT on your Arduino Due will overwrite the Arduino bootloader: you can be reassured. After flashing RIOT you can without any intermediate steps just go over to flashing Arduino sketches again.

## Hardware

[![Arduino Due with RIOT pin names](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/Arduino-due-pinout_small.png)](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/Arduino-due-pinout.png)


### MCU
| MCU 		| SAM3X8E		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M3 	|
| Vendor	| Atmel	|
| Package       | LQFP144 |
| RAM		| 96Kb (64Kb + 32Kb) 	|
| Flash		| 512Kb			|
| Frequency	| 84MHz |
| FPU		| no				|
| Timers	| 3 (3x 32bit)	|
| ADCs		| 1x 15 channel 6 to 12-bit			|
| UARTs		| 5 				|
| SPIs		| 1	|
| I2Cs		| 2 (called TWI)	|
| Vcc		| 2.0V - 3.6V			|
| Datasheet / Reference Manual	| [Datasheet and Reference Manual](http://www.atmel.com/Images/Atmel-11057-32-bit-Cortex-M3-Microcontroller-SAM3X-SAM3A_Datasheet.pdf) |
| Board Manual	| [Board Manual](http://arduino.cc/en/Main/arduinoBoardDue)|
| Pins          | [PINs](http://arduino.cc/en/Hacking/PinMappingSAM3X)|

### Pin mapping in RIOT

Please refer to [this document](https://docs.google.com/spreadsheets/d/1g5xMpLbi6cMc9QdHQrpf3XH_hiRb4wrAu1wvvpelMUw/edit?usp=sharing) for RIOTs static pin mapping chosen for this board. This mapping is completely arbitrary, it can be adjusted in `boards/arduino-due/include/periph_conf.h`

NOTE: If you install a GPIO interrupt on a pin, you can not use other pins on this GPIO-Bank and the board deadlocks if you try to.
## Flashing RIOT

Flashing RIOT on the Arduino Due is quite straight forward, just connect your Arduino Due using the programming port to your host computer and type:

`make flash`

This should take care of everything!

RIOT's Makefile carries out a two step process for flashing the Arduino Due:

1. the (serial) programming port is programmed to run at 1200bps. This will trigger the on-board ATMega to reset the SAM3X and boot it to the internal serial flash bootloader

2. we use the open `bossac` tool to write the new code into the SAM3X's flash

NOTES:
* if `bossac` fails to flash your Arduino Due and emits an error like 'Auto scan for device failed' or 'No device found on _[serial port designation]_ ', try to press the ERASE button of your Arduino Due (during at least one second) before trying again to flash up RIOT.
* once the flashing process of your Due is done, you have to press the RESET button to actually start RIOT.

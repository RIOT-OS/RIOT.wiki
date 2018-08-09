**WARNING: This entry will be deprecated.** All content has been moved to [doc.riot-os.org](http://doc.riot-os.org/group__boards.html)
 
## Overview

![Arduino UNO](https://upload.wikimedia.org/wikipedia/commons/5/59/Arduino_uno.png)

The Arduino Uno is one of the cheapest board to start and discover with electronics and embedded coding. It is based on Atmel's AVR architecture and sports an ATmega328p MCU. It is like many Arduinos extensible by using shields.

### MCU
| MCU 		| ATmega328p		|
|:------------- |:--------------------- |
| Family	| AVR/ATmega		|
| Vendor	| Atmel			|
| RAM		| 2Kb			|
| Flash		| 32Kb			|
| Frequency	| 16MHz			|
| Timers	| 3 (2x 8bit, 1x 16bit)	|
| ADCs		| 6 analog input pins	|
| UARTs		| 1			|
| SPIs		| 1			|
| I2Cs		| 1 (called TWI)	|
| Vcc		| 5.0V			|
| Datasheet / Reference Manual	| [Datasheet and Reference Manual](http://www.atmel.com/images/atmel-8271-8-bit-avr-microcontroller-atmega48a-48pa-88a-88pa-168a-168pa-328-328p_datasheet_complete.pdf) |
| Board Manual	| [Board Manual](https://www.arduino.cc/en/Main/ArduinoBoardUno)|

## Flashing the device
Flashing RIOT on the Arduino Uno is quite straight forward, just connect your Arduino Uno using the programming port to your host computer and type:

`make BOARD=arduino-uno flash`

This should take care of everything!

We use the open `avrdude` tool to write the new code into the ATmega328p's flash

## Caution
Don't expect having a working network stack due to very limited resources.

## Debugging
The ATmega328P uses [debugWIRE](https://en.wikipedia.org/wiki/DebugWIRE) instead of JTag. This could be used by a simple [standalone software](https://github.com/dcwbrown/dwire-debug) or using [AVaRICE](http://avarice.sourceforge.net/) and GDB. The latter approach has more features, thus, this document focuses on this. The cheapest (sadly still about 60€) hardware adapter supported by AVaRICE is the AVR Dragon, hence, this document focuses on this.

### Hardware Preparation
To automatically reset the Arduino UNO while programming using the USB connection (no external programmer), an capacitor is added to the REST pin. As debugWIRE uses the reset pin, this capacitor has to be disconnected. This can be done using the [circuit board track](www.hilltop-cottage.info/blogs/adam/debugging-arduino-using-debugwire-atmel-studio-and-an-avr-dragon/) on new Arduino Unos (or good clones), or requires [desoldering or cutting of the capacitor](https://awtfy.com/2010/02/21/modify-an-arduino-for-debugwire/) on older boards (or less good clones).

### Fuses

| Fuse     | Default Value | Debugging Value |
|----------|---------------|-----------------|
| Extended |        `0xFD` |          `0xFD` |
| High     |        `0xDE` |          `0x9E` |
| Low      |        `0xFF` |          `0xFF` |

To enable debugging run:
``` sh
avrdude -c dragon_isp -p m328p -U lfuse:w:0xff:m -U hfuse:w:0x9e:m -U efuse:w:0xfd:m
```

To restore the default fuse configuration (e.g. using an AVR Dragon) run:
``` sh
avrdude -c dragon_isp -p m328p -U lfuse:w:0xff:m -U hfuse:w:0xde:m -U efuse:w:0xfd:m
```
Note that restoring the fuses takes a bit longer, as ISP functionality is not working when debugWIRE is enabled, as the RESET pin is not working as RESET pin. `avrdude` detects this and tries to temporarily disable debugWIRE by issuing a debugWIRE command. Afterwards ISP is working properly and debugWIRE is disabled. Don't forget to re-solder the capacitor to restore normal operation, otherwise you have to press the reset button manually while flashing.

### Start On-Chip Debugging
Once the hardware is prepared, the fuses are configured to enable the debugWIRE interface, and [AVaRICE](http://avarice.sourceforge.net/) is installed, simply type
``` sh
make debug
```
in your application folder.

(NOTE: This is not yet working. I'll create a pull request adding this within the next few days)
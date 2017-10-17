## Overview
The Jiminy board is a development of the [Chair of Integrated Analog Circuits and RF Systems](http://www.ias.rwth-aachen.de/cms/~gair/IAS/?lidx=1) (IAS) of the [RWTH Aachen University](https://www.rwth-aachen.de/) it is derived from the [Pinoccio.io](https://github.com/Pinoccio/hardware-pinoccio) project. Simply put it is a new board which started with an pinoccio board and a Riot OS port. As there where severe limitations we designed a new board.

It is Arduino like and features USB programming. The Bootloader is a fork of the Arduino Bootloader with added functionality for internal clock calibration and automatic baudrate configuration.

The Jiminy is design as a core board featuring a MCU, RF-transciever, battery charge and power path management IC, a fuel gauge, an adjustable power supply between 1.8V to 3.3V in 100mV Steps and an RGB LED. All Pins which are not used are connected to pinheaders. To power the shields there are supply pins directly from the battery and a supply pin from the converter which can be enabled or disabled from the application. This enables to desing a multitude of wireless applications connecting shields to the core jiminy board. 

A first shield for temperature, humidity and soil moisture measurment is also developed at the IAS.

## Hardware
The jiminy board has following ICs and features.  

| Features  | Details |  Datasheet|
|:------------- |:--------------------- |:-------------|
| USB2Serial| ATmega16U2, High-performance, low-power AVR 8-Bit Advanced RISC Architecture | [Link](http://www.microchip.com/wwwproducts/en/ATmega16u2)|
|MCU |ATmega256, AVR 8-Bit Advanced RISC Architecture |[Link](www.atmel.com/Images/Atmel-8393-MCU_Wireless-ATmega256RFR2-ATmega128RFR2-ATmega64RFR2_Datasheet.pdf)|
| Transiever | High performance RF-CMOS 2.4 GHz radio transceiver targeted for IEEE802.15.4, ZigBee, IPv6 / 6LoWPAN, RF4CE, SP100, WirelessHART and ISM applications | above |
|Li-ion Charger and Power Path| bq24298 , 3A Single Cell USB Charger With Power Path Management|[Link](www.ti.com/lit/ds/symlink/bq24298.pdf)|
|Fuel Gauge| LC709203F, Fuel Gauge for a single lithium ion battery which provides accurate RSOC information even under unstable conditions (e.g. changes of battery temperature, loading, aging and self-discharge) |[Link](www.onsemi.com/pub/Collateral/LC709203F-D.PDF)|
|AC Converter | TPS6274x, Output voltage selectable within a range from 1.8V to 3.3V in 100mV steps, output currents up to 300mA| [Link](www.ti.com/lit/ds/symlink/tps62740.pdf)|
|RGB LED| Cree LED, hardware PWM controlled  |[Link](www.cree.com/led-components/media/documents/CLVBAFKA.pdf)|



### MCU
| MCU 		| ATmega256RFR2         |
|:------------- |:--------------------- |
| Family	| ATmega 	        |
| Vendor	| Atmel	                |
| Package       | QFN/MLF               |
| SRAM		| 32Kb 	                |
| Flash		| 256Kb                 |
| EEPROM        | 8K                    |
| Core Frequency| 16MHz                 |
| Oscillators   | 32.768 kHz & 16 MHz   |
| Timers	| 6 ( 2x8bit & 4x16bit )|
|Analog Comparator|   1    |
| ADCs		| 1x 15 channel 6 to 12-bit|
| USARTs        | 2 			|
| SPIs		| 3 (1 SPI & 2 USART SPI) |
| I2Cs		| 1 (called TWI)	|
| Vcc		| 1.8V - 3.6V		|
| Datasheet / Reference Manual	| [Datasheet and Reference Manual](www.atmel.com/Images/Atmel-8393-MCU_Wireless-ATmega256RFR2-ATmega128RFR2-ATmega64RFR2_Datasheet.pdf) |
| Board Manual	| |
| Pins          | |

## Implementation Status

Is an ongoing process ...

| Driver| Status | Comment |
|:------------- |:--------------------- |:--------------------- |
| GPIO (LED)|OK | |
| Timers| OK| |
| UART | OK| |
|TWI, I2C|OK| |
| PWM| OK| |
| Comperator | OK| |


| Module | Status | Comment |
|:------------- |:--------------------- |:--------------------- |
| sdtio| OK| |
| xTimer| OK | |
| PWM LED| OK |
| RTC| OK |
| Power Path| OK | |
| Fuel Gauge| OK | |
| SHTC | OK | |
| Soil moisture| OK | |
| RF core | Work in progress | |


| Coap | Status | Comment |
|:------------- |:--------------------- |:--------------------- |
|Device|||
|LED|||
|Battery|||
| Temperatue| | |
||||

## Flashing RIOT
Flashing RIOT on the Jiminy is quite straight forward, just connect your Jiminy using the USB port to your host computer and type:

`make flash BOARD=jiminy-atmega256rfr2`

This should take care of everything!

RIOT's Makefile are configiured to flash the jiminy using AVRDUDE. The bootloader automatically mathces to the configured bautrate which is set for AVRDUDE up to 500MBaud.

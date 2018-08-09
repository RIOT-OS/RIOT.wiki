**WARNING: This entry will be deprecated.** All content has been moved to [doc.riot-os.org](http://doc.riot-os.org/group__boards.html)
 
## Current status:
This board is not supported. For more information see

https://github.com/RIOT-OS/RIOT/pull/4728

## Overview:
The nRF51422 is a multi-protocol SoC ideally suited for Bluetooth® low energy and 2.4GHz ultra low-power wireless applications from Nordic Semiconductor. The nRF51422 is built around a 32-bit ARM® Cortex™ M0 CPU with 256kB flash + 32kB RAM. The embedded 2.4GHz transceiver supports Bluetooth low energy as well as 2.4GHz operation. The kit is hardware compatible with the Arduino Uno Revision 3 standard, making it possible to use 3rd-party shields that are compatible to this standard with the kit

## Hardware:
![Nordic Semiconductor nRF51 DK](https://developer.mbed.org/media/cache/platforms/nRF51-DK_v1.2.0_with_mbed_logo.png.250x250_q85.jpg.pagespeed.ce.DT5kdHeDmT.jpg)

| MCU 		| NRF51422QFAC 		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M0 	|
| Vendor	| Nordic Semiconductor	|
| RAM		| 32Kb	|
| Flash		| 256Kb				|
| Frequency	| 16MHz |
| FPU		| no				|
| Timers	| 3 (2x 16-bit, 1x 32-bit [TIMER0])	|
| ADCs		| 1x 10-bit (8 channels)		|
| UARTs		| 1 				|
| SPIs		| 2					|
| I2Cs		| 2 				|
| Radio         | 2.4GHz BLE compatiple, +4dBm to -20 dBm output, -93 dBm RX sensitivity |
| Vcc		| 1.8V - 3.6V			|
| Datasheet 	| [Datasheet](https://www.nordicsemi.com/eng/nordic/Products/nRF51822/nRF51-RM/20337) |
| Reference Manual | [Reference Manual](https://www.nordicsemi.com/eng/nordic/download_resource/38677/1/45907959) |

![Nordic Semiconductor nRF51 DK Pin layout](https://www.nordicsemi.com/var/ezwebin_site/storage/images/media/images/products/nrf51-dk2/1090247-1-eng-GB/nRF51-DK.png)


## Flashing the Device:
The nRF51 DK board is shipped with an on-board JLink debugger. Under Linux, the easiest way flashing the nRF51 DK is using the JLink tool from [Segger](http://www.segger.com/jlink-software.html).

You could need to [revert](https://developer.mbed.org/questions/5223/How-to-revert-interface-MCU-firmware-bac/) the board firmware to the [JLink firmware](https://www.nordicsemi.com/eng/nordic/download_resource/52276/4/97043568).



To interact with the board just start the tool using the following command:
`# JLinkExe -device nrf51822`

For RIOT itself there is a Flash-Script available. When using any of the Examples type in the following command:
`# Make -B clean flash`

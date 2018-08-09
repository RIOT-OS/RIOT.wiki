**WARNING: This entry will be deprecated.** All content has been moved to [doc.riot-os.org](http://doc.riot-os.org/group__boards.html)
 
# Under review: https://github.com/RIOT-OS/RIOT/pull/9323
The CC1352R launchpad is a minimalistic board with builtin debugger. Peripherals include two LEDs, one button and a radio unit that is capable of communicating IEEE802.15.4, BLE and sub-1Ghz networks.

 - [Official homepage](http://www.ti.com/tool/LAUNCHXL-CC1352R1) 
 - [Platform](http://www.ti.com/product/CC1352R) <- CPU data sheet here

Use `BOARD=cc1352-launchpad` for building RIOT for this platform.

## Components

| MCU 		| CC1352r1 		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M4f 	|
| Vendor	| Texas Instruments	|
| RAM		| 80KB	|
| Flash		| 352KB				|
| Frequency - Standby	| 31.26kHz, 32kHz or 32.768kHz |
| Frequency - Active / Idle	| 48MHz |
| RF core	| ARM Cortex-M0 CPU, 4KB RAM				|
| Timers	| 4x 32-bit	|
| ADCs		| 1x 12-bit (8 channels)		|
| UARTs		| 2 				|
| SPIs		| 2					|
| I2C		| 1 				|
| I2S		| 1 				|
| Datasheet 	| [Datasheet](http://www.ti.com/lit/ds/symlink/cc1352r.pdf) |
| Reference Manual | [Reference Manual](ttps://www.ti.com/lit/ug/swcu185/swcu185.pdf) |

## Implementation Status

It's an ongoing process...

| Module 		| Status 		| |
|:------------- |:--------------------- |:--------------------- |
| Cortex-M4f	| Partial support	| Missing: energy saving features |
| UART | OK	| |
| LEDS | OK | |
| Hardware buttons | OK | |
| Timers		| OK	||

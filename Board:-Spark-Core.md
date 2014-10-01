# NOTE: this board is not merged in master and considered as not working jet. 

Latest code is available [here](https://github.com/mehlis/RIOT/compare/add_board_spark_core ).

## Overview

Spark's hardware dev kit, the Spark Core, provides everything you need to build a connected product. We combine a powerful ARM Cortex M3 micro-controller with a Wi-Fi module to get you started quickly. The design is open source, so when you're ready to integrate the Core into your product, you can.

## Hardware


![Spark-Core back image](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/spark-core-back.jpg)
![Spark-Core front image](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/spark-core-front.jpg)

Link to [product website](http://docs.spark.io/hardware/).

### MCU
| MCU 		| STM32F103CB 		|
|:------------- |:--------------------- |
| Family	| ARM Cortex-M3 	|
| Vendor	| ST Microelectronics	|
| RAM		| 20Kb	|
| Flash		| 128Kb				|
| Frequency	| up to 72MHz (using the on-board 8MHz Oszillator of the ST-Link) |
| FPU		| yes				|
| Timers	| 10 (9x 16-bit, 1x 32-bit [TIM2])	|
| ADCs		| 4x 12-bit			|
| UARTs		| 5 				|
| SPIs		| 3					|
| I2Cs		| 2 				|
| Vcc		| 2.0V - 3.6V			|
| Datasheet 	| [Datasheet](https://github.com/spark/core/blob/master/Datasheets/ST_STM32F103CB.pdf) |
| Reference Manual | [Reference Manual](xxx) |
| Programming Manual | [Programming Manual](xxx) |
| Board Manual	| [Board Manual](http://docs.spark.io/hardware/)|

# Hardware connection

First of all make sure the your spark core device is detected and can be accessed properly. In Linux you might have to adept your udev rules accordingly:

```
$ cat 50-openmoko.rules 
#Bus 001 Device 022: ID 1d50:607f OpenMoko, Inc.

SUBSYSTEMS=="usb", ATTRS{idVendor}=="1d50", ATTRS{idProduct}=="607f", \
    MODE:="0666", \
    SYMLINK+="openmoko_%n"

# If you share your linux system with other users, or just don't like the
# idea of write permission for everybody, you can replace MODE:="0666" with
# OWNER:="yourusername" to create the device owned by you, or with
# GROUP:="somegroupname" and mange access using standard unix groups.

sudo cp 50-openmoko.rules  /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger
```

now replug the usb cable and flash.
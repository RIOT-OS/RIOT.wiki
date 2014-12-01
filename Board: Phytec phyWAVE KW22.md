## Manufacturer
Designed and produced by PHYTEC Messtechnik GmbH, D-55129 Mainz.
## Components

| MCU [MKW22D512](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KW2x) 	| CM4, 32-bit, 64kB RAM |
|-------|-----------------------------------|
| Light| ([CLS15-22C/L213x/TR8](http://www.everlight.com/file/ProductFile/201407061648128798.pdf)) |
| Pressure |  ([MPL3115A2](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MPL3115A2)) |
| Tri-axis accelerometer | ([MMA8652FC](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MMA8652FC)) |
| Tri-axis magnetometer | ([MAG3110FCR1](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=MAG3110)) |
| IR-Termopile Sensor |([TMP006](http://www.ti.com/product/tmp006)) |
| Humidity Sensor |([HDC1000](http://www.ti.com/product/hdc1000)) |
| RGB-LED | |
| Capacitive Button | |
| 1x User-Button | |
| Integrated IEEE802.15.4(2006)-compliant radio at 2.4 GHz, 250kBit/s | Support for dual PAN ID mode |

## Layout / Hardware
phyWAVE-A-Eval-Board with equipped phyWAVE-KW22 processor/radio-module

![Phytec PBA-D-01 PhyWave](https://github.com/jremmert-phytec-iot/Pictures_Phytec_IOT/blob/master/EvalBoard.png)
### Details
The PCB-pieces with the mounted sensors can be separated from the eval-board to capture sensor-values from specific spatial points.

## Implementation Status

| Device	| ID		| Supported	| Comments	|
|:------------- |:------------- |:------------- |:------------- |
| MCU		| [MKW22D512](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KW2x) 		| partly	|  |
| Low-level driver | GPIO	| yes		||
|		| PWM		| not tested		||
|		| UART		| full		||
|		| I2C		| yes		| master only |
|		| SPI		| yes		| master only |
|		| USB		| no		||
|		| RTT		| no		| WIP |
|		| RNG		| no		| WIP |
| 		| Timer		| partly		| WIP |
| Radio Chip	| integrated	| partly		| WIP |
| Accelerometer	| MMA8652FC	| no		| planned |
| Magnetometer	| MAG3110FCR1	| no		| planned |
| Humidity Sensor	| HDC1000	| yes		|  |
| Pressure Sensor	| MPL3115A2	| no		| planned |
| Light Sensor	| CLS15-22C/L213x/TR8	| no		| planned |
| Capacitive Button	| PCB	| no		| planned |

## Toolchains

See [ARM Family](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM)

Working:
* [arm-none-eabi-gcc](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM#gcc-arm-embedded-toolchain)

### Programming and Debugging

In order to program (flash) and debug the node you need [OpenOCD](http://openocd.sourceforge.net/) and an ARM version of gdb (`arm-none-eabi-gdb`), which provided by most toolchains. Most Linux distributions provide also a package for OpenOCD. The required configuration files are provided by RIOT. There is a patch for OpenOCD necessary. We will provide this patch soon.
## Debugging
tbd
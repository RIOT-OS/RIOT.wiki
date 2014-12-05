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
| MCU		| [MKW22D512](http://www.freescale.com/webapp/sps/site/prod_summary.jsp?code=KW2x) 		| [partly](https://github.com/RIOT-OS/RIOT/pull/2070)	|  |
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
| Humidity Sensor	| HDC1000	| yes		| [merged](https://github.com/RIOT-OS/RIOT/pull/2070) |
| Pressure Sensor	| MPL3115A2	| yes		| [under review](https://github.com/RIOT-OS/RIOT/pull/2123) |
| Accelerometer	| MMA8652FC	| yes		| [under review](https://github.com/RIOT-OS/RIOT/pull/2119) |
| Magnetometer	| MAG3110FCR1	| yes		| [under review](https://github.com/RIOT-OS/RIOT/pull/2121) |
| Light Sensor	| CLS15-22C/L213x/TR8	| yes		| WIP |
| IR-Termopile Sensor	| TMP006	| yes		| [under review](https://github.com/RIOT-OS/RIOT/pull/2148) |
| Capacitive Button	| PCB	| no		| planned |

## Toolchains

See [ARM Family](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM)

Working:
* [arm-none-eabi-gcc](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM#gcc-arm-embedded-toolchain)

## Debugging
In order to program (flash) and debug the node you need [OpenOCD](http://openocd.sourceforge.net/) and an ARM version of gdb (`arm-none-eabi-gdb`), which provided by most toolchains. Most Linux distributions provide also a package for OpenOCD. The required configuration files are provided by RIOT. Since version 0.9 of OpenOCD the target microcontroller MKW22D512 is supported. The following section describes how to install OpenOCD and set up a gdb-debugging session.

### Packets to install
* gdb-arm-none-eabi
* cgdb
* openocd (0.9.0-dev-00209-gc3ec194)

### Important hints

#### Missleading openocd terminal print
While the target is getting flashed the openocd prints the following message: 
 <pre>
flash configuration field erased, please reset the device
</pre>
Do not reset the device, the hint terminal print is missleading!!! <br>
If one disconnect the target, or shutting down openocd during flash the target will be locked!!

#### Check for fitting .elf file
To prevent the risk of device locking, precautionary validate if the *.elf-file was built with a fitting board-configuration <br>
Therefore make sure you build for the fitting board!
In the RIOT-application build-directory perform:
 <pre>
 arm-none-eabi-objdump -t -j .fcfield -d bin/pba-d-01/hello-world.elf
</pre>
The output must look following, if not there is the danger of bricking the target while flashing.
 <pre>
Disassembly of section .fcfield:
00000400 <flash_configuration_field>:
 400:	ff ff ff ff ff ff ff ff ff ff ff ff fe ff ff ff     ................
</pre>

### Debug Steps
The debugging setting consists of openocd and GDB. Additionally one can use CGDB frontend for GDB.<br> 
 * Installing openocd <br>
<pre>
git clone https://github.com/ntfreak/openocd.git
git checkout c3ec194 (this version is tested, newer version may fit as well)
cd openocd
./bootstrap
./configure
make
sudo make install
</pre>

 * Build RIOT for the pba-d-01 board <br>
Navigate to the appopriate application inside the RIOT folder structure you want to build. Build with:
<pre>
make BOARD=pba-d-01
</pre>

 * Start openocd <br>
One can find the config-file in RIOT/boards/pba-d-01/dist/mkw22d512.cfg. Nevertheless navigate to the RIOT-Application build-directory and start openocd there: e.g. RIOT/examples/hello-world/.
 <pre>
openocd -f ../../boards/pba-d-01/dist/mkw22d512.cfg
</pre>
The successful start of openocd should be indicated with various info prints i.a.:
 <pre>
Info : kw22d512.cpu: hardware has 6 breakpoints, 4 watchpoints
</pre>

 * Start CGDB-Debugger and flash target <br>
In the build-directory, mentioned above, should be a .gdbinit config-file.
The content of this config file looks like:
 <pre>
def mkwflash
        monitor reset halt
	monitor flash write_image erase bin/pba-d-01/hello-world.elf
	load
        monitor reset halt
end
file bin/pba-d-01/hello-world.elf
dir .
set prompt (cm4-gdb) 
set print pretty
target remote localhost:3333
monitor reset halt
set arm force-mode thumb
</pre>
Execute the following commands to start cgdb, set a breakpoint to main and run to the defined breakpoint:
 <pre>
cgdb -d arm-none-eabi-gdb
monitor reset halt
mkwflash
monitor reset halt
break main
continue
</pre>


### Reflash the target in case of an empty or wrong image

If the target-flash is empty or there is a wrong config loaded to the flash, openocd won't work in the described way above. One can fix this following:<br>
push and hold reset and start openocd in the RIOT-application build-directory
 <pre>
openocd -f ../../boards/pba-d-01/dist/mkw22d512.cfg
telnet localhost 4444
reset halt
</pre>
release reset
 <pre>
flash write_image erase examples/hello-world/bin/pba-d-01/hello-world.elf
</pre>
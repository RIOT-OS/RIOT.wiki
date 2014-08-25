## Components

| MCU	| [ST2M32F103REY](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1031/LN1565/PF164485) – 32-bits, 64kB RAM |
|-------|-----------------------------------|
|sensors	| Light ([ISL29020](http://www.intersil.com/en/products/optoelectronics/ambient-light-sensors/light-to-digital-sensors/ISL29020.html)) |
| | Pressure ([LPS331AP](http://www.st.com/web/catalog/sense_power/FM89/SC1316/PF251601)) |
| | Tri-axis accelerometer/magnetometer ([L3G4200D](http://www.st.com/web/catalog/sense_power/FM89/SC1288/PF250373)) |
| | Tri-axis gyrometer ([LSM303DLHC](http://www.st.com/web/catalog/sense_power/FM89/SC1449/PF251940)) |
| external memory	| 128 Mbits external Nor flash ([N25Q128A13E1240F](http://www.datasheet4u.com/download.php?id=683085)) |
| power	| 3,7V LiPo battery – 650 mAh ([063040](http://www.gmbattery.com/Datasheet/LIPO/LIPO-063040.pdf)) |
| radio chipset	 | [AT86RF231](http://www.atmel.com/images/doc8111.pdf) |
| | a IEEE802.15.4-compliant radio at 2.4 GHz |

## Layout

![IoT-LAB_M3 Layout](https://devgrenoble.senslab.info/wp-content/uploads/2013/10/m3opennode.png)

## Implementation Status

| Device	| ID		| Supported	| Comments	|
|:------------- |:------------- |:------------- |:------------- |
| MCU		| STM23F103REY	| partly	| Energy saving modes not fully utilized |
| Low-level driver | GPIO	| yes		||
|		| PWM		| no		||
|		| UART		| full		||
|		| I2C		| no		||
|		| SPI		| yes		| one SPI device for now	|
|		| USB		| no		||
|		| RTT		| no		| in progress |
|		| RNG		| no		| no HW module |
| 		| Timer		| full		||
| Radio Chip	| AT86RF231	| partly		| will be remodelled soon |
| Accelerometer	| L3G4200D	| no		| planned |
| Magnetometer	| L3G4200D	| no		| planned |
| Gyroscope	| LSM303DLHC	| no		| planned |
| Pressure Sensor	| LPS331AP	| no		| planned |
| Light Sensor	| ISL29020	| no		| planned |

## Toolchains

See [ARM Family](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM)

Working:
* [gcc-arm-embedded](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM#gcc-arm-embedded-toolchain)
* [gcc-linaro](https://github.com/RIOT-OS/RIOT/wiki/Family:-ARM#linaro-toolchain)

### Programming and Debugging

In order to program (flash) and debug the node you need [OpenOCD](http://openocd.sourceforge.net/) and an ARM version of gdb (`arm-none-eabi-gdb`), which provided by most toolchains. Most Linux distributions provide also a package for OpenOCD. The required configuration files are provided by RIOT.
 
## Details
The M3 Open Node can reset, debug and program the STM32 on JTAG through the FTDI4232H connected to the USB. This component allows also a UART link to the STM32. The Open Node connector gives access to 3 STM32/GPIO and the STM32/I2C. Two power lines are accessible on this connector:
* a + 5.0 volts for the board power supply
* a 3.3 volts for the consumption monitoring of the STM32, the RF component and the sensors

The M3 Open Node can be used standalone without a gateway connected to the M3 Open node connector. The powering of the board is then assumed by a battery or by the USB connector  The choice of the power input is done electronically (power management).
![IoT-LAB_M3 architecture](https://devgrenoble.senslab.info/wp-content/uploads/2013/10/archiopenm3.png)

## Debugging

For debugging you need to open two terminals. In the first you simply have to call `make debug` - assuming that the current directory is your application directory. For example, it should look like this
```
[user@host RIOT]$ cd examples/default/
[user@host default]$ BOARD=iot-lab_M3 make
Building application default for iot-lab_M3 w/ MCU stm32f1.
...
[user@hostdefault]$ BOARD=iot-lab_M3 make debug
.../RIOT/boards/iot-lab_M3/dist/debug.sh .../RIOT/examples/default/bin/iot-lab_M3/default.elf
Open On-Chip Debugger 0.7.0 (2013-11-25-15:57)
...
Info : JTAG tap: stm32f1x.cpu tap/device found: 0x3ba00477 (mfg: 0x23b, part: 0xba00, ver: 0x3)
Info : JTAG tap: stm32f1x.bs tap/device found: 0x06414041 (mfg: 0x020, part: 0x6414, ver: 0x0)
target state: halted
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08000234 msp: 0x20003000
```
Now you can switch to the second terminal and call `arm-none-eabi-gdb` like this (again assuming that the working directory is your application directory):
```
[user@host default]$ arm-none-eabi-gdb bin/iot-lab_M3/default.elf
GNU gdb (GDB) 7.7.1
...
Type "apropos word" to search for commands related to "word"...
Reading symbols from bin/iot-lab_M3/default.elf...done.
(gdb) target remote localhost:3333
Remote debugging using localhost:3333
...
(gdb) monitor reset halt
JTAG tap: stm32f1x.cpu tap/device found: 0x3ba00477 (mfg: 0x23b, part: 0xba00, ver: 0x3)
JTAG tap: stm32f1x.bs tap/device found: 0x06414041 (mfg: 0x020, part: 0x6414, ver: 0x0)
target state: halted
target halted due to debug-request, current mode: Thread 
xPSR: 0x01000000 pc: 0x08000234 msp: 0x20003000
(gdb) load
Loading section .text, size 0xbb58 lma 0x8000000
Loading section .ARM.exidx, size 0x8 lma 0x800bb58
Loading section .relocate, size 0x914 lma 0x800bb60
Start address 0x8000000, load size 50292
Transfer rate: 19 KB/sec, 10058 bytes/write.
(gdb) continue
Continuing.
```

The node will reboot and you can continue to use `gdb` like you're used to.
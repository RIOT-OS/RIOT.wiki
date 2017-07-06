This board provider is [modtronix](www.modtronix.com). They don't supply data sheet's but there wiki can be found [HERE](http://wiki.modtronix.com/doku.php?id=products:nz-stm32:nz32-sc151). The schematic for there board can be found [HERE](http://modtronix.com/prod/nz32/nz32-sc151/nz32-sc151-r1.pdf).

## Hardware

![st-nucleo-l1](images/nz32-sc151-r1_pinout_diagram_782.jpg)


### MCU
| MCU 		| STM32L151RC
|:------------- |:--------------------- |
| Family	| ARM Cortex-M3 	|
| Vendor	| ST Microelectronics	|
| RAM		| 32Kb	|
| Flash		| 256Kb				|
| Frequency	| 32MHz|
| FPU		| no				|
| Timers	| 11 (8x 16-bit,2x 16-bit basic timers, 2x watchdog timers, 1x 32-bit [TIM5])	|
| ADCs		| 1x 25-channel 12-bit		|
| DACs		| 1x 2-channel 12-bit		|
| USB 2.0	| 1 				|
| UARTs		| 3 				|
| SPIs		| 3			        |
| I2Cs		| 2 				|
| Vcc		| 1.65V - 3.6V			|
| Datasheet 	| [Datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/2a/6e/97/91/cd/c0/43/8b/DM00048356.pdf/files/DM00048356.pdf/jcr:content/translations/en.DM00048356.pdf) |
| Reference Manual | [Reference Manual](http://www.st.com/content/ccc/resource/technical/document/reference_manual/cc/f9/93/b2/f0/82/42/57/CD00240193.pdf/files/CD00240193.pdf/jcr:content/translations/en.CD00240193.pdf) |
| Programming Manual | [Programming Manual](http://www.st.com/content/ccc/resource/technical/document/programming_manual/5b/ca/8d/83/56/7f/40/08/CD00228163.pdf/files/CD00228163.pdf/jcr:content/translations/en.CD00228163.pdf) |
| Board WIKI	| [WIKI nz32-sc151](https://wiki.modtronix.com/doku.php?id=products:nz-stm32:nz32-sc151#schematics)|

### User Interface

2 Button:

| NAME	| BOOT 	| RESET 	|
|:----- |:----- |:--------- |
| Pin 	| BOOT0 | NRST	|

1 LED:

| NAME	| LED	|
| -----	| -----	|
| Color	| red	|
| Pin	| PB2	|

## Using UART

This board doesn't open an UART or serial interface threw the USB automatically, and the USB device driver hasn't been implemented to RIOT yet. Therefore, to open an UART interface one hast to connect a usb/ttl converter to the UART3 pins PB11 (RX3) and PB10 (TX3).

## Flashing the device

### Using an FTDI interface

Connect the device to your Micro-USB cable using the only available USB port.

The standard method for flashing RIOT to the nz32-sc151 is using dfu. On linux you must get dfu-util package v.8.0 or newer. You can try:

```
sudo apt-get install dfu-util
```

but most repos install older versions, therefore you should clone from [dfu-util](git clone git://git.code.sf.net/p/dfu-util/dfu-util) and follow building instructions [HERE](
http://dfu-util.sourceforge.net/build.html).

Once dfu-util is installed you can just flash as a normal board, although sudo privileges are required.

```
sudo make BOARD=nz32-sc151 flash
```

NOTE: this only works for linux, for windows you can use [ST Microelectronics DFU Bootloader](http://www.st.com/en/development-tools/stsw-stm32080.html) although you will need to build the files independently.

### Using the PGM-NUCLEO programmer

The Modtronix nz32-sc151 also support using the [PGM-NUCLEO](http://wiki.modtronix.com/doku.php?id=products:programmers:pgm-nucleo) programmer and debugger.

For connection to the board a [6-pin cable](http://modtronix.com/cab6p-200.html) is required (and provided by Modtronix). Otherwise the following pins have to be connected:

* SWCLK: Connect this to the SWD clock (SWCLK) pin of the target STM32. It is normally pin PA14 of the CPU
* SWDIO: Connect this to the SWD data input/output(SWDIO) pin of the target STM32. It is normally pin PA13 of the CPU
* RST: Connect this to the RESET of target STM32.
* 0V: Connect this to the ground or 0V signal of the target STM32

In addition to programming, this board can also be connected to a UART of the target STM32 board:

* RX: This is the receive pin of the programmer, connect to UART transmit of target STM32.
* TX: This is the transmit pin of the programmer, connect to UART receive of target STM32.

As it can be seen by the pin connectivity, the PGN-NUCLEO programmer does not provide power input for the board, so an external power source must be connected prior to flashing the device.

For flashing the board, the [stlink tool](https://github.com/texane/stlink) is required for OSX/Linux (or using the [ST-Link utility](http://www.st.com/en/development-tools/st-link-v2.html) on Windows)

For installing the st-link tool, you can download it from the [list of releases](https://github.com/texane/stlink/releases) or follow the following [instructions for installing from source code](https://github.com/RIOT-OS/RIOT/wiki/ST-LINK-tool).

Assuming that the `st-flash` and `st-util` binaries are on the binary path, compiling and flashing the device requires the following steps

Compile the code for the NZ32 board

```
make BOARD=nz32-sc151 clean all
```

Flash the device

```
st-flash write bin/nz32-sc151/drop-watcher.hex 0x8000000
```

For seeing the device output it can be performed in the usual way.

```
make BOARD=nz32-sc151 term
```

ATTENTION: for OS X, the serial port must be given as well (will be found on /dev/tty* when connecting the programmer), e.g.

```
make PORT=/dev/tty.usbmodem401313 BOARD=nz32-sc151 term
```

#### Debugging

The PGM-NUCLEO programmer can also be used as a debugger using the stlink tools.

First, enable debugging server using `st-util`. This should automatically connect to your device and start a GDB-Server listening at port :4242. 

```
sudo st-util
```

In another terminal you start the GDB with:

```
arm-none-eabi-gdb -tui bin/nz32-sc151/drop-watcher.elf
```

The last step is to connect to the server with the command

```
(gdb) target extended-remote :4242
```


## Implementation Status

| Device	| ID		| Supported	| Comments	|
|:------------- |:------------- |:------------- |:------------- |
| MCU		| stm32l1	| partly	| Energy saving modes not implemented |
| Low-level driver | GPIO	| yes		||
|		| DAC		| yes		||
|		| UART		| yes	        ||
|		| I2C		| yes		|Not enabled, can be enabled from `periph_conf.h`|
|		| SPI		| yes		|two SPIs by now, SPI1 enabled|
|               | ADC           | yes           | Only 4 enabled PC0, PC1, PC2, PC5 and two internal ADC channels, more can be enabled from `periph_conf.h`|
|		| USB		| no		||
|		| RTT		| no     	||
|		| RTC		| yes		||
|		| RNG		| no		||
| 		| Timer		| yes	        ||

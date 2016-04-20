![CC2650STK](http://www.ti.com/diagrams/cc2650stk_cc2650stk.jpg)

The CC2650STK is an 'IoT kit' with 10 sensors, a fancy case, and a radio unit that is capable of irradiating IEEE802.15.4 and BLE (or SMART or whatever they call it now).

 - [Official homepage](http://www.ti.com/tool/cc2650stk) 
 - [Another official homepage](http://www.ti.com/ww/en/wireless_connectivity/sensortag2015)
 - [Platform](http://www.ti.com/product/CC2650) <- CPU data sheet here

Use `BOARD=cc2650stk` for building RIOT for this platform.

## Components

The board has 20kB RAM and 128kB flash memory.

## Implementation Status

It's an ongoing process...

Right now, the UART, buttons, and LEDS work reliably.

## Toolchains

arm-none-eabi works fine.

## Programming and Debugging

You'll need [debugging hardware](http://processors.wiki.ti.com/index.php/CC13xx_CC26xx_Tools_Overview#Debuggers).
So far, the [XDS110 debug probe](http://www.ti.com/tool/CC-DEVPACK-DEBUG) has been tested. That bugger requires you to load a firmware onto it each time it powers up. The tool is contained in the Uniflash utility or the `CodeComposer Studio` from TI. Look for a folder called `uscif` in the installation directory, go to the folder `xds110` therein, and follow the instructions in the `ReadMe.txt`.

The process is relying on proprietary TI softsoftware. If you're on Windows you can use the stuff linked to on the product websites.

On Linux, there's an application called [Uniflash](http://www.ti.com/tool/uniflash). Sadly, you'll have to install the whole IDE just to get the scripting interface :-[

No idea about MacOSX.
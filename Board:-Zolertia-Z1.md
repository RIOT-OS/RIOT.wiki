# Components

| MCU | [MSP430F2671](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:z1#MSP430F2617_MCU_from_Texas_Instruments) |
|-----|-----------------------------------|
| Radio | [CC2420](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:z1#CC2420_Transceiver_from_Texas_Instruments_.2F_Chipcon) |
|  | [Embedded Ceramic Antenna](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:z1#Antennae) | 
| USB-to-Serial | [CP2102](http://zolertia.sourceforge.net/wiki/index.php/Mainpage:z1#CP2102_USB-to-UART_Bridge_Controller_from_SiLabs) |
| Sensors | [ADXL345](http://zolertia.sourceforge.net/wiki/index.php/Z1_Sensors#ADXL345_Accelerometer) 3-axis digital accelerometer |
|  | [TMP102](http://zolertia.sourceforge.net/wiki/index.php/Z1_Sensors#TMP102_Temperature) Thermometer from Texas Instruments |

# Layout

![layout](http://zolertia.sourceforge.net/wiki/images/4/4f/Z1-B-medium.png)

# Flashing

RIOT comes with a version of `goodfet.bsl` the flashing tool for MSP430 based platforms. 
Just link or copy it somewhere into your `$PATH` and you are good to go. 
e.g.
```Bash
$> cp /path/to/RIOT/dist/tools/goodfet/goodfet.bsl /usr/local/bin
```
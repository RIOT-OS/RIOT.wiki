**WARNING: This entry will be deprecated.** All content has been moved to [doc.riot-os.org](http://doc.riot-os.org/group__boards.html)
 
## Hardware

![WSN430](https://openwsn.atlassian.net/wiki/download/attachments/688171/wsn430-face.jpg?version=1&modificationDate=1378912962245&api=v2)

## MCU

| MCU 		| TI MSP430F1611	|
|:------------- |:--------------------- |
| Family	| MSP430 	|
| Vendor	| Texas Instruments	|
| Package       | 64 QFN |
| RAM		| 10Kb 	|
| Flash		| 48Kb			|
| Frequency	| 8MHz |
| FPU		| no				|
| Timers	| 2 (2x 16bit)	|
| ADCs		| 1x 8 channel 12-bit			|
| UARTs		| 2 				|
| SPIs		| 2	|
| I2Cs		| 1 	|
| Vcc		| 2.0V - 3.6V			|
| Datasheet / Reference Manual	| [Datasheet](http://www.ti.com/lit/gpn/msp430f1611) |
| User Guide	| [User Guide](http://www.mi.fu-berlin.de/inf/groups/ag-tech/projects/Z_Finished_Projects/ScatterWeb/moduleComponents/MSP430slau049f.pdf?1346661398)|

## Radio

There exist two versions of the board. Version 1.3b presents an open 868 MHz radio interface while version 1.4 has an IEEE 802.15.4 radio interface at 2.4 GHz.

### Version 1.3b

| RF Chip	       | Texas Instruments® CC1100 |
|:-------------------- |:------------------------- |
| Frequency Band       | 300-348MHz, 400-464 MHz, and 800-928 MHz |
| Standard compliance  | DASH7 compliant |
| Receive Sensitivity  | -94dBm typ |
| Transfer Rate	       | 500kBaud |
| RF Power	       | -30dBm ~ 10dBm	 |
| Current Draw	       | RX: 14.4mA TX: 16.9mA Sleep mode: 400nA
| RF Power Supply      | 2.1V ~ 3.6V |
| Antenna	       | Dipole Antenna / PCB Antenna	 |
| Datasheet            | [Datasheet](http://www.ti.com/lit/gpn/cc1100) |

### Version 1.4

| RF Chip	       | Texas Instruments® CC2420 |
|:-------------------- |:------------------------- |
| Frequency Band       | 2.4GHz ~ 2.485GHz |
| Standard compliance  | IEEE 802.15.4 compliant |
| Receive Sensitivity  | -95dBm typ |
| Transfer Rate	       | 250Kbps |
| RF Power	       | -25dBm ~ 0dBm	 |
| Range	               | ~120m(outdoor), 20~30m(indoor) |
| Current Draw	       | RX: 18.8mA TX: 17.4mA Sleep mode: 1uA
| RF Power Supply      | 2.1V ~ 3.6V |
| Antenna	       | Dipole Antenna / PCB Antenna	 |
| Datasheet            | [Datasheet](http://www.ti.com.cn/general/cn/docs/lit/getliterature.tsp?genericPartNumber=cc2420&fileType=pdf) |

## More information

[FIT/IoT-LAB Hardware](https://www.iot-lab.info/hardware/wsn430/)
# Overview:
The nRF51822 is a multi-protocol SoC ideally suited for Bluetooth® low energy and 2.4GHz ultra low-power wireless applications from Nordic Semiconductor. The nRF51822 is built around a 32-bit ARM® Cortex™ M0 CPU with 256kB flash + 16kB RAM. The embedded 2.4GHz transceiver supports Bluetooth low energy as well as 2.4GHz operation.

# Hardware:
![Nordic Semiconductor nrF51822 Development Kit](https://www.nordicsemi.com/var/ezwebin_site/storage/images/media/images/products/nrf51822-dk/422047-1-eng-GB/nRF51822-DK.jpg)

* Ultra low power consumption
    2.6 µA - All peripherals in idle mode - 13 mA - RX at 1 Mbps
* 2.4GHz Multi-protocol Radio
    Multi-protocol radio
    +4 dBm to -20 dBm output power
    -93 dBm RX sensitivity Bluetooth low energy mode
    -96 dBm RX sensitivity at 250 kbs
    -90 dBm RX sensitivity at 1 Mbs
    -85 dBm RX sensitivity at 2 Mbs
    2 Mbps/1 Mbps/250 kbps programmable on air data rate
* CPU
    32-bit ARM® Cortex™ M0 32-bit CPU
* Memory
    256/128 KB embedded flash
    16 KB RAM
* System Peripherals
    One 32 and two 16 bit timers with counter mode
    16 channel CPU independent Programmable Peripheral Interconnect (PPI)
    Encryption -128 bit AES ECB/CCM/AAR co-processor
    RNG
    RTC
    Temperature sensor
* GPIO
    Flexible GPIO pin configuration
    31 GPIO
    Up to 4 PWM
* Digital I/O
    Digital interfaces SPI Master/Slave, 2-wire Master (I2C compatible), UART (CTS/RTS)
    Quadrature decoder
* Analog I/O
    8/9/10 bit ADC - 8 configurable channels
    Low power comparator
* Oscillators
    16MHz XO
    16MHz RCOSC
    32HHx XO
    32kHz RCOSC
* Power Management
    Wide supply voltage range (1.8 V to 3.6 V)
    Flexible power management scheme
    On-chip DC/DC converter
    0.6 µA @ 3V OFF mode
    1.2 µA @ 3V OFF mode + 1 region RAM retention
    2.6 µA @ 3V ON mode, all blocks in idle mode
* S110 Bluetooth low energy protocol stack
    Bluetooth low energy stack
    Protocol manager
    SoC library

# Flashing the Device:
The nRF51822 PC10000 board is shipped with an on-board JLink debugger. However the PC10004/5 board uses an external flash tool as seen in the Image above. Under Linux, the easiest way flashing the nRF51822 is using the JLink tool(version >4.85) from [Segger](http://www.segger.com/jlink-software.html).

To interact with the board just start the tool using the following command:
`# JLinkExe -device nrf51822`


For RIOT itself there is a Flash-Script available. When using any of the Examples type in the following command:
`# Make -B clean flash`






# Components

| MCU   | [CC2538 (ARM Cortex-M3 with on-board 2.4GHz radio)](http://www.ti.com/product/CC2538) |
|-------|-----------------------------------------------------------------------------------------------------|
| Radio | Two radio interfaces (IEEE 802.15.4): [2.4GHz](http://www.ti.com/product/CC2538) and [863-950MHz](http://www.ti.com/product/CC1200) |
|  | RP-SMA connector for external antenna (with a RF switch to select either 2.4GHz/Sub-GHz radio)           | 
| USB-to-Serial | [CP2104](https://www.silabs.com/products/interface/Pages/cp2104-mini.aspx)                  |
| Peripherals | RTCC, built-in battery charger for LiPo batteries, External WDT (optional), Micro-SD |
| Others | RGB LED, power management block (150nA when the mote is shutdown)                         |

# Todo

The CC2538 is not fully supported yet, core components as 2.4GHz and I2C/SPI interfaces are currently not ported (but in progress).  The CC1200 is not ported also.

# Layout

![layout](http://i.imgur.com/4bV6lyYl.png)

# Flashing

The RE-Mote has built-in support to flash over USB using the BSL.  Previous versions required to unlock the bootloader by manually pressing the `user button` and `reset button`, but the current version handles the sequence with an on-board PIC, so automatically unlocks the bootloader upon flashing.

e.g.
```Bash
$ make BOARD=remote flash
```
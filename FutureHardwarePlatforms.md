# Future Hardware Platforms

This page should be a starting point for a discussion on: "What's the next primary Platform for RIOT?"

## Constraints
* RIOT is currently unable to run on a platform with more than one core
* RIOT currently support 16 and 32 Bit based hardware

## must have / must support
* ARM based
* low power platform
* one wireless interface
* some sort of sensors to play with
* at least as much ram/rom as the msba2
* USB for flashing

## should have
* first radio is 802.15.4 complaint
* second radio with more throughput than 802.15.4 (perhaps 802.11?)
* 32 bit based platform (easier to find) / 16 bit based follows
* an EXISTING community around this hardware
* not so expensive (50 € per device?)
* energy measurement feature
* open source hardware / software already existing

## nice to have
* Ethernet for debugging, logging, administration

# candidates for RIOT

## Arduino due
   * [shop](http://store.arduino.cc/eu/index.php?main_page=product_info&cPath=11_12&products_id=243)
   * no radio, no sensors -> buy extra
   * not so cheap
   * no energy measurement support?
   * fits to our requirements in the most points

## Thinkerforge
   * [shop](https://www.tinkerforge.com/en/shop/master-extensions.html?dir=asc&order=name)
   * no radio, no sensors -> buy extra
   * no energy measurement support?
   * not so cheap

## Raspberry Pi
   * [specs](http://elinux.org/RPi_Hardware)
   * not a low power platform
   * no radio, no sensors -> buy extra
   * no energy measurement support?
   * too much ram/rom
   * biggest community
   * cheaper than the others
   * ethernet
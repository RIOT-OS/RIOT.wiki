# Create a generic Raspian image with 6LoWPAN support

## Objectives

This guide shows how to create a modified Raspian Image that supports 6LoWPAN and runs on any variant of the Raspberry Pi, namely B, B+, and 2B. Step-by-step we will do the following:

* prepare an initial Raspian image
* configure and build Linux Kernels for Pi B,B+, and 2B
* install these Kernels into Raspian
* install WPAN tools and configure 6LoWPAN devices

## Prepare the Raspberry Pi

## New Linux Kernels for the Pi

### Download sources

* create a base directory and change owner to your user:
```
sudo mkdir -p /opt/src/rpi_wpan
sudo chown <your-username> /opt/src/rpi_wpan
cd /opt/src/rpi_wpan
```

* clone Raspberry Pi Linux-Kernel from Github
```
git clone --depth 1 https://github.com/raspberrypi/linux.git linux-rpi
```

* we don't want to mix things between Pi B,B+ and Pi 2B, so just do it again
```
git clone --depth 1 https://github.com/raspberrypi/linux.git linux-rpi2
```

* we also need latest firmware files
```
git clone --depth 1 https://github.com/raspberrypi/firmware.git firmware
```

* now we should have 3 directories under `/opt/src/rpi_wpan/` namely `firmware`, `linux-rpi`, and `linux-rpi2`

### Build and Configure the Kernel 

#### special steps for for Raspi B and B+

* change directory to `/opt/src/raspi-wpan/linux-rpi`
* initials Kernel configuration with:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2835_defconfig
```

* edit `arch/arm/boot/dts/bcm2835-rpi-b.dts`, and append at the following `spi0` configuration:
```
&spi0 {
  status="okay";
  spidev@0{
    status = "disabled";
  };
  spidev@1{
    status = "disabled";
  };
  at86rf233@0 {
    compatible = "atmel,at86rf233";
    reg = <0>;
    interrupts = <23 4>;
    interrupt-parent = <&gpio>;
    reset-gpio = <&gpio 24 1>;
    sleep-gpio = <&gpio 25 1>;
    spi-max-frequency = <6000000>;
    xtal-trim = /bits/ 8 <0x0F>;
  };
};
```
* do the same for B+, in file `arch/arm/boot/dts/bcm2835-rpi-b-plus.dts`

#### special steps specific to Raspi 2B
* change directory to `/opt/src/raspi-wpan/linux-rpi2`
* initials Kernel configuration with:
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2709_defconfig
```

* edit `arch/arm/boot/dts/bcm2709-rpi-2-b.dts`, and modify section `spi0` as follows:
```
&spi0 {
    pinctrl-names = "default";
    pinctrl-0 = <&spi0_pins>;
    status="okay";
    spidev@0{
        compatible = "spidev";
        reg = <0>;      /* CE0 */
        #address-cells = <1>;
       #size-cells = <0>;
       spi-max-frequency = <500000>;
       status = "disabled";
    };

    spidev@1{
        compatible = "spidev";
        reg = <1>;      /* CE1 */
        #address-cells = <1>;
        #size-cells = <0>;
        spi-max-frequency = <500000>;
        status = "disabled";
    };
    at86rf233@0 {
        compatible = "atmel,at86rf233";
        reg = <0>;
        interrupts = <23 4>;
        interrupt-parent = <&gpio>;
        reset-gpio = <&gpio 24 1>;
        sleep-gpio = <&gpio 25 1>;
        spi-max-frequency = <6000000>;
        xtal-trim = /bits/ 8 <0x0F>;
    };
};
```

* _Note_: do not append this section, you have to modify it inline!!

#### Kernel menuconfig (all Pi variants)

With the previous steps we configured the SPI for the Atmel IEEE 802.15.4 transceiver, now we have add Kernel support for IEEE 802.15.4 and 6LoWPAN.

* run Kernel configuration with
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
```

* enable general support for 802.15.4 and 6LoWPAN, goto:
```
Networking support
  --> Networking options
    --> IEEE Std 802.15.4 Low-Rate Wireless Personal Area Networks support
```
* check all boxes (submenu too) and set them to `<M>` to build the required Kernel module
* go back to top menu using `<EXIT>` in the bottom menu
* next we add the network driver support, i.e., for the Atmel transceiver; goto:
```
Device Drivers
  --> Network device support
    --> IEEE 802.15.4 drivers
```
* again check all boxes with `<M>`, submenus too and go back to the top menu
* finally we set some boot options, goto:
```
Boot options
  --> () Default kernel command string
```
* in the popup box enter:
```
console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait
```
* go back to the top menu again and exit, saving the configuration with `<OK>``
* do this for both Pi configurations

#### build Kernel and modules (all Pi variants)
# This is work in progress and just hacked together for now...

## Objective

Install a fairly new (next) Linux kernel on a raspberry pi, which is able to run IEEE802.15.4 devices (i.e. the Atmel AT86RF233) and 6LoWPAN.


## These are the results of a long night:

**NOTE** There is much room for improvement here, so follow the steps with caution :-)

#### Flash the current of-the-shelf raspian image

#### Get a toolchain that supports arm-linux-gnueabihf- (with hard fp)

#### For debugging, connect a UART adapter to the Pi, see for pinout:
 http://elinux.org/RPi_Low-level_peripherals

#### Take the official raspberry pi kernel (branch rpi-4.0.y):
```
git clone git@github.com:raspberrypi/linux.git linux-rpi
cd linux rpi
git checkout rpi-4.0.y
```

#### On top get the newest raspberry firmware (branch: next):
```
git clone git@github.com:raspberrypi/firmware.git firmware
cd firmware
git checkout next
```

#### Activate modules and patch the device tree as described in
http://openlabs.co/blog/archives/1-6LoWPAN-kernel-on-a-Raspberry-Pi
Don't forget the lib dir

Follow these sections:

- cross-compiling
- building the Linux kernel
- patching the device tree


#### But also add the option:
```
 Boot options -> Use appended device tree blob to zImage
```
-- is this needed? --

#### Build the kernel as described in
http://elinux.org/Raspberry_Pi_Kernel_Compilation

#### Copy Kernel and Modules and Firmware to the boot dir of the Pi as described in
http://elinux.org/Raspberry_Pi_Kernel_Compilation

#### Also copy over the vp dir in the hf version (whatever it does), see also
http://elinux.org/Raspberry_Pi_Kernel_Compilation

#### Add a config.txt file with options from
https://github.com/raspberrypi/linux/wiki/How-to-boot-using-device-tree
(but remove the option `init_emmc_clock`)

#### reboot and hope!


### Now, on the Pi, install the userspace tools:

#### install some needed packets on the Pi: 
```
sudo apt-get install libnl-3-dev libnl-genl-3-dev
```

####~~get them from here:~~
https://github.com/linux-wpan/wpan-tools

The current master seems to fail while configuring...

#### ~~run autoconf and make the thing~~
```
cd wpan-tools
./autogen.sh
./configure 
```

#### get them frome here, then:
http://wpan.cakelab.org/releases/wpan-tools-0.4.tar.gz

### unzip and build them
```
tar xfvz wpan-tools-0.4.tar.gz
cd wpan-tools-0.4.tar.gz
./configure
make
sudo make install
```

## Now it should work? 
For testing, follow some of the instructions at 
http://wpan.cakelab.org/#_how_to_8217_s

# How-to install and use 6LoWPAN on a Raspberry Pi with Linux Kernel 4.0.5+

## Objective
This how-to will guide you to:
* configure the Raspberry Pi Kernel for 802.15.4 and 6LoWPAN
* show you how to patch support for the [openlabs Raspberry-Pi-802.15.4-radio]([http://openlabs.co/OSHW/Raspberry-Pi-802.15.4-radio)
* compile a recent Linux kernel (rpi-4.0.y) for the Raspberry Pi
* and use the new built Kernel on your RasPi

## Make a first clean run (Prepare the RasPi)
To start off, we obtain the official and latest Raspbian image and flash it on our SDCard.
- We download the official latest [Raspbian image](https://www.raspberrypi.org/downloads/) (scroll down a bit),
- and follow the [guides](https://www.raspberrypi.org/documentation/installation/installing-images/README.md) to flash it on our SDCard.
- Then we Plug the SDCard and fire our RasPi.
 - Note if you login the first time, the username is `pi` and the password is `raspberry`
 - Second note watch out if you have a **german keyboard layout**, the keys `y` and `z` are switched.
- In the first run we set the filesystem to be expanded and if desired set additional options for the system using the `raspi-config` tool and let the RasPi reboot when we finished.
- After the reboot we login and first update the system entering `sudo apt-get update` and `sudo apt-get upgrade`.

## Get a new RasPi Kernel (on a Linux Host)
We focus on cross compilation here, since we don't want to spend a night watching the build process ;).  
First we obtain an appropriate and recent Cross GCC to build the Kernel.  
The RasPi rquires an `arm-gnueabihf` GCC for `cortex a7` processors.
So, the [Linaro GCC 4.9](http://releases.linaro.org/14.11/components/toolchain/binaries/arm-linux-gnueabihf/) is our candidate here.  
We download the appropriate `tar.xz` file and decompress it.
Now we open a terminal and export the path to the newly decompressed GCC bin directory.
We type `export PATH=$PATH:/home/<myusername>/Downloads/gcc-linaro-4.9-2014.11-x86_64_arm-linux-gnueabihf/bin`.  
To test if the export succeeded we type `arm-linux-gnueabihf-gcc --version` and should be provided with the version information of our cross compiler.  
If not, the path export seems to be failed, you can check it by type in `$PATH` in the terminal.
Note, if you use a 64 bit Linux you may also need multilib support.

Now we get the RasPi latest Kernel sources from their [Git repository](https://github.com/raspberrypi)
```
git clone https://github.com/raspberrypi/linux.git linux-rpi
cd linux rpi
git checkout rpi-4.0.y
cd ..
```
and the latest firmware
```
git clone https://github.com/raspberrypi/firmware.git firmware
cd firmware
git checkout next
cd ..
```
### Configure the new kernel
First we configure the sources with an appropriate configuration for the RasPi.
We switch in the kernel source folder, typing `cd linux-rpi` followed by
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- bcm2835_defconfig
```
This setups the kernel with an initial configuration.

Now we need to enable 802.15.4 and 6LoWPAN plus setup the supported devices.
We basically follow the [Openlabs guide](http://openlabs.co/blog/archives/1-6LoWPAN-kernel-on-a-Raspberry-Pi) to provide an appropriate configuration for 802.15.4, 6LoWPAN using an AT86RF233 SPI transceiver.
Contrary to the guide we first patch the device tree, adding the `SPI` part to `arch/arm/boot/dts/bcm2835-rpi-b.dts`.
We load the file in our favorite editor and append the following part at the end of the file:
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
		interrupts = <23 1>;
		interrupt-parent = <&gpio>;
		reset-gpio = <&gpio 24 1>;
		sleep-tpio = <&gpio 25 1>;
		spi-max-frequency = <500000>;
	};
};
```

Then we type
```
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- menuconfig
```
and start to configure/enable the desired features, which are:
* Enable 802.15.4 devices, we go to:
```
Networking support
  --> Networking options
    --> IEEE Std 802.15.4 Low-Rate Wireless Personal Area Networks support
```
enable the item if not already enabled, and enter the sub-menu.  
There we set all options either to be loaded as module `<M>` or as direct part of the kernel `<*>`.
We `< Exit >` back to `Networking options` and set `6LoWPAN Support` if not already set.
Then we go back to root menu.

* Enable our 802.15.4 devices (e.g. our AT86RF233 SPI transceiver)
We go to:
```
Device Drivers
  --> Network device support
    --> IEEE 802.15.4 drivers
```
enable it if not already enabled, and enter the sub-menu.  
There we set our driver(s) either to be loaded as module `<M>` or as direct part of the kernel `<*>`,
e.g. `<M>   AT86RF230/231/233/212 transceiver driver`.
Then we go back to root menu.

* Put in Boot options
We go to:
```
Boot options
  --> () Default kernel command string
```
hit the enter key and type `console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 root=/dev/mmcblk0p2 rootfstype=ext4 rootwait` in the input field. We hit `< Ok >` and got back to the root menu.

There we hit `< Save >` and store the configuration in the proposed file (`.config`), and `< Exit >` the kernel configuration menu.


### Build the new kernel
After the configuration process we type
```
CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm make zImage modules dtbs -j8
```
and have break.  
When finished we collect all built modules together in a `.mods` folder.
```
CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm INSTALL_MOD_PATH=.mods make modules_install
```

### Use the new kernel
Now that we built a recent kernel we copy it, the modules and the firmware to our SDCard.
First the kernel:
```
$ sudo cp arch/arm/boot/dts/*.dtb /media/<myusername>/boot/
$ sudo cp arch/arm/boot/dts/overlays/*.dtb* /media/<myusername>/boot/overlays
$ sudo scripts/mkknlimg arch/arm/boot/zImage /media/<myusername>/boot/kernel.img

```
After this is finished we copy the modules and the built firmware
```
$ sudo cp -r .mods/lib/* /media/<myusername>/<SDCardpatitionname>/lib
```
and the prebuilt firmware
```
$ cd ..
$ cd firmware
$ sudo rm -rf /media/<myusername>/<SDCardpatitionname>/opt/vc
$ sudo cp -r hardfp/opt/* /media/<myusername>/<SDCardpatitionname>/opt
```

As last step we need to tell the bootloader which device configuration it should use, i.e. `bcm2835-rpi-b.dtb`.
We fire our favorite editor open the `/media/<myusername>/boot/config.txt`, append
```
device_tree=bcm2835-rpi-b.dtb
device_tree_address=0x100
```
at the end and save.

Now we unmount the SDCard, plug it in the RasPi and let it boot.
If everything went fine, we should see the usual boot process.
If you see a colored screen permanently (in case you plugged a monitor to your RasPi) something went wrong.


## Build and install the WPAN tools
After logging in, we need the WPAN tools to setup and use one of our 802.15.14 devices.
First we need to install the `dh-autoreconf` package to be able to build the recent WPAN tools.
We type
```
sudo apt-get install dh-autoreconf
```

Then we clone the latest wpan-tools sources
```
git clone https://github.com/linux-wpan/wpan-tools
cd wpan-tools
```
build them
```
./autogen.sh
./configure CFLAGS='-g -O0' --prefix=/usr --sysconfdir=/etc --libdir=/usr/lib
make
```
and finally install them
```
sudo make install
```

For testing, follow some of the instructions at 
http://wpan.cakelab.org/#_how_to_8217_s
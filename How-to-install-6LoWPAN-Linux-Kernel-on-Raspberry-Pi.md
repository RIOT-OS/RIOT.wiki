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
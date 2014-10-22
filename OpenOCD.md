## Description

[OpenOCD](http://openocd.sourceforge.net/) (the open on-chip debugger) is an open source tool for debugging and flashing microcontrollers. In RIOT we try to use this tool for as many platforms as possible to reduce the overhead of having to keep track of many different (and sometimes proprietary) tools.

## Versions

Many of the boards supported by RIOT use top-edge hardware that is only supported by very recent versions of OpenOCD. The OpenOCD versions that come with Linux distributions (e.g. 0.7.0 in Mint 17) are mostly not up-to-date. For this reason we recommend that you manually build the current upstream version.

## How to build/install

The following steps are for building and installing OpenOCD under Linux Mint 17. But this howto should work unchanged also for recent Ubuntu versions. For other Linux distributions the steps have to slightly altered, Windows is TODO.

### Linux Mint

1. Install prerequisites

`apt-get install build-essential autoconf automake libtool libusb-dev libusb-1.0-0-dev libhidapi-dev`

2. Clone the OpenOCD git repository

`git clone git://git.code.sf.net/p/openocd/code openocd`

3. Switch into the directory

`cd openocd`

4. Bootstrap the build envoronment

`./bootstrap`

5. Call configure. Make sure all devices are put to `yes` in the configuration summary

`./configure`

6. Build the thing

`make`

7. Install it

`sudo make install`

8. Test if everything worked out properly

`openocd --version`

This should give you the version you have just build, probably something like `0.9.0-dev-xxxx`. Voila, thats it!

### OS X

1. Using [homebrew](http://brew.sh/) one can install the most recent version of openocd by

`brew install openocd --HEAD`

2. Test if everything worked out properly

`openocd --version`

This should give you the version you have just build, probably something like `0.9.0-dev-xxxx`. Voila, thats it!

## Transports and board support

To figure out if a board is supported by OpenOCD it's best to a look on the scripts that come with OpenOCD. On Ubuntu/Mint these are put into `/usr/local/share/openocd/scripts/`. 
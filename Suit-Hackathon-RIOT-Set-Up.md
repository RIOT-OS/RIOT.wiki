# Riot Set-Up

## Set-up

There are multiple options to setup and run this project. You will choose one or the other depending on the kind of use you might give RIOT in the future. If this might be a one time/casual development I would recommend using the install script (option 3) or using Vagrant (option 1), but you will need to install VirtualBox, Vagrant and save a VirtualBox image locally.

With some of the same restrictions in mind you can use docker, the image we generated has all the needed RIOT tools for building plus the tools to flash nucleo-l152 and smar21-xpro. You will only have to install pyserial, picocom or any other terminal. The only problem is that flashing the nucleo-l152 from docker sometimes fails to reset it, even though it was correctly programed.

If you might use RIOT a little more often you might think about installing the whole tool-chain directly on your computer. To do this you can follow to path, do it yourself following option 4 or following option 3. Option 3 is a script written by jia200x that takes cares of installing all the needed tools for this project. I would recommend following 3.

#### 1 . Quick Setup using a Virtual Machine (RECOMMENDED FOR THIS TUTORIAL)

* Install and set up [git](https://help.github.com/articles/set-up-git/)
* Install latest [VirtualBox](https://www.virtualbox.org/wiki/Downloads) & [VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads) for **your system**, make sure it's the latest version (5.2).
* Install [Vagrant](https://www.vagrantup.com/downloads.html). **Don't install with `sudo apt-get install vagrant`** (it will install an older version), download the package from the link and then `
sudo dpkg -i <vagrant_<version>.deb>`
* Linux, OSX:
    * `git clone --recursive  https://gitlab.com/Inria-Chile/bootcamp/node.git`
* Windows:
    * set `git config --global core.autocrlf input` before cloning
    * clone the `node` and the `RIOT` submodule as follows:
    ```Shell
    git clone  https://gitlab.com/Inria-Chile/bootcamp/node.git
    node
    git submodule update --init --recursive
    ```
* Run `vagrant up` and `vagrant ssh` from the projects dir (riot_session), the password for vagrant is "vagrant". See the [Vagrant RIOT Setup](https://github.com/RIOT-OS/RIOT/blob/master/dist/tools/vagrant/README.md) for a more general explanation (If you have an error or timeout during vagrant up check the NOTE below).

* For Linux Host Systems: Additionally, in order to allow USB access from within the guest system, the host system user must be a member of the vboxusers group (see [here](https://www.virtualbox.org/manual/ch02.html#idm1051)), or just run `usermod -a -G vboxusers $USER`

NOTE: in some computer you need to enable virtualization technologies for VirtualBox to work. This must be don in the BIOS. This will vary depending on computer manufacturer but you can find [here](https://support.lenovo.com/cl/en/solutions/ht500006) a reference on how yo do it.

#### 2 . Setup using docker (tested only on linux)

* Requirements

  * some kind of terminal must be installed on your (pyserial, [picocom](https://linux.die.net/man/8/picocom))
  * docker must be installed
  * add dialout and plugdev permissions to current user (or allways run with sudo)
      $ sudo usermod -a -G dialout $USER
      $ sudo usermod -a -G plugdev $USER

* clone RIOT repo:
```Shell
git clone  https://github.com/
```

* Compile the code

`make -f Makefile.docker.mk build SRCDIR=<src_directory of application> BOARD=<board_name> <... other RIOT variables...>`

* Flash the code:

`make -f Makefile.docker.mk flash SRCDIR=<src_directory of application> BOARD=<board_name> <... other RIOT variables...>`

* Open serial terminal:

`make -f Makefile.docker.mk term RIOT_TERMINAL=<some terminal> SRCDIR=<src_directory of application> BOARD=<board_name> <... other RIOT variables...>`


#### 3 . Regular Setup using install script (works for linux)

* Download and run this [script](https://github.com/fjmolinas/RIOT-scripts/blob/master/RIOT_Tutorial_Installer_Ubuntu.sh)
* clone RIOT repo:
```Shell
git clone  https://github.com/
```
#### 4 . Regular Setup without using a VM (recommended for RIOT development)

* Install and set up [git](https://help.github.com/articles/set-up-git/)
* Install the build-essential packet (make, gcc etc.). This varies based on the operating system in use.
* Install [Native dependencies](https://github.com/RIOT-OS/RIOT/wiki/Family:-native#dependencies)
* Install [OpenOCD](https://github.com/RIOT-OS/RIOT/wiki/OpenOCD)
* Install [GCC Arm Embedded Toolchain](https://launchpad.net/gcc-arm-embedded)
* On OS X: install [Tuntap for OS X](http://tuntaposx.sourceforge.net/)
* [additional tweaks](https://github.com/RIOT-OS/RIOT/wiki/Board:-Samr21-xpro) necessary to work with the targeted hardware (ATSAMR21)
* Install `netcat` with IPv6 support (if necessary)

  ```bash
  sudo apt-get install netcat-openbsd
  ```

* clone RIOT repo:
```Shell
git clone  https://github.com/
```

### Pointers

All the basic modules used for this project

* [gcoap](https://riot-os.org/api/gcoap_8h.html)
* [gnrc](https://riot-os.org/api/group__net__gnrc.html)

# References

* RIOT documentation: https://riot-os.org/api
* RIOT page: https://riot-os.org/
* RIOT github: https://github.com/RIOT-OS/RIOT
* Coap Specs (RFC 7252): https://tools.ietf.org/html/rfc7252
* SUIT architecture draft: https://datatracker.ietf.org/doc/draft-ietf-suit-architecture/
* SUIT CBOR Serialization format: https://datatracker.ietf.org/doc/draft-moran-suit-manifest/

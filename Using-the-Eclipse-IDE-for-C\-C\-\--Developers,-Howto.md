This brief howto is meant as a quick guidance to start developing using RIOT-OS and eclipse.
It should give at least a hint how to start developing with eclipse.
Right now this howto is focused on the `native` and the `msba2` board.

## Prerequisites
Before we start it is assumed that:
 
* the OS used for development is equipped with a working and somehow current GCC toolchain (`native`)
* the OS used for development is equipped with a working and somehow current gcc-arm-none-eabi cross toolchain (`msba2`)
* the RIOT GIT-repositories including RIOT, boards and projects have been cloned,
* and the Eclipse IDE for C/C++ Developers is installed/available.

### The host System of the Howto
* The machine used in this howto is a x86 running Ubuntu 10.04 on it.
* The used toolchain is a gcc-4.6 obtained by using the Ubuntu **apt-get** command:
`sudo apt-get install build-essential` for the `native` port and
* a gcc-arm-none-eabi cross toolchain for the `msba2` port.
* The RIOT repos have been cloned to `/home/riotdev/Desktop/devRIOT/`.
Head over to the [getting started guide](http://riot-os.org/doc/getting_started.html) for a quick guide how to get the required RIOT sources used in this tutorial.
* And the Eclipse IDE for C/C++ Developers is used, which can be downloaded from here: [eclipse download](http://www.eclipse.org/downloads/).

### Setup the eclipse IDE for RIOT development
Please note: we use the `default-native` project cloned to the `./devRIOT/projects` directory to start development with `native`, and the `default` project for `msba2`.

1. Start the eclipse IDE and switch to the workbench
1. Now we create a new **Makefile project with existing code**  by clicking on: **File→New→Makefile Project with Existing Code**
1. A new window shows up asking for the directory containing the source and the Makefile. 

* for `native` we select the location of the `default-native` project and choose the **Linux GCC** in the **Toolchain and indexer Settings** 
* for `msba2` we select the location of the `default` project and choose **\<none\>**


After a click on the **Finish** button the project appears in the eclipse **Project Explorer** tab. Opening the `main.c` welcomes us with a bunch of unresolved inclusions warnings and some errors about unresolved
types.

### Resolving the Warnings and Errors
We have to set the location of the currently unresolvable types and includes appeared after adding the
new **Makefile project with existing code**

1. We go to the **Project→Properties**
1. There we navigate to **C/C++ General→Paths and Symbols**

Here we setup the include directories of the header files used by the `default-native` project or the `msba2` project respectively to enable the eclipse IDE to find them.
The necessary include paths can be viewed (recognized) from the `Makefile` of either project, in the line
which starts with `export INCLUDES =` (one of the lines close to the end)

The following specific include paths for `native` in this howto would be:
* /home/riotdev/Desktop/devRIOT/boards/native/include
* /home/riotdev/Desktop/devRIOT/RIOT/cpu/native/include

and the specific include paths for `msba2` would be:
* /home/riotdev/Desktop/devRIOT/boards/msba2/include
* /home/riotdev/Desktop/devRIOT/boards/msba2-common/include
* /home/riotdev/Desktop/devRIOT/RIOT/cpu/lpc2387/include   **(Note: [lpc2387](https://github.com/RIOT-OS/RIOT/tree/master/cpu/lpc2387) is the msba2 cpu)**
* /home/riotdev/Desktop/devRIOT/boards/arm_common/include

_Note: use only the includes for `native` **OR** `msba2`_

For either configuration the following common paths have to be set:
* /home/riotdev/Desktop/devRIOT/RIOT/core/include
* /home/riotdev/Desktop/devRIOT/RIOT/sys/lib
* /home/riotdev/Desktop/devRIOT/RIOT/sys/include
* /home/riotdev/Desktop/devRIOT/RIOT/drivers/include
* /home/riotdev/Desktop/devRIOT/RIOT/drivers/cc110x ng/include

As we chosen **\<none\>** in the **Toolchain and indexer Settings** for `default` (`msba2`) we have to add paths for the cross toolchain includes: 
_Note: the cross compiler toolchain is not installed into the tutorial host's default location but in `/home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/`._

* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/include
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/gcc-arm-none-eabi/include
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/gcc-arm-none-eabi/c++/4.7
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/gcc-arm-none-eabi/c++/4.7/backward
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/gcc-arm-none-eabi/include/machine
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/lib/gcc-arm-none-eabi/4.7/include
* /home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/gcc-arm-none-eabi/4.7/include-fixed

While chosen **Linux GCC** in the **Toolchain and indexer Settings** for `default-native` (`native`) these paths were set automaticly.

To enable eclipse compiling with the cross toolchain (`arm-none-eabi-*`) we
* navigate to **C/C++ Build→Environment**
* click at **Add...**, name a new variable `PATH` and click OK
* we click **Edit...** and add `/home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/bin:` at the beginning of the Value filed and click **OK**.
* Then we click again at **Add...**, name a new variable `LD_LIBRARY_PATH` and click **OK**
* we click **Edit...** and add `/home/riotdev/Desktop/devRIOT/gcc-arm-none-eabi-4_7/lib:` at the beginning of the Value filed and click **OK**.

After setting the right include directories and the path Environment variables in for `msba2`, a click on **OK** or the **Apply** button updates with the new settings and the warnings and errors are resolved.

### The RIOT Source
Now that we introduced the include paths of RIOT to eclipse we have to setup the paths for the RIOT
source code:

1. We go to the **Project→Properties**
1. There we navigate to **C/C++ General→Paths and Symbols**
1. We select the **Source Location** Tab, and
1. click on the **Link Folder...** button

Now we are presented with a new window. There we select the **Link to folder in the filesystem** and
browse to the root of RIOT to select it.
After confirming the changed **Properties**, the RIOT root folder is linked into the project and can be
browsed, accessed and found by eclipse. 

With this setup you should be able to start developing and joining the RIOT.

This litte howto ends here for now. I hope it was somehow helpful. So, Happy RIOT-ing!
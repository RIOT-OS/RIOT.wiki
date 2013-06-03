This brief howto is meant as a quick guidance to start developing using RIOT-OS and eclipse.
It should give at least a hint how to start developing with eclipse.
Right now this howto is focused **only** on the `native-board`.

## Prerequisites
Before we start it is assumed that:
 
* the OS used for development is equipped with a working and somehow current GCC toolchain
* the RIOT GIT-repositories including RIOT, boards and projects have been cloned,
* and the Eclipse IDE for C/C++ Developers is installed/available.

### The host System of the Howto
* The machine used in this howto is a x86 running Ubuntu 10.04 on it.
* The used toolchain is a gcc-4.6 obtained by using the Ubuntu **apt-get** command:
`sudo apt-get install build-essential`
* The RIOT repos have been cloned to `/home/riotdev/Desktop/devRIOT/`.
Head over to the [getting started guide](http://riot-os.org/doc/getting_started.html) for a quick guide how to get the required RIOT sources used in this tutorial.
* And the Eclipse IDE for C/C++ Developers is used, which can be downloaded from here: [eclipse download](http://www.eclipse.org/downloads/).

### Setup the eclipse IDE for RIOT development
Please note: we use the `default-native` project cloned to the `./devRIOT/projects` directory to start development.

1. Start the eclipse IDE and switch to the workbench
1. Now we create a new **Makefile project with existing code**  by clicking on: **File→New→Makefile Project with Existing Code**
1. A new window shows up asking for the directory containing the source and the Makefile. We select the location of default-native and choose the Linux GCC in the Toolchain and indexer Settings followed by click on the Finish button

After a click on the **Finish** button the project appears in the eclipse **Project Explore**r tab. Opening the `main.c` welcomes us with a bunch of unresolved inclusions warnings and some errors about unresolved
types

### Resolving the Warnings and Errors
We have to set the location of the currently unresolvable types and includes appeared after adding the
new **Makefile project with existing code**

1. We go to the **Project→Properties**
1. There we navigate to **C/C++ General→Paths and Symbols**

Here we setup the include directories of the header files used by the `default-native` project to enable
the eclipse IDE to find them.
The necessary include paths can be viewed (recognized) from the `Makefile` of the project, in the line
which starts with `export INCLUDES =` (one of the lines close to the end)

The resulting include paths in this howto would be:
* /home/riotdev/Desktop/devRIOT/boards/native/include
* /home/riotdev/Desktop/devRIOT/RIOT/core/include
* /home/riotdev/Desktop/devRIOT/RIOT/cpu/native/include
* /home/riotdev/Desktop/devRIOT/RIOT/sys/lib
* /home/riotdev/Desktop/devRIOT/RIOT/sys/include
* /home/riotdev/Desktop/devRIOT/RIOT/drivers/include
* /home/riotdev/Desktop/devRIOT/RIOT/drivers/cc110x ng/include

After setting the right include directories and a click on **OK** or the **Apply** button, the project is updated with the new paths and the warnings and errors are resolved.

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
browsed and accessed. With this setup you should be able to start developing and joining the RIOT.

This litte howto ends here for now. I hope it was somehow helpful. So, Happy RIOT-ing!

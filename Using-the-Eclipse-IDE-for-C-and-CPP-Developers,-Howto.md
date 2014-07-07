This brief howto is meant as a quick guidance to start developing using RIOT-OS and eclipse.
It should give at least a hint how to start developing with eclipse.
Right now this howto is focused on the `native` and the `msba2` board.

## Prerequisites
Before we start it is assumed that:
 
* the OS used for development is equipped with a working and somehow current GCC toolchain (`native`)
* the OS used for development is equipped with the recommended or somehow current gcc-arm-none-eabi cross toolchain (`msba2`)
* the RIOT GIT-repository have been cloned, (head over to the [getting started guide](http://riot-os.org/doc/getting_started.html) if you're uncertain how to obtain the RIOT source)
* and the [Eclipse IDE](http://www.eclipse.org/downloads/) for C/C++ Developers is installed/available.

###### Please note, for this tutorial: 
* we use the `hello-world` example
* we use the [Linaro Toolchain Binaries](https://launchpad.net/gcc-arm-embedded) GCC in version 4.8 for ARM cross compillation

### Setup the eclipse IDE for RIOT development
1. Start the eclipse IDE and switch to the workbench
1. Now we create a new **Makefile project with existing code**  by clicking on: **File→New→Makefile Project with Existing Code**
1. A new window shows up asking for the directory containing the source and the Makefile. 

* for `native` we select the main directory of RIOT and choose the **Linux GCC** in the **Toolchain and indexer Settings** and click **Finish**
* for `msba2` we select the main directory of RIOT and choose the **\<none\>** in the **Toolchain and indexer Settings** and click **Finish**

### Installing [GNU Arm eclipse Plug-ins](http://gnuarmeclipse.livius.net/blog/)
1. We click on **Help→Install New Software**, which opens an **Install** window
1. In the **Work with:** field we type `http://gnuarmeclipse.sourceforge.net/updates` and click **Add...**
1. We select `GNU ARM C/C++ Cross Development Tools` and click `Next >` presentig us the **Install details**
1. After checking the details we click `Next >` again presenting us the **Review Licenses** view
1. To install the plug-ins we accept the `Eclipse Foundation Software User Agreement` and click **Finish**

### Setting up the the cross toolchain
1. We select the RIOT project in the **Project explorer** and click the **Project→Properties** menu.
1. In the new **Properties for RIOT** window we select **Tool Chain Editor**
1. In the new view we uncheck the **Display compatible toolchains only**
1. and select the **Cross ARM GCC** from the **Current toolchain:** dropdown menu
1. We click on **Settings** and set the **Global path** to the `bin` folder of the toolchain 
(e.g. `/home/user/Development/toolchains/gcc-arm-none-eabi-4_8-2014q1/bin`)
1. Then we **Apply** the changes and click **OK**

### Preparing variables
1. We select the RIOT project in the **Project explorer** and click the **Project→Properties** menu.
1. There we select **Build Variables** and click on **Add...** opening the **Define a New Variable** window
1. Using a speaking **Variable Name:**, i.e. **`RIOT_PROJECT`** we set the **Value:** to **`examples/hello-world`** 
1. We create another variable **`RIOT_BOARD`** with **`msba2`** **OR** **`native`** as value (i.e. the actual used board for development)
1. We **Apply** the changes and click **OK**

### Setup our environment
1. We select the RIOT project in the **Project explorer** and click the **Project→Properties** menu.
1. In the presented **Properties for RIOT** window select **C/C++ Build** 
1. we uncheck **Use default build command**,
1. and add the previously specified **`RIOT_BOARD`** variable to our build (i.e. **`${cross_make}  BOARD=${RIOT_BOARD}`**)
1. Then we add the project path to the **Build Location** using the **`RIOT_PROJECT`** variable (i.e. **`${workspace_loc:/RIOT}/${RIOT_PROJECT}`**)
1. _Optionally for debugging in `native` we append **`all-debug`** as build command additionally_
1. Then we **Apply** the changes and click **OK**

After setting the project properties we build the set project by clicking **Project→Build All**.

### Setting parameters for our specific project (native)
1. We click on **Run→Run Configurations...** which opens the **Run Configurations** window
1. There we add a **new launch configuration** (if not already present)
1. Now we adjust the **C/C++ application:** path to the just now built executable relative from the RIOT main folder, i.e. `examples/default/bin/native/default.elf`
1. We hit the **Apply** button and if everything went right,
1. hitting the **Run** button executes our built project 

_Repeat the setup for **Debug Configurations** if not applied automatically by Eclipse, to enable debugging._

### Setting parameters for our specific project (msba2)
Flashing and connecting **`msba2`** requires to build the **`./RIOT/boards/msba2-common/tools`**.
So we fire up a terminal, switch to the **`./tools`** folder and execute **`make`** generating two executables in **`./tools/bin`**

1. **`lpc2k_pgm`** used to flash the built codeimage **`msba2`** board
1. **`pseudoterm`** used to communicate with the **`msba2`** board

We change to **`./RIOT/boards/msba2-common/tools/bin`** and create two shell scripts:

* we type **`touch flash.sh && chmod a+x flash.sh`** 
* and **`touch terminal.sh && chmod a+x terminal.sh`**

Using a text editor we open the **`flash.sh`** file and add:
``` sh
#!/bin/bash
TOOLPARAMETER="lpc2k_pgm $1 $2"
TOOLDIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
xterm -e "sudo $TOOLDIR/$TOOLPARAMETER"
```
Then we open the **`terminal.sh`** file and add:
``` sh
#!/bin/bash
TOOLPARAMETER="pseudoterm $1"
TOOLDIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
xterm -e "$TOOLDIR/$TOOLPARAMETER"
```
Back to eclipse, we click on **Run→External Tools→External Tools Configurations...**
###### Flashing:

1. In the new window we create a new configuration for flashing using a speaking name (e.g. `flash_msba2`)
1. We select the **`flash.sh`** script in the **Location:** filed
1. Then we add the device path, e.g. **`/dev/ttyUSB0`** and 
1. the path to the codeimage, e.g. **`${workspace_loc:/RIOT}/examples/hello-world/bin/msba2/hello-world.hex`**, to the **Arguments:**.
1. We **Apply** the changes and **Close** the window

###### Communicating:
1. In the new window we create a new configuration for flashing using a speaking name (e.g. `terminal_msba2`)
1. We select the **`terminal.sh`** script in the **Location:** filed
1. Then we add the device path, e.g. **`/dev/ttyUSB0`** to the **Arguments:**.
1. We **Apply** the changes and **Close** the window

Now we go to *Run→External Tools→Organize Favorites...**. In the new window we select or just created configurations and hit **OK**.

Finally we can:

1. selecting a project to build using the **`RIOT_PROJECT`** variable
1. selecting a board to build using the **`RIOT_BOARD`** variable
1. compile the desired project hitting **Project→Build All**
1. flash the device using **Run→External Tools→flash_msba2** (adjusting the codeimage path in its **External Tools Configuration**)
1. communicate using **Run→External Tools→terminal_msba2**

##### This litte howto ends here for now. I hope it was somehow helpful. So, Happy RIOT-ing!
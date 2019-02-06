Below is a list of project ideas proposed for GSOC 2019 (don't hesitate to come forward with your own idea, if you have one that motivates you most).
There are three categories of project ideas:
* [System](#system)
* [Network](#network)
* [Application](#application)



## System

### Project S1: low-memory optimized TLSF implementation

Project Category: System

Mentor: @kaspar030 (Backup: @emmanuelsearch)

Brief explanation: "Two Layer Segregated Fit (TLSF) is a memory allocator providing O(1) malloc and free. Unfortunately, with it's default configuration, it uses around 3.5kB for managing itself.
The aim of this project is to to either adapt or re-implement TLSF in order to minimize this management overhead for use in low-end embedded devices with <=1MiB of memory. A non-exclusive list of ideas:

- finding the right algorithm parameters / tradeoffs
- limit allocation sizes (e.g, use 16bit bitfields)
- make use of pointer compression for free list pointers"

Expected results: TLSF-based malloc/free with <0.5k self-management overhead integrated in RIOT

Knowledge Prerequisite: C, memory management, embedded programming.

### Project S2: EEPROM Backed Configuration Data

Project Category: System

Mentor: @maribu (Backup: TBD)

Brief explanation: EEPROM can easily be used to store configuration data persistently even when the main flash is erased. When managing a large number of identical devices, being able to use the same firmware image for all devices is highly beneficial - especially during firmware upgrades. To still be able to configure each device individually, using EEPROM can be viable solution. This project should implement an optional hook executed during boot up that will load configuration data from the EEPROM and feed it into RIOT's standard configuration APIs.

This project consists of the following tasks:
- Extend the [existing EEPROM driver](http://api.riot-os.org/group__drivers__periph__eeprom.html) to allow the use of multiple EEPROM modules and add an extension API similar to RIOT's GPIO extension API
- Convert existing users of the EEPROM-API to the new API
- Add a driver for an external EEPROM module that can be used via the EEPROM extension API as a proof of concept
- Implement a hook to [auto_init](http://api.riot-os.org/auto__init_8h.html) that will use RIOT's [EEPROM registration](http://api.riot-os.org/group__sys__eepreg.html) to read configuration data from the EEPROM and uses the GNRC's [netif_set_opt](http://api.riot-os.org/group__net__netif.html#gadbcec9b9fce0c0d0ac3d30c9e3042418) API to configure network interfaces accordingly
- Extend RIOT's high level interface to sensors and actuators, [SAUL](http://api.riot-os.org/group__drivers__saul.html), to provide a high level calibration API for sensors
- Add another hook to [auto_init](http://api.riot-os.org/auto__init_8h.html) to perform calibration of sensors using the newly developed API by reading the calibration data from the [EEPROM registration](http://api.riot-os.org/group__sys__eepreg.html)

Expected results: RIOT gained the ability to use multiple EEPROM modules and external EEPROM. Automatic configuration of network interfaces and automatic calibration of sensors during start up is provided by newly implemented module(s) that read(s) the configuration/calibration data from EEPROM.

Knowledge Prerequisite: C, embedded programming.

### Project S3: unify RIOT's startup code across architectures

Project Category: System

Mentor: @kaspar030 (Backup: @emmanuelsearch)

Brief explanation: "Currently, all of the architectures supported by RIOT (ARM7, Cortex-M, AVR8, MSP430, RISC-V, MIPS32, native) have a unique startup procedure, despite doing similar work. This starts with differing names in the linker script for similar variables, continues with architecture-dependent assembler code for clearing bss and copying variables from the data section, different names for similar functions, order of initialization. This project is about analyzing unification potential and then applying it."

Expected results: all architectures have a defined and shared startup procedure

Knowledge Prerequisite: C, memory management, bare-metal embedded programming.
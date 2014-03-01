[Family: native](https://github.com/RIOT-OS/RIOT/wiki/Family:-native)

# Overview
![native image](http://riot-os.org/images/hardware-notebook.png)

# Hardware
- CPU: Host CPU
- RAM: Host RAM
- Flash: Host file system
- Network: Tap Interface
- UART: Runtime configurable - terminal stdio, TCP or UNIX socket and file output are supported
- Timers: Host timer - 4 emulated timers are available per default
- LEDs: One red and one green LED - state changes are printed to the UART at the moment
- Energy Meter: LTC1450 emulation using host timer
[Family: native](https://github.com/RIOT-OS/RIOT/wiki/Family:-native)

# Overview
![Terminal running RIOT native](https://raw.githubusercontent.com/wiki/RIOT-OS/RIOT/images/Native.jpg)

# Hardware
- CPU: Host CPU
- RAM: Host RAM
- Flash: Host file system
- Network: Tap Interface
- UART: Runtime configurable - terminal stdio, TCP or UNIX socket and file output are supported
- Timers: Host timer - 4 emulated timers are available per default
- LEDs: One red and one green LED - state changes are printed to the UART at the moment
- Energy Meter: LTC1450 emulation using host timer
Below is a list of project ideas proposed for GSOC 2015 (don't hesitate to come forward with your own idea, if you have one that motivates you most).
There are three categories of project ideas: 
* [System](#system)
* [Network](#network)
* [Application](#application)


## System
###  Project S1: Dynamic linking support for RIOT

Project Category: System

Brief explanation: The goal of dynamic linking support in RIOT is two-fold, (i)
enable loading and unloading of modules/functionalities at runtime, and (ii) implement the first phase of an approach towards enabling (automatic) software updates.

Expected results: concept and prototype implementation of dynamic linker.

Knowledge Prerequisite: C, gcc, git, notions of how compiler and linker work.

Any of these are optional but not all of them.


### Project S2: Supporting RIOT in ns3

Project Category: System

Brief explanation: RIOT can already run as a process in Linux via the [native port](https://github.com/RIOT-OS/RIOT/blob/master/cpu/native/README) and several RIOT instances can be networked on the same Linux machine via dedicated tools ([nativenet](https://github.com/RIOT-OS/RIOT/blob/master/cpu/native/README) and [desvirt](https://github.com/des-testbed/desvirt)). However, RIOT support within [ns3](http://www.nsnam.org) is expected to enable the community to simulate larger networks of RIOT instances and finer grained network characteristics -- before deployment of the exact same code base on real hardware.

Expected results: multiple, networked instances of RIOT can be simulated within ns3.

Knowledge Prerequisite: C, C++, Python, git, ns3.

Any of these are optional but not all of them.

### Project S3: RIOT as an RPython module

Project Category: System

Brief explanation: RPython is a subset of the Python language that can
be compiled to C. The goal of this project is two-fold (i) to use [PyPy](http://pypy.org/)
to compile RPython to C which can be compiled along with RIOT for
embedded devices, and (ii) to develop an RPython module to interface
with RIOT.

Expected results: Implementation of an RPython module to allow the
development of RPython applications that interface with RIOT.
Integration of PyPy for embedded devices.

Knowledge Prerequisite: C, Python, git, some notions of programming
theory, and embedded programming.

### Project S4: port RIOT to Bluetooth Low Energy hardware

Project Category: System

Brief explanation: BLE (Bluetooth Low Energy) is a key element of the Internet of Things, on the wider consumer electronics side (devices like smartphone, Tablets etc.). Newer embedded hardware such as [Nordic nRF BLE](https://www.nordicsemi.com/eng/Products/Bluetooth-R-low-energy/nRF51822-Development-Kit) provides this network functionality via a cheap ARM M0 SoC. The main challenge here is its very limited memory, and the BLE spec implementation.

Expected results: Port of RIOT for the Nordic nRF BLE. Two RIOT-based BLE boards exchanging messages over Bluetooth and the UDP/IP/6LoWPAN  stack already provided by RIOT.

Knowledge Prerequisite: C, git, basic computer network knowledge (wireless link layer)

### Project S5: Go programming port for RIOT 

Project Category: System

Brief explanation: 
[Go](http://golang.org/) is programming language that targets multicore and networked machines, based on a specific type system that enables flexible and modular program construction. 

Expected results: you can link a simple Go application with RIOT.

Knowledge Prerequisite: C, Go, git


## Network
### Project N1: DTLS implementation

Project Category: Network

Brief explanation: Security is essential to protect the communication between IoT devices. Datagram Transport Layer Security (DTLS) [RFC 6347](http://tools.ietf.org/html/rfc6347) is the mandatory standard to provide security in this context. There are several implementation [challenges of DTLS on embedded systems](http://tools.ietf.org/html/draft-keoh-dice-dtls-profile-iot) that one needs to keep in mind.

Expected results: Transport Layer Security can be used over the available UDP implementation in RIOT.

Knowledge Prerequisite: C, git, COAP, some notions of cryptography

Any of these are optional but not all of them.


## Application
### Project A1: Python interpreter for RIOT 

Project Category: Application

Brief explanation: Python is used for simple object oriented programming. The goal of this project is two-fold (i) to allow easier application programming in RIOT and (ii) in a second optional phase, to provide a generic way to access sensor data through Python scripts.

Expected results: implement the C API (and an interpreter) of Python to allow the standard libraries of Python and Python scripts to run on RIOT.

Knowledge Prerequisite: C, Python, git, some notions of programming theory, and embedded programming.



### Project A2: eLua port for RIOT 

Project Category: Application

Brief explanation: 
[eLua](http://www.eluaproject.net/) is a bare-metal embedded distribution of the Lua programming language. It sports a minimal MCU specific layer on top of which embedded devices can be programmed in Lua. This project aims to create a generic port of eLua to RIOT so that eLua's extensive Lua interpreter, libraries and applications can be run on any RIOT powered device with enough ressources.

Expected results: 
eLua runs as an application on top of RIOT.

Knowledge Prerequisite: C, Lua, git

Any of these are optional but not all of them.

### Project A3: Advanced Network Visualization and Configuration Tool 

Project Category: Application

Brief explanation: [RIOT TV](https://github.com/RIOT-OS/Riot-TV) is a visualization tool for RIOT based on node.js, but so far rather static. the goal of this project is to collect the required data for visualization in a non-invasive manner and visualize a priori unknown topologies.

Expected results: Visualize different types of RIOT networks without changes to the operating system in flexible way

Knowledge Prerequisite: C, git, radio sniffers, node.js, graph visualization


### Project A4: POSIX compliant shell

Project Category: Application

Brief explanation: POSIX compliant shell are very useful for a variety of tasks, including easy porting to RIOT of scripts that were developed for Linux.

Expected results: port [dash](http://git.kernel.org/cgit/utils/dash/dash.git) (or [busybox](http://www.busybox.net/)), a lightweight POSIX compliant shell, to RIOT.

Knowledge Prerequisite: C, git, POSIX


### Project: Border Gateway Router
Project Category: Network, Application, System

Brief explanation: In order for an IoT to connect to the Internet a Border Gateway Router is required. It translates between the IoT network protocol and the regular Internet protocol. RIOT already has a [Border Gateway Router](https://github.com/RIOT-OS/RIOT/tree/master/dist/tools/linux-border_router), but it is in an unknown state. Make it shine!

Expected Results: An application that bridges between the IoT network and the Border Gateway Router and the Border Gateway Router itself. The application should be demonstrated to run on at least one of physical RIOT platforms and the native platform. The border gateway router should run on at least Linux and one other POSIX platform with Valgrind without errors.

Knowledge Prerequisite: C, git, knowledge of networks, especially IPv6 and 6LoWPAN, and POSIX system programming


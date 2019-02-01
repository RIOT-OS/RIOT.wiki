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
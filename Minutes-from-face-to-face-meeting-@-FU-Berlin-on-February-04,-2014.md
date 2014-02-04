Minutes from the Face-to-Face Developer Meeting @ FU Berlin on February 04, 2014
=================================================================================
Local participants:

Skype participants:

Minute taker:

IRC scriber:

Agenda
======
* OpenWSN: Status and Outlook
 * current state of the implementation
 * next steps and towards the IETF plugtest
 * strategy for joint development and optimized integration
* Features for the Next Release (aimed for end of March)
 * documentation and cleanup
   * Doxygen documentation in (at least) all public headers
    * License headers for all c files
     * CI up and running and verifying this process
      * platform support table
 * new driver model
   * Hauke will give a short presentation: http://riot-os.org/files/Driverlayer.pdf
 * porting guide and platform interface, particular for the STM32
 * network stack fixes gathered from the upcoming plugtests
 * optional: new concept for forwarding table
 * optional: improved RPL structure and non-storing mode, AODVv2 and OLSRv2
 * optional: pthreads
* Makefile structure
 * how to set the include paths
 * include dependency information in Makefile.include (instead of Makefile.dep) -> Makefile guard required to avoid loops
 * module naming scheme (e.g. sys_crypto_sha256)
* Open discussion

OpenWSN: Status and Outlook
===========================

Features for the Next Release
=============================


Makefile structure
==================
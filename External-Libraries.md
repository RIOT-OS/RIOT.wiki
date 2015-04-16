RIOT supports the integration of external libraries. These libraries can be used as BSD-like packages, i.e. they are downloaded automatically at compile-time (if needed) and linked against RIOT. For more information, please see the documentation in https://github.com/RIOT-OS/RIOT/blob/master/pkg/PORTING.md and https://github.com/RIOT-OS/RIOT/blob/master/pkg/USING.md.

Currently supported external libraries are:
* [libcoap](http://libcoap.sourceforge.net/) for the [Constrained Application Protocol (CoAP)](http://datatracker.ietf.org/doc/draft-ietf-core-coap/)
* [oonf_api](http://olsr.org/git/oonf_api.git) - a network framework for developing MANET routing protocols
* [OpenWSN](http://www.openwsn.org) - an open-source implementation of a complete protocol stack (including [6TiSCH](http://datatracker.ietf.org/wg/6tisch/))
* [TLSF](http://tlsf.baisoku.org/) - two level segregated fit, general purpose memory allocator for real-time 
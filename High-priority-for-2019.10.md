PRs that a contributor identified as a high priority to them for this release.


@gschorcht (Gunar)
-----
**#10592 sys/arduino: Added Wire (I2C) interface**

2019-09-20 Would help for @smlng to review blocking comments.

2019-09-20 @maribu willing to test.

**#10953 sys/shell: add heap command**

2019-09-27 Test program working. Waiting for @MrKevinWeiss response.

2019-09-20 Looks very close. @smlng approved, wants some confirmation.
           @MrKevinWeiss asked for a board test. @gschorcht to provide a small test app.

**#11994  cpu/esp32: esp_wifi and crypto module fix**

2019-09-20 Needs a compile and relatively simple test.

**#12024 cpu/esp32/esp wifi: add WPA2 enterprise mode with IEEE 802.x/EAP**

2019-09-20 Needs work. No reviews, and no testing yet.
           Depends on #11994 (above), which should not be difficult.
           Needs someone with an enterprise WiFi setup to test. 
           High impact feature, so must complete by 01 Oct. for 2019.10.

**#12035 cpu/esp32: fix and improve periph/flash**

2019-09-20 @gschorcht confirms this should be included with 2019.10, but no comments or testing yet.
           This seems doable.

@cladmi (Gaëtan)
------
**#11477 Tracking: move CPU/CPU_MODEL to Makefile.features**

2019-09-17 Includes checkboxes; several remain to be completed

**#12107 Makefile.include: add cleanterm target and use it for tests**

2019-09-17 Unclear how much more work is required. @cgundogan NACK.

2019-09-19: edit cladmi: There is no NACK. I think there is not that much "work" more than agreeing on the change.

@kb2ma (Ken)
------
This PR completes the CoAP Block implementation for gcoap.

**#11057 net/coap: Block optimizations**

2019-09-25 kb2ma needs to rebase now that #11056 is merged


Completed
=========

@gschorcht
----------
**#11950 cpu/esp32: fix of gpio_read for output ports**

Merged 2019-09-24

**#10760 cpu/esp32: support of NETOPT_LINK_CONNECTED in esp_eth_netdev**

Merged @ 2019-09-12

**#11947 cpu/esp32: critcial section handling changed ...**

Merged @ 2019-08-31

**#12034 cpu/esp32: add compile option when module ssp is used**

2019-09-20 Deferred to 2020.01 at @gschorcht's request.

@cladmi
-------
**#12261 boards/frdm: fix flashing from invalid state**

Merged @ 2019-09-20

**#11549 boards/pba-d-01-kw2x: fix flashing from invalid state**

Merged @ 2019-09-23

@kb2ma
------

**#11056 net/gcoap: add/use Packet API Block implementation**

Merged 2019-09-24

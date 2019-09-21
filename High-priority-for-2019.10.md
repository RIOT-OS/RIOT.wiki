High priority PRs for 2019.10

PRs that a contributor identified as a high priority to them for this release.


@gschorcht (Gunar)
-----
**#10592 sys/arduino: Added Wire (I2C) interface**

2019-09-20 @maribu willing to test.

**#10953 sys/shell: add heap command**

2019-09-20 Looks very close. @smlng approved, wants some confirmation.
           @MrKevinWeiss asked for a board test. @gschorcht to provide a small test app.

**#11950 cpu/esp32: fix of gpio_read for output ports**

2019-09-20 Needs to be tested/reviewed. @yegorich gave thumbs up, but no review yet.
           Need an esp32 board to test.

**#11994  cpu/esp32: esp_wifi and crypto module fix**

2019-09-20 Needs a compile and relatively simple test.

**#12024 cpu/esp32/esp wifi: add WPA2 enterprise mode with IEEE 802.x/EAP**

2019-09-20 Needs work. No reviews, and no testing yet.
           Depends on #11994 (above), which should not be difficult.
           Needs someone with an enterprise WiFi setup to test.

**#12035 cpu/esp32: fix and improve periph/flash**

2019-09-20 @gschorcht confirms this should be included with 2019.10, but no comments or testing yet.
           This seems doable.

@cladmi (Gaëtan)
------
Top PR is the last required to run the release tests on this board.

**#11549 boards/pba-d-01-kw2x: fix flashing from invalid state**

2019-09-17 @fjmolinas tested; gets an error that @cladmi cannot recreate.
           Can @smlng test?

### Nice to have
**#11477 Tracking: move CPU/CPU_MODEL to Makefile.features**

2019-09-17 Includes checkboxes; several remain to be completed

**#12107 Makefile.include: add cleanterm target and use it for tests**

2019-09-17 Unclear how much more work is required. @cgundogan NACK.

2019-09-19: edit cladmi: There is no NACK. I think there is not that much "work" more than agreeing on the change.

@kb2ma (Ken)
------
These two PRs complete the CoAP Block implementation for gcoap.

**#11056 net/gcoap: add/use Packet API Block implementation**

2019-09-20 @fjmolinas to test once more

**#11057 net/coap: Block optimizations**

2019-09-20 Depends on #11056


Completed
=========

@gschorcht
----------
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

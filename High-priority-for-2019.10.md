High priority PRs for 2019.10

PRs that a contributor identified as a high priority to them for this release.


@gschorcht (Gunar)
-----
**#10592 sys/arduino: Added Wire (I2C) interface**

2019-09-17 Waiting for @gschorcht to respond to @smlng NACK comments.
           @maribu willing to test.

**#10953 sys/shell: add heap command**

2019-09-17 Looks very close. @smlng approved, wants some confirmation.
           @MrKevinWeiss asked for a board test.

**#11950 cpu/esp32: fix of gpio_read for output ports**

2019-09-17 Needs work. @benpicco gave thumbs up, but no review yet.
           Need an esp32 board to test.

**#12024 cpu/esp32/esp wifi: add WPA2 enterprise mode with IEEE 802.x/EAP**

2019-09-17 Needs work. No reviews, and no testing yet.
           However, has 3 dependencies on esp32 fixes that have not been 
           merged yet.
           Seems like a lot of work for 2019.10.

**#12034 cpu/esp32: add compile option when module ssp is used**

2019-09-17 No testing yet. @benpicco asks if this work is esp32 specific.
           This seems doable.

**#12035 cpu/esp32: fix and improve periph/flash**

2019-09-17 No comments or testing yet.
           This seems doable.

@cladmi (Gaëtan)
------
Top two PRs are the last required to run the release tests on these boards.

**#11549 boards/pba-d-01-kw2x: fix flashing from invalid state**

2019-09-17 @fjmolinas tested; gets an error that @cladmi cannot recreate.
           Can @smlng test?

~**#12261 boards/frdm: fix flashing from invalid state**~

~2019-09-17 No review or testing yet.~ 2019-08-20 Merged

### Nice to have
**#11477 Tracking: move CPU/CPU_MODEL to Makefile.features**

2019-09-17 Includes checkboxes; several remain to be completed

**#12107 Makefile.include: add cleanterm target and use it for tests**

2019-09-17 Unclear how much more work is required. @cgundogan NACK.

2019-09-19: edit cladmi: There is no NACK. I think there is not that much "work" more than agreeing on the change.


Completed
=========

Gunar
-----
#10760 cpu/esp32: support of NETOPT_LINK_CONNECTED in esp_eth_netdev
Merged @ 2019-09-12

#11947 cpu/esp32: critcial section handling changed ...
Merged @ 2019-08-31
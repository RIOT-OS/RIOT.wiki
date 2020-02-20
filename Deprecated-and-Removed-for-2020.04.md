## Deprecated features during 2020.04 release cycle

#### gnrc_pktbuf: deprecate gnrc_pktbuf_replace_snip() ([#13333](https://github.com/RIOT-OS/RIOT/pull/13333))
By @miri64:
> The function is unused and unneeded since #9484 and #5089 calls to provide unittests.

#### gnrc_nettype: deprecate IOVEC type ([#13170](https://github.com/RIOT-OS/RIOT/pull/13170))
By @miri64:
> It is unused since #11193 and not expected to be re-used in the future.

## Removed features for 2020.04 release

#### net: Remove NHDP module ([#13396](https://github.com/RIOT-OS/RIOT/pull/13396))
Scheduled for removal by 2020.04 release in [#11987](https://github.com/RIOT-OS/RIOT/pull/11987), due to lack of maintenance.

#### pkg: Remove oonf_api ([#13397](https://github.com/RIOT-OS/RIOT/pull/13397))
Scheduled for removal by 2020.04 release in [#12190](https://github.com/RIOT-OS/RIOT/pull/12190) due to lack of users and maintenance.
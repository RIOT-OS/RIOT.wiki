This page is supposed to streamline the next RIOT release.

## Release Plan

Milestone for having all PRs merged: May 14, 2014

Aimed release date: May 21, 2014

## Planned Features

| Feature | Details | Assigned to | Status |
|:------- |:------- |:----------- | ------ |
| OpenWSN | separate patch files | Thomas | in review [PR #1056](https://github.com/RIOT-OS/RIOT/pull/1056) |
| | write manual, wiki, howto | Thomas | in progress |
| | sync with plug-test openwsn branch | Thomas | in review [PR #1056](https://github.com/RIOT-OS/RIOT/pull/1056) |
| | sync with plug-test iot-lab_M3 branch | Thomas | in review PRs [#18](https://github.com/RIOT-OS/thirdparty_boards/pull/18) ~~[#24](https://github.com/RIOT-OS/thirdparty_boards/pull/24)~~ [#26](https://github.com/RIOT-OS/thirdparty_cpu/pull/26) ~~[#30](https://github.com/RIOT-OS/thirdparty_cpu/pull/30)~~ |
| RPL | clean-up/restructuring | open | open |
| | impl. non-storing mode | open | open |
| Cortex-M | create cortexm_common | Hauke | in progress |
| | port STM32Fx | Hauke | in progress |
| | port SAM3X | Hauke | in progress |
| MSP430 (*) | fix and test current impl. | open | open |
| | add support for Zolertia Z1 | Kévin | in progress [#893](https://github.com/RIOT-OS/RIOT/pull/893) |
| X86 port | document port | Rene | in progress |
| | port to Intel Galileo (*) | Rene | in progress |
| Testing | introduce unit test framework | Martine | done |
| | improve CI-server documentation | Martine | in progress (?) |
| Dokumentation | get rid of all doxygen warnings for core | all | in progress [#962](https://github.com/RIOT-OS/RIOT/pull/962) [#977](https://github.com/RIOT-OS/RIOT/pull/977) ~~[#983](https://github.com/RIOT-OS/RIOT/pull/983)~~ [#958](https://github.com/RIOT-OS/RIOT/pull/958) [#1041](https://github.com/RIOT-OS/RIOT/pull/1041) |
| | put Readme.md file in every example application | @LudwigOrtmann @mehlis @kijewski | in progress [#1067](https://github.com/RIOT-OS/RIOT/issues/1067) [#1068](https://github.com/RIOT-OS/RIOT/issues/1068) ~~[#1070](https://github.com/RIOT-OS/RIOT/issues/1070)~~ |

(*) star-marked items are optional for the release
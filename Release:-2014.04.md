This page is supposed to streamline the next RIOT release.

## Release Plan

Milestone for having all PRs merged: Apr. 20, 2014

Aimed release date: Apr. 27, 2014

## Planned Features

| Feature | Details | Assigned to | Status |
|:------- |:------- |:----------- | ------ |
| OpenWSN | separate patch files | Thomas | in progress |
| | write manual, wiki, howto | Thomas | planned |
| | sync with plug-test openwsn branch | Thomas | in progress |
| | sync with plug-test iot-lab_M3 branch | Thomas | in progress |
| CC2420, AT86.. radios | implement pre-loading | open | open |
| | port to low-level driver IF (*) | open | open |
| Neighbor discovery (*) | Centralization | Martine | planned |
| | error handling | Martine | planned |
| RPL | clean-up/restructuring | open | open |
| | impl. non-storing mode | open | open |
| Cortex-M | create cortexm_common | Hauke | in progress |
| | port STM32Fx | Hauke | in progress |
| | port SAM3X | Hauke | in progress |
| | migrate thirdparty repo | open | planned |
| MSP430 (*) | fix and test current impl. | open | open |
| | update chronos port | open | open |
| | add support for Zolertia Z1 | Kévin | in progress |
| X86 port | document port | Rene | in progress |
| | port to Intel Galileo (*) | Rene | in progress |
| Sniffer | generalize current impl. | Oleg | in progress |
| | write howto/manual | Oleg | in progress |
| Border Router (*) | fix&test current impl. | open | open |
| | write howto/manual | open | open |
| Testing | introduce unit test framework | Martine | in progress |
| | improve CI-server documentation | Martine | in progress |
| Dokumentation | get rid of all doxygen warnings for core | all | in progress |
| | put Readme.md file in every example application | open | open |
| | create license overview | open | open |
| | create wiki pages for each board | open | open |
| | create guide on howto contribute to RIOT | open | open |
| | explicitly document RIOTs real-time properties | Oleg? | in progress |
| | improve FAQ and Vision | all | in progress |

(*) star-marked items are optional for the release
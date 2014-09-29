This page is supposed to streamline the next RIOT release.

## Release Plan

Milestone for having all PRs merged: October 24, 2014

Aimed release date: October 31, 2014

## Planned Features

| Feature | Details | Assigned to | Status |
|:------- |:------- |:----------- | ------ |
| new link layer and driver interface |  | Kévin and Martine | under review |
| fix ND |  | Martine | in progress |
| decouple IPv6 and 6LoWPAN |  | 
| Border Router |  | Martine | not yet started |
| RPL restructuring |  | Fabian | partly done |
| RPL non-storing |  | Fabian | under review |
| AODVv2 |  | Lotte | awaiting PR |
| OLSRv2 |  | Ben | under review |
| Transport Layer refactoring | splitting UDP/TCP | Cenk | done |
| fix TCP |  | Cenk | done(?) |
| IoT-Lab_M3 support | fix vtimer | Thomas | in progress |
| | address open issues | Thomas | in progress |
| | advanced radio driver | Thomas | not yet started |
| | sensor support | Hauke | in progress |
| JSON | as UBJSON | René | under review |
| | as CBOR | Kevin | done |
| | plain JSON | - | skip for this release |
| HTTP | at least GET and POST, PUT, DELETE (for MQTT interoperability) | Christian | skip for this release |
| more MCU support | complete support for boards from each main ARM vendor | | in progress |
| | Freescale ARM | Thomas | skip for this release |
| | STM | Hauke and Thomas | done |
| | Atmel | Thomas, Hauke, Aarhus guy | initially done |
| | 

(*) star-marked items are optional for the release
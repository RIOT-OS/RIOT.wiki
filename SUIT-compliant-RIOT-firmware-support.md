The page aims to gather pointers and a how-to for experimental [SUIT](https://datatracker.ietf.org/wg/suit/documents/) support in RIOT.

### Plans towards the [IETF 104 Hackathon](https://trac.ietf.org/trac/ietf/meeting/wiki/104hackathon)
See this [pad](https://pad.inria.fr/p/np_rUv3XS4GreX4W6ku).

### Useful links
- initial generator for [cbor-suit-manifest-v4](https://github.com/ARMmbed/suit-manifest-generator/blob/ex-gen-moran-suit-manifest-04/example-generator-moran-suit-manifest-04/make-examples.py)

## [Test Harness](https://github.com/RIOT-OS/RIOT/wiki/SUIT-Hackathon-Test-Harness)

A test harness has been implemented for performing OTA updates to RIOT devices conforming to [moran-suit-manifest-01](https://tools.ietf.org/pdf/draft-ietf-suit-architecture-01.pdf). The set-up is pictured below.

### Quick Setup

1. Get needed toolchain or install Vagrant, follow instructions in https://github.com/RIOT-OS/Tutorials.

2. Fetch Hackathon Branch:

`git fetch https://github.com/kaspar030/RIOT ota_suit_v2 ; git checkout -b <BRANCH_NAME> FETCH_HEAD`

3. Install the suit_example dependencies, follow instructions in [README](https://github.com/kaspar030/RIOT/blob/ota_suit_v2/examples/suit_update/README.md)

4. Run the suit example, follow instructions in [README](https://github.com/kaspar030/RIOT/blob/ota_suit_v2/examples/suit_update/README.md)

Details on the test harness and its building blocks can be found [HERE](https://github.com/RIOT-OS/RIOT/wiki/SUIT-Hackathon-Test-Harness) or in the [README](https://github.com/kaspar030/RIOT/blob/ota_suit_v2/examples/suit_update/README.md).

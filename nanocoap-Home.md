nanocoap is a native implementation of [[CoAP for RIOT|CoAP-Home]]. Client messages are processed synchronously: a client waits for the the function that sends the request to return with the response. A CoAP server runs in a dedicated application thread.

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Supports piggybacked ACKs |
| [Block extension](https://tools.ietf.org/html/rfc7959) | Provides server implementation for Block1 and Block2 |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Not implemented |

## Learning More
See the online API documentation for [nanocoap itself](http://doc.riot-os.org/group__net__nanocoap.html), as well as generic [CoAP definitions](http://doc.riot-os.org/group__net__coap.html). Also, see the [examples/nanocoap_server](https://github.com/RIOT-OS/RIOT/tree/master/examples/nanocoap_server) app.

## Open PRs

| Topic | Status |
| ----- | ------ |
| Document user configurable macros [#10678](https://github.com/RIOT-OS/RIOT/pull/10678), [#10677](https://github.com/RIOT-OS/RIOT/pull/10677). See [#10566](https://github.com/RIOT-OS/RIOT/issues/10566) for the list of macros. | In process |

See all open 'nanocoap' [PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+nanocoap+is%3Aopen+) and [Issues](https://github.com/RIOT-OS/RIOT/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+nanocoap). See all CoAP-tagged [PRs](https://github.com/RIOT-OS/RIOT/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc+label%3ACoAP) and [Issues](https://github.com/RIOT-OS/RIOT/issues?q=is%3Aissue+is%3Aopen+label%3ACoAP).


## Roadmap
See [#9309](https://github.com/RIOT-OS/RIOT/issues/9309) for combined gcoap and nanocoap roadmap for options handling. As of 11/2018, much of this work has been completed.

Presently, nanocoap provides server-side implementation of the Block extension. Add client-side implementation.

The `/.well-known/core` resource is designed for a client that makes a block2 request. Otherwise, it returns the first 16 bytes of the resource, and the output likely is a malformed link. Fix this issue.

Extend `nanocoap_request()` to allow sending a request non-confirmably.

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.10 | Added Block2 server support ([#8932](https://github.com/RIOT-OS/RIOT/pull/8932)) |
| 2018.10 | Get/Put specific string options based on generic string option functions ([#8920](https://github.com/RIOT-OS/RIOT/pull/8920)). |
| 2018.07 | Generalize `nanocoap_get()` to `nanocoap_request()` ([#9086](https://github.com/RIOT-OS/RIOT/pull/9086)). |
| 2018.07 | Use coap_pkt_t to create message, and use this to provide a simpler API for options ([#9085](https://github.com/RIOT-OS/RIOT/pull/9085)). |
| 2018.04 | Added Block1 server support ([#8788](https://github.com/RIOT-OS/RIOT/pull/8788)). |
| 2018.01 | Integrate as RIOT module ([#8123](https://github.com/RIOT-OS/RIOT/pull/8123)). Historically was an external package. |

gcoap is a native implementation of [[CoAP for RIOT|CoAP-Home]]. It uses [[nanocoap|nanocoap-Home]] for base CoAP structs and functionality.

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Partially implemented, including piggybacked ACKs. See [#7192](https://github.com/RIOT-OS/RIOT/pull/7192) for details and roadmap. |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Implemented server for non-confirmable message type. Open PR [#7058](https://github.com/RIOT-OS/RIOT/pull/7058) for confirmable message type. |
| Generic Option support | Allows the user to add options manually using a new nanocoap API. In progress in [#9156](https://github.com/RIOT-OS/RIOT/pull/7192). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details. |
| [Block extension](https://tools.ietf.org/html/rfc7959) | Not implemented, but should be able to reuse/build-on nanocoap implementation. |

See all open 'gcoap' [PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+gcoap+is%3Aopen+) and [Issues](https://github.com/RIOT-OS/RIOT/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+gcoap). See all CoAP-tagged [PRs](https://github.com/RIOT-OS/RIOT/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc+label%3ACoAP) and [Issues](https://github.com/RIOT-OS/RIOT/issues?q=is%3Aissue+is%3Aopen+label%3ACoAP).

## Learning More
See the online [API documentation](http://doc.riot-os.org/group__net__gcoap.html), and a [[feature comparison|gcoap-Features]] with nanocoap. 

See the _gcoap_ command line messaging example, as well as a demonstration [data collection app](https://github.com/kb2ma/RIOT/wiki/Data-Collection-Overview).

## Roadmap
Below are other features we have in mind.

* API update for 'finish' functions. Deprecate `gcoap_finish()` in favor of `gcoap_opt_finish_format()`. See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for a description.
* Add memory tuning section to module documentation. gcoap includes a number of compile-time macros that affect memory use.

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.01 | Request retries for piggybacked ACK response ([#7337](https://github.com/RIOT-OS/RIOT/pull/7337))
| 2017.07 | Server side of the Observe protocol ([#6469](https://github.com/RIOT-OS/RIOT/pull/6469))
| 2017.01 | Reimplement networking code to use sock rather than GNRC ([#6117](https://github.com/RIOT-OS/RIOT/pull/6117))
| 2016.10 | GNRC-based gcoap ([#5598](https://github.com/RIOT-OS/RIOT/pull/5598)) |

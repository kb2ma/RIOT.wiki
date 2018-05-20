This page is the home for RIOT's CoAP support. RIOT includes two related implementations. _nanocoap_ has a more granular and flexible API designed for devices with more constrained resources. _gcoap_ has simpler, higher level API as well as its own thread-based messaging loop. gcoap reuses nanocoap's more granular functions internally.

As of January 2018, we are implementing [confirmable messaging](https://github.com/kb2ma/RIOT/wiki/Confirmable-Messaging). See the implementation plan in [Issue #7192](https://github.com/RIOT-OS/RIOT/issues/7192). The PRs below also are pending.

| PR  | Description |
| --- | ---------- |
| [#7162](https://github.com/RIOT-OS/RIOT/pull/7162) | Updates package for nanocoap to use a consistent byte ordering for the message ID for a request. |

See all [related PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+gcoap+is%3Aopen+).

Also see the example [data collection app](https://github.com/kb2ma/RIOT/wiki/Data-Collection-Overview) for use of gcoap.

## Major Features ToDo
1. Confirmable messaging -- message type CON/ACK and RST
1. Block protocol (RFC 7959)
1. Observe protocol, client side (RFC 7641)
1. Security -- DTLS? OSCOAP?

Also see current [issues](https://github.com/kb2ma/RIOT/issues).

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.01 | Piggyback ACK for Confirmable (PR [#7337](https://github.com/RIOT-OS/RIOT/pull/7337))
| 2017.07 | Server side of the Observe protocol (PR [#6469](https://github.com/RIOT-OS/RIOT/pull/6469))
| 2017.01 | Reimplement networking code to use sock rather than GNRC (PR [#6117](https://github.com/RIOT-OS/RIOT/pull/6117))
| 2016.10 | GNRC-based gcoap (PR [#5598](https://github.com/RIOT-OS/RIOT/pull/5598)) |

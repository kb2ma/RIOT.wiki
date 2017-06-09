gcoap is a CoAP implementation for RIOT. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. See the description of features in the links at right, and the table of milestones below.

As of June 2017, we are implementing [confirmable messaging](https://github.com/kb2ma/RIOT/wiki/Confirmable-Messaging). The PRs below also are pending.

| PR  | Description |
| --- | ---------- |
| [#7162](https://github.com/RIOT-OS/RIOT/pull/7162) | Updates package for nanocoap to use a consistent byte ordering for the message ID for a request. |
| [#7121](https://github.com/RIOT-OS/RIOT/pull/7121) | Protects internal state with mutex/atomics for multithreaded use. This PR provides groundwork for more asynchronous access with confirmable messaging. |
| [#6786](https://github.com/RIOT-OS/RIOT/pull/6786) | Patches nanocoap to allow exclusion of functions that gcoap does not use. Reduces gcoap text section by 743 B. See the [Memory Use](https://github.com/kb2ma/RIOT/wiki/Memory-Use) page. |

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
| 2016.10 | GNRC-based gcoap (PR [#5598](https://github.com/RIOT-OS/RIOT/pull/5598)) |
| 2017.01 | Reimplement networking code to use sock rather than GNRC (PR [#6117](https://github.com/RIOT-OS/RIOT/pull/6117))
| 2017.07 | Server side of the Observe protocol (PR [#6469](https://github.com/RIOT-OS/RIOT/pull/6469))
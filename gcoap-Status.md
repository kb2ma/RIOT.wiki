gcoap is a CoAP implementation for RIOT. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. See the description of features in the links at right, and the table of milestones below.

Pending PRs as of Apr 2017:

| PR  | Description |
| --- | ---------- |
| [#6243](https://github.com/RIOT-OS/RIOT/pull/6243) | We recently improved test coverage with Pexpect-based [functional tests](https://github.com/kb2ma/RIOT/wiki/Functional-Tests). This work exposed an error in the gcoap client implementation, and this PR fixes it. |
| [#6469](https://github.com/RIOT-OS/RIOT/pull/6469) | Implements the server side of the Observe protocol. |
| [#6786](https://github.com/RIOT-OS/RIOT/pull/6786) | Patches nanocoap to allow exclusion of functions that gcoap does not use. Reduces gcoap text section by 743 B. See the [Memory Use](https://github.com/kb2ma/RIOT/wiki/Memory-Use) page. |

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
gcoap is a CoAP implementation for RIOT. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. See the description of features in the links at right, and the table of milestones below.

As of Jan 2017, we are working on a WIP PR ([#6469](https://github.com/RIOT-OS/RIOT/pull/6469)) to implement the Observe protocol. See the [wiki notes](https://github.com/kb2ma/RIOT/wiki/Observe-WIP) for current activity. Also, we recently improved test coverage with Pexpect-based [functional tests](https://github.com/kb2ma/RIOT/wiki/Functional-Tests). This work exposed an error in the gcoap client implementation, and pending PR [#6243](https://github.com/RIOT-OS/RIOT/pull/6243) fixes it.

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK
1. Security -- DTLS? OSCOAP?

Also see current [issues](https://github.com/kb2ma/RIOT/issues).

## Milestones
| Release | Description |
| ------- | ----------- |
| 2016.10 | GNRC-based gcoap ([5598](https://github.com/RIOT-OS/RIOT/pull/5598)) |
| 2017.01 | Reimplement networking code to use sock rather than GNRC ([6117](https://github.com/RIOT-OS/RIOT/pull/6117))
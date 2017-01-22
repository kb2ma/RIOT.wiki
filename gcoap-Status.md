gcoap is a CoAP implementation for RIOT. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. See the description of features in the links at right. gcoap was [merged](https://github.com/RIOT-OS/RIOT/commit/5084d8c5ecfe4684abf8fe3fcd831cbeeb495724) for RIOT's 2016.10 release!

As of Jan 2017, gcoap has been refactored to use the RIOT sock API for messaging. (Originally, gcoap used the GNRC stack.) PR [#6117](https://github.com/RIOT-OS/RIOT/pull/6117) for the refactoring is under review.

Also, we recently improved test coverage with Pexpect-based [functional tests](https://github.com/kb2ma/RIOT/wiki/Functional-Tests). This work exposed an error in the gcoap client implementation, and pending PR [#6243](https://github.com/RIOT-OS/RIOT/pull/6243) fixes it.

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK
1. Security -- DTLS? OSCOAP?

Also see current [issues](https://github.com/kb2ma/RIOT/issues).

## Milestones
| Release | Description |
| ------- | ----------- |
| 2016.10 | GNRC-based gcoap [merged]((https://github.com/RIOT-OS/RIOT/commit/5084d8c5ecfe4684abf8fe3fcd831cbeeb495724)) |
| 2017.01 | Reimplementation on sock networking [merged]()
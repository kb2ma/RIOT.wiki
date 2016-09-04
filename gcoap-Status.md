As of 2016-09-04, refactored gcoap to use Kaspar Schleiser's nanocoap for base CoAP structs and functionality. Kaspar's focus has been a minimal implementation of CoAP that uses sockets for network communication. In contrast, gcoap uses RIOT's GNRC networking stack. See the [WIP pull request](https://github.com/RIOT-OS/RIOT/pull/5598) for more.

Presently, have implemented simple server operation in the [gcoap/nano/2016.07-branch](https://github.com/kb2ma/RIOT/tree/gcoap/nano/2016.07-branch). See [Issues](https://github.com/kb2ma/RIOT/issues) for open tasks.

## Major Features ToDo
1. Server operation -- what more to add here?
1. Client operation
1. Observe protocol (RFC 7641)
1. Confirmable messaging -- message type CON/ACK

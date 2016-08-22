As of 2016-08-01, refactoring gcoap to use Kaspar Schleiser's nanocoap for base CoAP structs and functionality. Kaspar's focus has been a minimal implementation of CoAP that uses sockets for network communication. In contrast, gcoap uses RIOT's GNRC networking stack. See the [WIP pull request](https://github.com/RIOT-OS/RIOT/pull/5598) for background on the refactoring.

Presently implementing server operation. See [Issues](https://github.com/kb2ma/RIOT/issues) for open tasks.

## Major Features ToDo
1. Server operation
1. Client operation
1. Observe protocol (RFC 7641)
1. Confirmable messaging -- message type CON/ACK

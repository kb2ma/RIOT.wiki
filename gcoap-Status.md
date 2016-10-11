As of 2016-09-04, refactored gcoap to use Kaspar Schleiser's nanocoap for base CoAP structs and functionality. Kaspar's focus has been a minimal implementation of CoAP that uses sockets for network communication. In contrast, gcoap uses RIOT's GNRC networking stack. See the [WIP pull request](https://github.com/RIOT-OS/RIOT/pull/5598) for more.

gcoap provides a 'single server' approach:

1. Allows an external module/application to register handlers for an array of incoming request paths.
2. Supports simultaneous outstanding requests for a single server.
3. Runs in a dedicated thread and supports non-blocking timeout handling for a request.
4. Uses a single listening port, which supports RFC 6282 UDP port compression.

gcoap also provides a timeout for a client request, which allows a kind of confirmable messaging without specifically supporting the CON message type yet.

See [Issues](https://github.com/kb2ma/RIOT/issues) for open tasks.

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK

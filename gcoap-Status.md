gcoap is a CoAP implementation for RIOT's GNRC networking stack. It uses Kaspar Schleiser's [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. gcoap was [merged](https://github.com/RIOT-OS/RIOT/commit/5084d8c5ecfe4684abf8fe3fcd831cbeeb495724) for RIOT's 2016.10 release!

gcoap provides a 'single CoAP messaging hub' approach:

1. Allows an external module/application to register handlers for an array of incoming request paths.
2. Supports waiting for a response to multiple outstanding requests.
3. Runs in a dedicated thread and supports non-blocking timeout handling for a request.
4. In effect, provides a single listening port, which supports RFC 6282 UDP port compression.

gcoap's timeout capability for a client request provides for lightweight confirmable messaging without specifically supporting the CON message type yet.

See current [issues](https://github.com/kb2ma/RIOT/issues).

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK

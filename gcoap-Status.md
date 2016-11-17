gcoap is a CoAP implementation for RIOT's GNRC networking stack. It uses Kaspar Schleiser's [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. gcoap was [merged](https://github.com/RIOT-OS/RIOT/commit/5084d8c5ecfe4684abf8fe3fcd831cbeeb495724) for RIOT's 2016.10 release!

## Features
gcoap provides two features beyond the base nanocoap implementation: a single CoAP messaging hub and a somewhat higher level API.

### Single CoAP messaging hub:

1. Allows an external module/application to register handlers for an array of incoming request paths.
2. Supports waiting for a response to multiple outstanding requests.
3. Runs in a dedicated thread and supports non-blocking timeout handling for a request.
4. In effect, provides a single listening port, which supports RFC 6282 UDP port compression.

In other words, gcoap provides a single, reusable access point for CoAP messaging. In contrast, nanocoap expects a single server per application. All resource callbacks must be specified within nanocoap.

### High-level API
Server operation requires a list of resource paths with callbacks for writing the response. Client operation uses a function to send a request, with a callback for reading the server response. Generation of request/response data requires from one to three well-defined steps, depending on inclusion of a payload.

gcoap's timeout capability for a client request provides for lightweight confirmable messaging without specifically supporting the CON message type yet.

See current [issues](https://github.com/kb2ma/RIOT/issues).

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK

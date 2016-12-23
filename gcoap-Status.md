gcoap is a CoAP implementation for RIOT. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality. gcoap was [merged](https://github.com/RIOT-OS/RIOT/commit/5084d8c5ecfe4684abf8fe3fcd831cbeeb495724) for RIOT's 2016.10 release!

As of Dec 2016, gcoap has been refactored to use the RIOT sock API for messaging. Originally, gcoap used the GNRC stack. PR [#6117](https://github.com/RIOT-OS/RIOT/pull/6117) for the refactoring is awaiting review.

Also, recently improved test coverage with [functional tests](https://github.com/kb2ma/RIOT/wiki/Functional-Tests). This work exposed an error in the gcoap client implementation, and pending PR [#6243](https://github.com/RIOT-OS/RIOT/pull/6243) fixes that problem.

## Features
In general, gcoap provides a higher-level interface to CoAP than nanocoap. The main differences are gcoap's single CoAP messaging hub approach and also a consistent, well-documented API for client requests and server responses.

### Single CoAP messaging hub:

1. For server use, allows an external module/application to register handlers for an array of incoming request paths.
2. For client use, supports waiting for a response to multiple outstanding requests.
3. Runs in a dedicated thread and supports non-blocking timeout handling for a request. A single instance handles both server and client use.
4. In effect, provides a single listening port, which supports RFC 6282 UDP port compression.

In other words, gcoap provides a single, reusable access point for CoAP messaging. On the server side, I was inspired by the Python microframeworks like Bottle or Flask. gcoap provides gcoap_register_listener() for an application to register resources. In contrast, as a server nanocoap appears to be designed for a server per application. All resource callbacks must be specified within a single const array in the nanocoap_server example in RIOT. On the client side, gcoap tracks a configurable number of open requests in an array. In contrast, nanocoap is focused on handling one request at a time in the nanocoap_get() function in nanocoap_sock.c.

gcoap's timeout capability for a client request provides for lightweight confirmable messaging without specifically supporting the CON message type yet. nanocoap already provides CON messaging.

### Simple high-level API
* A simple, no-payload request/response is a single function call.
* A payload-based request/response includes an ...init(), write the payload, and ...finish().
* Consistent API between request and response.
* User is never expected to write a CoAP option, at the cost of an extra memmove().

The contrast between gcoap and nanocoap APIs is not that great. However, gcoap is well-documented in the RIOT Modules>Networking>CoAP source documentation. nanocoap recently added a coap_reply_simple(), which also writes the content format option.

## Major Features ToDo
1. Observe protocol (RFC 7641)
1. Block protocol (RFC 7959)
1. Confirmable messaging -- message type CON/ACK

Also see current [issues](https://github.com/kb2ma/RIOT/issues).

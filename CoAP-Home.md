This page is the home for RIOT's [CoAP](http://coap.technology/) support. RIOT includes two native implementations, as well as packages for other libraries. 

## nanocoap
[[nanocoap|nanocoap-Home]] has a more granular, lower level API for devices with more constrained resources. Messages are processed synchronously. A CoAP client sends and receives messages in the calling application thread, and a CoAP server runs in a dedicated thread. 

## gcoap
[[gcoap|gcoap-Status]] has a simpler, higher level API, and runs in its own thread. gcoap reuses nanocoap's more granular functions internally. Messages are processed asynchronously. A CoAP client sends messages from the calling application thread, but responses are received via a callback from the gcoap thread. The gcoap thread also acts as a CoAP server.

## Packages
RIOT provides packages for the [libcoap](https://libcoap.net/) and [microcoap](https://github.com/1248/microcoap) libraries.
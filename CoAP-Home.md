This page is the home for RIOT's [CoAP](http://coap.technology/) support. RIOT includes two native implementations, as well as packages for other libraries. 

## nanocoap
[[nanocoap|nanocoap-Home]] has a more granular, flexible, and lower level API. Messages are processed synchronously. A CoAP client sends and receives messages in the calling application thread, or a CoAP server runs in a dedicated thread.

nanocoap is well suited for devices with less resources, or for dedicated client or server applications. See the _nanocoap_server_ example.

## gcoap
[[gcoap|gcoap-Status]] has a simpler, higher level API, and and reuses nanocoap's more granular functions internally. gcoap runs in its own thread, and messages are processed asynchronously. A CoAP client sends messages from the calling application thread, but responses are received via a callback from the gcoap thread. The gcoap thread also acts as a CoAP server.

gcoap is well suited as a hub for more extensive message processing, or just as a simple API if resource use is not a concern. See the _gcoap_ command line messaging example.

## Packages
RIOT provides packages for the [libcoap](https://libcoap.net/) and [microcoap](https://github.com/1248/microcoap) libraries.
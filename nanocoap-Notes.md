I am using Kaspar Schleiser's [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) as a module within RIOT, and extending it as needed for use by gcoap. This page lists the extensions for reference and discussion.

nanocoap.c/.h need a copyright header.

Removed dependency on posix_sockets. Don't use arpa/inet.h header. Use HTONS from byteorder.h rather then htons(). Define ssize_t.

Added many #defines for CoAP codes. Move all such defines here? I put the Content-Format codes in gcoap's header because they did not exist at all in nanocoap's header.

Set the payload length to zero at the top of coap_parse() in case there is not a payload for the response.


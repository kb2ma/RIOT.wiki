I am using Kaspar Schleiser's [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) as a module within RIOT, and extending it as needed for use by gcoap. This page lists the extensions for reference and discussion.

nanocoap.c/.h need a copyright header.

Added a dependency on posix_sockets module. This dependency allows use of htons()/ntohs(). From the perspective of gcoap, this dependency increases resource requirements. However, its use is hidden within the nanocoap layer. Historically, gcoap used the byteorder_... functions, but now it will use NTOHS()/HTONS(). Also, we retain the definition of coap_hdr_t.id as an uint16_t, rather than a network_uint16_t, as gcoap defined it. The use of a uint16_t simplifies the struct and keeps the attribute generic.


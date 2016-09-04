I am using Kaspar Schleiser's [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) as a module within RIOT, and extending it as needed for use by gcoap. This page lists the extensions for reference and discussion.

nanocoap.c/.h need a copyright header.

Removed dependency on posix_sockets. Don't use arpa/inet.h header. Use HTONS from byteorder.h rather then htons(). Define ssize_t.


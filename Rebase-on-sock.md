This page describes the steps and changes to transform gcoap from a basis on the GNRC stack to the sock API. See the [gcoap/sock branch](https://github.com/kb2ma/RIOT/tree/gcoap/sock).

## Structure 
### sys/net/application/coap
Moved `gcoap.c` to here from `sys/net/gnrc/application/coap`

### sys/include/net/gnrc
Add `gcoap.h` here. Update `sys/include/net/gnrc/coap.h` to simply include the new file.

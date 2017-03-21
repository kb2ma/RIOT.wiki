We investigated...

| text | data | bss  | dec  | Notes |
| ---- | ---- | ---- | ---- | -------- |
| 2143 |  204 | 1182 | 3529 | gcoap.o -- 2 observers and 2 registrations |
| 2059 |  160 | 1182 | 3401 | gcoap.o -- 1 observer and 1 registration |
| 1102 |    0 |    0 | 1102 | nanocoap.o |
| 349  |    0 |    0 | 349 | nanocoap_sock.o |

### Notes
1. 1024 B of bss for gcoap.o is the standard thread stack.
2. nanocoap includes `coap_build_reply()`, `coap_reply_simple()`, and `coap_well_known_core_default_handler()`. Not needed by gcoap.
3. nanocoap includes `nanocoap_sock.c` in Makefile.nanocoap. Not needed by gcoap.
This page shows memory use for gcoap, and for comparison, libcoap.

# gcoap with Observe

| text | data |  bss | Notes |
| ---: | ---: | ---: | :---- |
| 2143 |  204 | 1182 | gcoap.o -- 2 observers and 2 registrations<br>1 observer and 1 registration: text 2059, data 160<br>Before addition of Observe: text 1347, data 116 |
| 1102 |    0 |    0 | nanocoap.o |
| 349  |    0 |    0 | nanocoap_sock.o |
| 3594 |  204 | 1182 | **Total** -- 2 observers and 2 registrations<br>(text 3510 and data 160 if 1 observer and 1 registration) |

### Notes
1. The standard thread stack consumes 1024 B of bss in gcoap.o.
2. nanocoap includes `coap_build_reply()`, `coap_reply_simple()`, and `coap_well_known_core_default_handler()`. Not needed by gcoap.
3. nanocoap includes `nanocoap_sock.c` in Makefile.nanocoap. Not needed by gcoap.


# libcoap

libcoap includes more functionality -- client-side Observe as well as Block, more coverage of options like Uri-Query, and generally more detailed handling.

| text | data |  bss | Notes |
| ---: | ---: | ---: | :---  |
| 3351 |  0 | 1404 | net.o      |
| 3216 |  0 |   0  | resource.o  |
| 1373 |  0 |   0  | uri.o       |
|  991 |168 |   0  | pdu.o       |
|  914 |  0 |   0  | option.o    |
|  498 |  0 |   0  | block.o     |
|  366 |  0 |   0  | async.o     |
|  290 |  1 |   0  | debug.o     |
|  156 |  0 |   0  | coap_list.o |
|   72 |  0 |   0  | encode.o    |
|   50 |  0 |   0  | hashkey.o   |
|   38 |  0 |   0  | str.o       |
|   12 |  0 |   0  | subscribe.o |
|11327 | 168 | 1404 | **Total** |

### Notes
1. libcoap also uses heap for dynamic allocations

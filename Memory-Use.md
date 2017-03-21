
# gcoap with Observe

We investigated...


| text | data |  bss |  dec | Notes |
| ---: | ---: | ---: | ---: | :---- |
| 2143 |  204 | 1182 | 3529 | gcoap.o -- 2 observers and 2 registrations |
| 2059 |  160 | 1182 | 3401 | gcoap.o -- 1 observer and 1 registration |
| 1102 |    0 |    0 | 1102 | nanocoap.o |
| 349  |    0 |    0 | 349 | nanocoap_sock.o |

### Notes
1. 1024 B of bss for gcoap.o is the standard thread stack.
2. nanocoap includes `coap_build_reply()`, `coap_reply_simple()`, and `coap_well_known_core_default_handler()`. Not needed by gcoap.
3. nanocoap includes `nanocoap_sock.c` in Makefile.nanocoap. Not needed by gcoap.


# libcoap

| text | data |  bss | dec  | Notes |
| ---: | ---: | ---: |---: | :---   |
| 3351 |  0 | 1404 | 4755 | net.o      |
| 3216 |  0 |   0  |3216  | resource.o  |
| 1373 |  0 |   0  |1373  | uri.o       |
|  991 |168 |   0  |1159  | pdu.o       |
|  914 |  0 |   0  | 914  | option.o    |
|  498 |  0 |   0  | 498  | block.o     |
|  366 |  0 |   0  | 366  | async.o     |
|  290 |  1 |   0  | 291  | debug.o     |
|  156 |  0 |   0  | 156  | coap_list.o |
|   72 |  0 |   0  |  72  | encode.o    |
|   50 |  0 |   0  |  50  | hashkey.o   |
|   38 |  0 |   0  |  38  | str.o       |
|   12 |  0 |   0  |  12  | subscribe.o |

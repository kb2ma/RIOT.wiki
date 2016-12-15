Documenting current tests, and defining new ones to support Issue [#20](https://github.com/kb2ma/RIOT/issues/20) to increase coverage.

# Client Request

| Function | Test | Notes |
| -------- | ---- | ----- |
| `gcoap_req_init()` | | |
| `gcoap_req_finish()` | | |
| `gcoap_request()` | `test_gcoap__client_get_req()` | success, no payload |
| `gcoap_req_send2()` | `test_gcoap__client_get_req()` | success |
| `gcoap_req_send2()` |  | fail, open requests full |

Must recompile to test token lengths (GCOAP_TOKENLEN). Test token lengths 0 and 8.

# Client Response
| Function | Test | Notes |
| -------- | ---- | ----- |
| `_coap_parse()` | `test_gcoap__client_get_resp()` | success |
| `_receive()` |  | fail, response too big |

# Server Request
| Function | Test | Notes |
| -------- | ---- | ----- |
| `_coap_parse()` |  | fail on unhandled critical option (use Uri-Port) |

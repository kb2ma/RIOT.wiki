Documenting current tests, and defining new ones to support Issue [#20](https://github.com/kb2ma/RIOT/issues/20) to increase coverage.

# Client Request

| Function | Test | Notes |
| -------- | ---- | ----- |
| `gcoap_req_init()` | | |
| `gcoap_req_init()` |  | success for 0-byte token |
| `gcoap_req_init()` |  | success for 8-byte token |
| `gcoap_req_finish()` | | |
| `gcoap_request()` | `test_gcoap__client_get_req()` | success, no payload |
| `gcoap_req_send()` | `test_gcoap__client_get_req()` | success |
| `gcoap_req_send()` |  | fail, open requests full |

# Client Response
| Function | Test | Notes |
| -------- | ---- | ----- |
| `_coap_parse()` | `test_gcoap__client_get_resp()` | success |
| `_receive()` |  | fail, response too big |

# Server Request
| Function | Test | Notes |
| -------- | ---- | ----- |
| `_coap_parse()` |  | fail on unhandled critical option (use Uri-Port) |

We would like to support both nanocoap and yacoap within gcoap. It turns out that these two applications are similar. The table below compares the functions used by both.

## Incoming Request

| nanocoap  | yacoap | Notes and gcoap |
| ------------- | ------------- | ---------- |
| `coap_parse()`  | `coap_parse()`  | gcoap uses the nanocoap implementation, which differs from yacoap in the CoAP PDU struct and order of params. |
| `coap_handle_req()`<br>Callback provides a single coap_pkt_t for read and write. | `coap_handle_request()`<br>Callback provides separate pkts for read and write, and includes an array of resource structs. | nanocoap uses an internal array of 'endpoints', which are like resources. Both libraries assume that the server provides resources only for itself. There is no notion of an external application registering endpoints with the server.<br>gcoap allows an external application to register endpoints with `gcoap_register_listener()`. gcoap uses its own internal `_handle_req()`, which finds the callback from its list of registered arrays of endpoints.|
| Callback must set options, for example content type, with `coap_put_option_ct()`, then writes the payload, and finally executes `coap_build_reply()`.| `coap_make_response()`  | If a payload, callback executes `gcoap_resp_init()`, writes the payload, and then executes `gcoap_finish()`. If no payload, callback executes a single function, `gcoap_response()`. These functions accept a code for content type, which gcoap then uses to write the actual CoAP options. |
| N/A | `coap_build()`<br>The server executes this function after the request callback. | N/A |
| `sock_udp_send()` | `sendto()` | gcoap calls its internal `_send_buf()`.<br>All three functions require only buffer, length, and destination address/port. |

## Outgoing Request

| nanocoap  | yacoap | Notes and gcoap |
| ------------- | ------------- | ---------- |
| `coap_build_hdr()`<br>`coap_put_option_url()` | `coap_make_request()` | Callback must execute `gcoap_request()` if no payload, or `gcoap_req_init()` if a payload will follow. |
| N/A <br>Does not support request payload. | `coap_build()` | `gcoap_req_built()` after writing the payload |
| `sock_udp_send()` | `send_to()` | `gcoap_req_send()`<br>The send function for all three libraries requires buffer, length, and destination address/port. `gcoap_req_send()` also includes the handler callback for when response received. |

## Incoming Response

| nanocoap  | yacoap | Notes and gcoap |
| ------------- | ------------- | ---------- |
| `coap_parse()` | `coap_parse()` | `coap_parse()` |
| N/A <br>Does not support generic response handling. | `coap_handle_response()` <br>Executes callback in coap_resource_t. Expects only a single outstanding request. | gcoap finds the memo for the request, with `_find_req_memo()`. <br>gcoap then executes the callback handle passed in to `gcoap_req_send()`. |

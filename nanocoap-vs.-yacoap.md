We would like to support both nanocoap and yacoap within gcoap. It turns out that these two applications are similar. The table below compares the functions used by both.

## Incoming Request

| nanocoap  | yacoap | Notes and gcoap |
| ------------- | ------------- | ---------- |
| `coap_parse()`  | `coap_parse()`  | gcoap uses the nanocoap implementation, which differs from yacoap in the CoAP PDU struct and order of params. |
| `coap_handle_req()`<br>Callback provides a single coap_pkt_t for read and write. | `coap_handle_request()`<br>Callback provides separate pkts for read and write, and includes an array of resource structs. | nanocoap uses an internal array of 'endpoints', which are like resources. Both libraries assume that the server provides resources only for the current application. There is no notion of registering endpoints. They both seem designed to expect multiple servers running on separate ports. For yacoap, this approach also means multiple threads.<br>gcoap uses its own internal `_handle_req()`, which finds the callback from its list of external arrays of endpoints, which means only a single server is required. Endpoint arrays are registered with `gcoap_register_listener()`.|
| Callback must set options, for example content type, with `coap_put_option_ct()`. | `coap_make_response()`  | Callback must execute `gcoap_resp_format()` and optionally `gcoap_resp_content()` for a payload.|
| `coap_build_reply()`<br>Assumes this function is called by the request callback. | `coap_build()`<br>Expects the server to call this after the request callback. | gcoap calls its own internal `_finish_packet()`. |
| `sock_udp_send()` | `sendto()` | `_send_packet()`<br>All three functions require only buffer, length, and destination address/port. |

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

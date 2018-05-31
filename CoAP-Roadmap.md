We would like to complete basic CoAP functionality for nanocoap and gcoap, including the Observe and Block extensions. This functionality provides a solid foundation on which to build higher level services, like pub-sub. This page proposes a sequence of PRs toward completion.

The coap option functions below bring the nanocoap and gcoap APIs much closer together. In fact the gcoap API will become mostly convenience/sugar on the nanocoap API. See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details.

| Subject | Library | Description |
| ------- | ------- | ----------- |
| coap_pkt_t message build | nanocoap | Use a coap_pkt_t when build a message. #9085 |
| Simpler API for options | nanocoap | Adds coap_opt_add_...() functions. Also in #9085. |
| Simpler API for options | gcoap | Use coap_opt_add_...() functions. #9156. This foundation work provides significantly more common infrastructure between the projects. |
| Isolate coap_put_option...() functions| nanocoap | Use a compile-time macro to deprecate use of buffer-based application-level functions like coap_put_option_ct(). The preferred approach for that function is to use the coap_pkt_t-based coap_opt_add_uint(). #8920 should comply with this. |
| Isolate coap_get_option...() functions| nanocoap | Rename these functions to coap_opt_get...(). Can inline the old functions on top of the new ones. However, we should deprecate the old function names. #8920 should comply with this. |
| Add module level documentation | nanocoap | Documents the API created above and provides more direction on how to use it. |
| API update for 'finish' functions. | gcoap | Deprecate use of `gcoap_finish()` after payload written in favor of `gcoap_opt_finish_format()` before payload written. Simplifies implementation. |
| Finish Block extension | nanocoap | #8932 implements block2; block1 already complete |
| Finish Observe extension for server | gcoap | #7548 includes confirmable notifications |
| Finish confirmable messaging | gcoap | Add option to pause calling thread rather than copying the sent buffer. |
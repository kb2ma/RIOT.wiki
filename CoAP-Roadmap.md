We would like to complete basic CoAP functionality for nanocoap and gcoap. This functionality provides a solid foundation on which to build higher level services, like pub-sub. This page proposes a sequence of PRs toward completion.

| Subject | Library | Description |
| ------- | ------- | ----------- |
| coap_pkt_t message build | nanocoap | Use a coap_pkt_t when build a message. #9085 |
| Simpler API for options | nanocoap | coap_opt_add_...() functions. Also in #9085|
| Simpler API for options | gcoap | coap_opt_add_...() functions. #9156. This foundation work provides significantly more common infrastructure between the projects. |
| | | |
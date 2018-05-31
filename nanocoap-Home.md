nanocoap is a native implementation of [[CoAP for RIOT|CoAP-Home]].

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Partially implemented, including piggybacked ACKs. See `nanocoap_get()` and open [#9086](https://github.com/RIOT-OS/RIOT/pull/9086) to make it more generic. |
| coap_pkt_t based message build| Uses a coap_pkt_t to create a message. In progress in [#9085](https://github.com/RIOT-OS/RIOT/pull/9085). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details.|
| Simpler Option support | Allows the user to add options using the coap_pkt_t based API. In progress in [#9085](https://github.com/RIOT-OS/RIOT/pull/7192). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details. |
| [Block extension](https://tools.ietf.org/html/rfc7959) | Block2 support in open [#8932](https://github.com/RIOT-OS/RIOT/pull/8932). Block1 support already integrated. |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Not implemented |

See all open 'nanocoap' [PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+nanocoap+is%3Aopen+) and [Issues](https://github.com/RIOT-OS/RIOT/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+sort%3Aupdated-desc+nanocoap). See all CoAP-tagged [PRs](https://github.com/RIOT-OS/RIOT/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc+label%3ACoAP) and [Issues](https://github.com/RIOT-OS/RIOT/issues?q=is%3Aissue+is%3Aopen+label%3ACoAP).

## Learning More
See the online [API documentation](http://doc.riot-os.org/group__net__nanocoap.html). Also, see the _nanocoap_server_ example.

## Roadmap
Below are other features we have in mind.

* Add module-level documentation to the API document, similar to [gcoap](http://doc.riot-os.org/group__net__gcoap.html). The primary need for a user is a guide to how to use the API.
* The new simpler Option support described above in the Feature section is a competing approach to nanocoap's traditional direct use of the message buffer to add options. A number of application-level functions, like coap_put_option_uri() and coap_put_option_block1() use the direct approach. Do we want to deprecate these functions to encourage use of the coap_pkt_t-based functions? We could at least allow a compile-time macro to elide them if desired. Certainly gcoap will want to take this approach. Also adapt [#8920](https://github.com/RIOT-OS/RIOT/pull/8920).

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.04 | Added Block1 support ([#8788](https://github.com/RIOT-OS/RIOT/pull/8788)). |
| 2018.01 | Integrate as RIOT module ([#8123](https://github.com/RIOT-OS/RIOT/pull/8123)). Historically was an external package. |

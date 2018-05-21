nanocoap is an implementation for [[CoAP for RIOT|CoAP-Home]].

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Partially implemented, including piggybacked ACKs. |
| coap_pkt_t based message build| Uses a coap_pkt_t to create a message. In progress in [#9085](https://github.com/RIOT-OS/RIOT/pull/9085). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details.|
| Simpler Option support | Allows the user to add options using the coap_pkt_t based API. In progress in [#9085](https://github.com/RIOT-OS/RIOT/pull/7192). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details. |
| [Block extension](https://tools.ietf.org/html/rfc7959) |  |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Not implemented |

See all open ['nanocoap' PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+nanocoap+is%3Aopen+).

## Learning More
See the online [API documentation](http://doc.riot-os.org/group__net__gcoap.html).

## Roadmap
Below are other features we have in mind.

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.01 | Request retries for piggybacked ACK response ([#7337](https://github.com/RIOT-OS/RIOT/pull/7337))

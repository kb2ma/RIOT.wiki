nanocoap is an implementation for [[CoAP for RIOT|CoAP-Home]].

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Partially implemented, including piggybacked ACKs. See [#7192](https://github.com/RIOT-OS/RIOT/pull/7192) for details and roadmap. |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Implemented server for non-confirmable message type. Open PR [#7058](https://github.com/RIOT-OS/RIOT/pull/7058) for confirmable message type. |
| Generic Option support | Allows the user to add options manually using a new nanocoap API. In progress in [#9156](https://github.com/RIOT-OS/RIOT/pull/7192). See [API Options](https://github.com/RIOT-OS/RIOT/wiki/CoAP-API-Options-Update) for details. |
| [Block extension](https://tools.ietf.org/html/rfc7959) | Not implemented |

See all open ['nanocoap' PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+nanocoap+is%3Aopen+).

## Learning More
See the online [API documentation](http://doc.riot-os.org/group__net__gcoap.html).

## Roadmap
Below are other features we have in mind.

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.01 | Request retries for piggybacked ACK response ([#7337](https://github.com/RIOT-OS/RIOT/pull/7337))

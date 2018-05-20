gcoap is an implementation for [[CoAP for RIOT|CoAP-Home]]. It uses [nanocoap](https://github.com/kaspar030/sock/tree/master/nanocoap) for base CoAP structs and functionality.

## Feature Status

| Feature | Description |
| ------- | ---------- |
| Confirmable message type | Partially implemented, including piggybacked ACKs. See #7192 for details and roadmap. |
| [Observe extension](https://tools.ietf.org/html/rfc7641) | Implemented server for non-confirmable message type. Open PR #7058 for confirmable message type. |
| [Block extension](https://tools.ietf.org/html/rfc7959) | Not implemented |

See [all related PRs](https://github.com/RIOT-OS/RIOT/pulls?utf8=%E2%9C%93&q=is%3Apr+sort%3Aupdated-desc+gcoap+is%3Aopen+).

Also see an example [data collection app](https://github.com/kb2ma/RIOT/wiki/Data-Collection-Overview) for use of gcoap.

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.01 | Piggyback ACK for Confirmable (PR [#7337](https://github.com/RIOT-OS/RIOT/pull/7337))
| 2017.07 | Server side of the Observe protocol (PR [#6469](https://github.com/RIOT-OS/RIOT/pull/6469))
| 2017.01 | Reimplement networking code to use sock rather than GNRC (PR [#6117](https://github.com/RIOT-OS/RIOT/pull/6117))
| 2016.10 | GNRC-based gcoap (PR [#5598](https://github.com/RIOT-OS/RIOT/pull/5598)) |

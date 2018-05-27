CoAP services build on the base implementations in [[CoAP for RIOT|CoAP-Home]]. Services include implementations of IETF CoRE [standards and drafts](https://datatracker.ietf.org/wg/core/documents/), as well as RIOT-internal projects.

## Feature Status

| Feature | Description |
| ------- | ---------- |
| [Resource Directory](https://datatracker.ietf.org/doc/draft-ietf-core-resource-directory/) | Full client implementation in progress in [#7428](https://github.com/RIOT-OS/RIOT/pull/7428). Simple client already integrated. |
| System monitoring | Provides URIs to monitor system status. See open [#7429](https://github.com/RIOT-OS/RIOT/pull/7429). |

## Learning More
See the _rdcli_simple_ example.

## Roadmap
Below are other features we have in mind.

* Pub-Sub as defined in the [draft](https://datatracker.ietf.org/doc/draft-ietf-core-coap-pubsub/).

## Milestones
| Release | Description |
| ------- | ----------- |
| 2018.04 | Simple Resource Directory client ([#7406](https://github.com/RIOT-OS/RIOT/pull/7406)). |

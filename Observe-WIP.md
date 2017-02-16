This page includes important notes as we develop the Observe implementation. Created PR [#6469](https://github.com/RIOT-OS/RIOT/pull/6469) for WIP development.

To support this work, also added unit testing framework to nanocoap in sock repository PR [#11](https://github.com/kaspar030/sock/pull/11).

# Registration
A client MUST NOT register twice for the same resource. The server implementation should enforce this requirement.

# Tests
Presently tests are run manually, but we will add them to the functional tests implemented with Pexpect.
## Setup
For these tests, we assume the user is running over a TAP interface. So, set that up first.
* Server: gcoap CLI; manually initialize the ``fe80::bbbb:2`` static address
* Client: soscoap stats_reader example; see file comment to run it
* Remote Client: libcoap example client; sends commands to soscoap stats_reader. For example, commands the reader to deregister. Use of a CoAP client is just a convenience for now to send the commands; CoAP isn't necessary to send the commands. Even better would be to add a CLI to the stats_reader client to send commands. 
* Remote Server: libcoap example server; receives gcoap CLI requests, which generate Observe notifications. This client doesn't doesn't do anything with the requests. It just receives them so the gcoap server can generate Observe notifications.

| Test | Notes |
| ---- | ----- |
| GET without Observe option | Verify that basic request works. |
| GET with Observe option | See details below. |
| Too many memos | Try adding more observe registrations than specified by GCOAP_OBS_REGISTRATIONS_MAX. Reduce this value to 1 for simplicity. If successful, the response will not include an Observe option. |
| Too many observers | Try adding registrations from more endpoints (address and/or port) than specified by GCOAP_OBS_CLIENT_MAX. Reduce this value to 1 for simplicity. If successful, the response will not include an Observe option. |

### Get with Observe option test

| Step | Description |
| ---- | ----------- |
| Remote client POSTs /reg to client, which triggers client to send GET for /cli/stats with Observe register option. | Verify that observer endpoint and observe memo have been saved. Verify Observe option added to response. |
| Send a `/cli/stats` GET request from the server CLI to the remote server, which updates the count of messages sent. | Verify server also sends Observe notification to client. |
| Send a second `/cli/stats` GET request within 128 sec. to remote server | Verify the Observe value in the notification has a greater serial number. |
| Remote client POSTs /dereg to client, which triggers client to send GET for /cli/stats with Observe deregister option. | Verify Observe option _not_ added to response. |
| Send a `/cli/stats` GET request from the server CLI to the remote server, which updates the count of messages sent. | Verify server does not send Observe notification to client. |

Also run this test with GCOAP_OBS_TICK_EXPONENT values of 16 and 24, for example:<br>`$ CFLAGS="-DGCOAP_OBS_TICK_EXPONENT=16" make && make term`

Verify Observe option values are in the expected range -- 2 bytes for exponent 16, and 1 byte for exponent 24.

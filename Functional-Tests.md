Functional tests for gcoap are implemented in the [gcoap-test](https://github.com/kb2ma/gcoap-test) repository. The tests run instances of a gcoap client and server in a controlled manner. The test infrastructure is based on three components:

1. gcoaptest server -- a server implemented with our [SOS CoAP](https://github.com/kb2ma/soscoap) Python library that accepts requests from a gcoap client.
2. libcoap client -- a client implemented with the [libcoap](https://libcoap.net/) client example that sends requests to a gcoap server.
3. Scripts to perform the tests, based on [Pexpect](https://github.com/pexpect/pexpect).

# Client Tests
Client tests are implemented in `riot2gcoaptest.py`. See the file comments for how to run the tests.

| Test | Notes |
| ---- | ----- |
| `repeat-get` | Repeatedly sends a GET request to the test server. Can be combined with the `repeat-get` server test to exercise gcoap. |
| `toobig` | Sends a request where the response is too big for the gcoap input buffer. This test succeeds when gcoap times out on the response. We prefer the ability to read such a response; see [Issue #26](https://github.com/kb2ma/RIOT/issues/26). |
| `toomany` | Sends requests to fill the buffer of open requests, to assure overflow is handled gracefully. |

# Server Tests
Server tests are implemented in `libcoap2riot.py`. For the server, start the RIOT gcoap command line example. For the client, see the comments in the test file for how to run it.

| Test | Notes |
| ---- | ----- |
| `repeat-get` | Repeatedly receives a GET request from the libcoap client. Can be combined with the `repeat-get` client test to exercise gcoap. In other words, run the client test repeatedly (with the `-r` option), which provides a gcoap instance, and also is sending client requests. While that is running, run this server test repeatedly, too. |
| `toobig` | Receives a POST request that is too big for the gcoap input buffer. This test succeeds when gcoap times out. We prefer the ability to read such a request so we can send a 4.13 response (Request entity too large). See [Issue #26](https://github.com/kb2ma/RIOT/issues/26). |
| `nopath` | Receives a GET request for `/bogus`, which the server does not understand. Returns a 4.04 response. |
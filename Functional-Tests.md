This page describes how we test gcoap.

1) Run unit tests.

2) Accept request from client, where payload makes PDU too big. Uses libcoap example client.

`echo 123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890 |./coap-client -N -m post -T 5a coap://[fe80::4cf2:afff:feb2:f3b0%tap0]/abcd -f -`

Expect gcoap to not respond. With DEBUG enabled, CLI shows:
> gcoap: udp recv failure: -105

We would like to know if the incoming buffer is a request, so we can provide a 4.13 response (Request entity too large) to the sender. See Issue #26.

3) Send request to server, where response payload makes PDU too big. Uses GcoapTester server.

`coap get fe80::f8a3:c9ff:fe7c:6c3f 5683 /toobig`

With DEBUG enabled, expect CLI to show:

> gcoap_cli: sending msg ID 59138, 13 bytes<br>
> gcoap: udp recv failure: -4<br>
> gcoap: udp recv failure: -105

The first failure is actually due to the interrupt message gcoap sends internally to bump the sock out of receive mode with no timeout. The second failure (-105) is the expected -ENOBUFS. As with item 2) above, we could print a friendlier message to the CLI without being in DEBUG mode, if we could read the incoming buffer.


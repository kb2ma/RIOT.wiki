This page describes how we test gcoap.

1) Run unit tests.

2) Try request from client, where payload makes PDU too big. Uses libcoap example client. Expect a 4.13 response (Request entity too large).

`echo 123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890 |./coap-client -N -m post -T 5a coap://[fe80::4cf2:afff:feb2:f3b0%tap0]/abcd -f -`

3) Try request to server, where response payload makes PDU too big. Uses GcoapTester server.

`coap get fe80::f8a3:c9ff:fe7c:6c3f 5683 /toobig`


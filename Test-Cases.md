This page describes how we test gcoap.

1. Run unit tests.

2. Try request from client too big, using libcoap example client.

`echo 123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890 |./coap-client -N -m post -T 5a coap://[fe80::4cf2:afff:feb2:f3b0%tap0]/abcd -f -`


This page describes the various messaging scenarios that gcoap must handle, particularly to integrate confirmable messaging.

1. _CON request, piggyback response_ 

This is the most common confirmable scenario.
```
a. CON -->
b. <-- ACK/RST
```
Server implementation is simple. The server at (b) reads the request, and uses message type ACK. Currently, the server always uses a NON message type.

Client implementation requires the ability to resend, as added to gcoap_request_memo_t. gcoap's approach is similar to nanocoap's, in `nanocoap_get()`. gcoap reuses the macros for timeout, maximum number of retransmissions, etc. gcoap stores the count of remaining sends in the `send_limit` attribute. gcoap reuses its existing timeout mechanism for non-confirmable messages.

2. _CON request, separate response_

The server responds with an empty ACK at (b). The semantic response in (d) actually is a request back to the client. So, the client must retain the request memo until (c).
```
a. CON -->
b. <-- ACK
c. ...
d. <-- CON (NON)
e. ACK/RST, if CON request -->
```
The server handling at (b) is similar to scenario (1). However, the response is an empty message, so the gcoap code internal handling must ensure any token is removed.

The server's semantic response at (d) is treated essentially as a new request. However, the response reuses the token from the original request at (a). We must add this ability to the nanocoap API. Also, the response at (d) may be sent non-confirmably, but there are no extra issues with this choice.

3. _NON request and response_

This is the common non-confirmable sequence that gcoap already handles.
```
a. NON -->
b. <-- NON/(RST)
```
A RST response at (b) is optional if the server can't process the request. However, gcoap does not generate this response.

4. _NON Observe notification_

A notification response to an Observe request may be non-confirmable. gcoap already handles this scenario.
```
a. NON -->
b. ...
c. <-- NON
( d. RST --> )
```
(d) is possible per RFC 7641, but not supported currently.

5. _CON Observe notification_

A notification response to an Observe request also may be confirmable. In fact, the server _must_ send a confirmable notification at least once a day. Conceptually, a confirmable notification is like the separate response in scenario 2.
```
a. NON/CON -->
b. ...
c. <-- CON
d. ACK/RST -->
```

6. _NON request, CON response_ (_NOT_ supported)

Theoretically, the response to a non-confirmable request could be confirmable. I can't imagine this scenario though, because the request from the client at (a) is non-confirmable. If the client wanted to ensure it received a response, it would have sent the request confirmably.
```
a. NON -->
b. <-- CON
c. ACK/RST -->
```

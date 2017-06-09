This page describes the various messaging scenarios that gcoap must handle, particularly to integrate confirmable messaging.

1. _CON request, piggyback response_ 
This is the most common confirmable scenario.
```
a. CON -->
b. <-- ACK
```

2. _CON request, separate response_
The server responds with an empty ACK at b. The semantic response in c actually is a request back to the client. So, the client must retain the request memo until c.
```
a. CON -->
b. <-- ACK
c. ...
d. <-- CON
e. ACK -->
```

3. _NON request and response_
This is the common non-confirmable sequence that gcoap already handles.
```
a. NON -->
b. <-- NON
```

4. _NON request, CON response_
The response to a non-confirmable request conceivably could be confirmable.
```
a. NON -->
b. <-- CON
c. ACK -->
```

5. _NON Observe notification_
A notification response to an Observe request may be non-confirmable. gcoap already handles this scenario.
```
a. NON/CON -->
b. ...
c. <-- NON
```

6. _CON Observe notification_
A notification response to an Observe request also may be confirmable. In fact, the server _must_ send a confirmable notification at least once a day. Conceptually, a confirmable notification is like the separate response in scenario 2.
```
a. NON/CON -->
b. ...
c. <-- CON
d. ACK -->
```
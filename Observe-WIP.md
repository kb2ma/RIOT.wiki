This page includes important notes as we develop the Observe implementation.

# Registration
A client MUST NOT register twice for the same resource. The server implementation should enforce this requirement.

# Tests
Presently tests are run manually in the CLI, but we will add them to the functional tests implemented with Pexpect.

| Test | Notes |
| ---- | ----- |
| GET without Observe option | Verifies that basic request works. |
| GET with Observe option | Same test, but ensure the observer endpoint and observe memo have been saved.<br>Presently we verify by viewing DEBUG output in the CLI. Easy access to the count of these entities would be convenient. How about adding them to the `coap info` CLI command? Pexpect can then parse the output. |

This page includes important notes as we develop the Observe implementation.

# Tests
Presently tests are run manually in the CLI, but we will add them to the functional tests implemented with Pexpect.

| Test | Notes |
| ---- | ----- |
| GET without Observe option | Verifies that basic request works. |
| GET with Observe option | Same test, but ensure the observer endpoint and observe memo have been saved.<br>Presently we verify by viewing DEBUG output in the CLI. We really need easy access to the count of these entities. How about adding them to the `coap info` CLI command? |

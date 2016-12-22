Unit tests are straightforward success cases. Much of the functionality occurs in static functions, and is difficult to test externally. Test cases include sending a client writing a request and reading the server response, as well as a server reading a request and writing a response.

# Running the tests

`$ cd tests/unittests`

`$ OUTPUT="TEXT" make tests-gcoap`

`# Try min/max token lengths`

`$ OUTPUT="TEXT" CFLAGS="-DGCOAP_TOKENLEN=0" make tests-gcoap`

`$ OUTPUT="TEXT" CFLAGS="-DGCOAP_TOKENLEN=8" make tests-gcoap`

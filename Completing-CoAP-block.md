Presently, RIOT includes server side implementations of block1 and block2. We would like to add client side implementations. At the same time, we are working to complete the struct-based API. So, this document documents how we plan to integrate the client side implementations, including the function names.

# Write Option for Content 
In this scenario, we slice up some large content into smaller blocks and send it to the remote endpoint. This is a client POST/PUT request for block1, and a server GET response for block2.

For block2 server response, use coap_block2_init() to read block in request packet. No new functions needed here.

For block1 client request, the slicer for the initial request is zeroed in the app. However, subsequent requests must know the offset in the content to start writing. The client will use the block option from the previous response to init the slicer for this next request. (??? Does the client also read the previous response to confirm that the server wants to keep going ???) Create `coap_block1_init((out) coap_block_slicer_t, (in) coap_block1_t)`?

| Task | Buffer Functions | Struct Functions |
| ---- | ---------------- | ---------------- |
| write option | coap_opt_put_block() | coap_opt_add_block() |
| finish options | write 0xff | coap_opt_finish() |
| write payload slice | coap_blockwise_put_(bytes\|char) | -same- |
| finalize option (more blocks?) | coap_block_finish() | -same- |

# Write Option for Control

## Block1 response
A server must write a block option in the response to a block1 request. So, the response does not include a blockwise payload, although the response to the final request may contain a payload for the overall response to the sequence. For example, `/sha256` resource in the nanocoap_server example returns the digest in the final response.

In this case, the application will not have a slicer struct. Instead, the server simply will take the option from the request and put it in the response. Create coap_opt_put_block_control() and coap_opt_add_block_control().

## Block2 request
A client must write a block2 option in the request to receive a particular block. The client initializes this option for the first request. The client likely retrieves the block option in responses, and increments the offset to request the next block. The client also can use the new coap_opt_put_block_control() and coap_opt_add_block_control().

# Read Option
For either block1 or block2, client or server, the user simply wants to retrieve the block into a coap_block1_t struct. Note we need to rework so that the existing coap_get_block1() and coap_get_block2() as inline. They simply return a new coap_get_block() function as currently implemented in coap_get_block1(), which does some extra processing.
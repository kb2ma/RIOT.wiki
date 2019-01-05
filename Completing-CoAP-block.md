Presently, RIOT includes server side implementations of block1 and block2. We would like to add client side implementations. At the same time, we are working to complete the struct-based API. So, this document documents how we plan to integrate the client side implementations, including the function names.

# Write Content
In this scenario, we slice up some large content into smaller blocks and send it to the remote endpoint. This is a client POST/PUT request for block1, and a server GET response for block2.

For block2 server response, use coap_block2_init() to read block in request packet. No new functions needed here.

For block1 client request, the slicer for the initial request is zeroed in the app. However, subsequent requests must know the offset in the content to start writing. The client probably will use the block option from the previous response to init the slicer for this next request. Create `coap_block1_init((out) coap_block_slicer_t, (in) coap_block1_t)`?


| Task | Buffer Functions | Struct Functions |
| ---- | ---------------- | ---------------- |
| write option | coap_opt_put_block() | coap_opt_add_block() |
| finish options | write 0xff | coap_opt_finish() |
| write payload slice | coap_blockwise_put_(bytes\|char) | -same- |
| finalize option (more blocks?) | coap_block_finish() | -same- |
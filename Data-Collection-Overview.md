This section describes a typical data collection application we are creating with RIOT. This app will help us develop and exercise gcoap by using it as we expect others will.

As of Apr 2017, we are able to collect readings from a temperature sensor from its test code, and output to a terminal.

# Roadmap
1. Use generic SAUL API to collect data.
1. Use gcoap to send data to Nethead, via Observe.
1. Output data to a time series graph.
1. Use CBOR (and SenML?) to encode data.
1. Adapt COMI to send/receive data.
This section describes a practical data collection application we created with RIOT. This app helps us develop and exercise gcoap by using it as we expect others will.

As of May 2017, the app includes the features below. See the project [README](https://github.com/kb2ma/riot-data-collector) for more details.

1. Collects readings from a temperature sensor using the SAUL API.
1. Uses gcoap to send the readings to [Datahead](https://github.com/kb2ma/datahead), via Observe.
1. Supports several networking setups:
   1. RPL-based wireless through a border router
   1. SLIP-based on a border router
   1. native-based to test application messaging

# Roadmap
1. Use CBOR (and SenML?) to encode data.
1. Output data to a time series graph.
1. Adapt COMI to send/receive data?
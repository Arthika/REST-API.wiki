### Generic REST API considerations

* This API conforms a group of web-services that can be called according to a REST architecture by using JSON objects (for requests and replies).
* Services can be requested in streaming mode and non-streaming (polling) mode.
* Streaming services adheres to the chunked transfer encoding data transfer mechanism of HTTP 1.1.
* Services are provided as a RESTful HTTP "POST" web services.
* Requests (streaming/polling) are individually authenticated with a token obtained from the authentication process.
* Low latency mechanism is provided to increase order execution probability and prevent unexpected results.
* On streaming services, heartbeats (keep alive objects) are streamed when no information is sent during a time period.
* To avoid high data rates on streaming services, the user can provide an 'interval' parameter to reduce the amount of traffic (mobile environments).

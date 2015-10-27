Welcome to Arthika's API-REST wiki!

### API-REST Overview:

[0. Accounts and trading interfaces](https://github.com/Arthika/API-REST/wiki/0:-Accounts-and-TIs)    
[1. Price streaming](https://github.com/Arthika/API-REST/wiki/1:-Price-streaming)    
[2. Order status streaming](https://github.com/Arthika/API-REST/wiki/2:-Order-Status-Streaming)    
[3. Order management](https://github.com/Arthika/API-REST/wiki/3:-Order-placing)    
[4. Position and accounting status streaming](https://github.com/Arthika/API-REST/wiki/4:-Position-Accounting-streaming)    

### General API considerations

* This API conforms a group of web-services that can be called according to a REST architecture by using JSON objects (for requests and replies).
* Services can be requested in streaming mode and non-streaming (polling) mode.
* Streaming services adheres to the chunked transfer encoding data transfer mechanism of HTTP 1.1.
* Services are provided as a RESTful HTTP "POST" web services.
* Requests (streaming/polling) are individually authenticated with a token obtained from the authentication process.
* Low latency mechanism is provided to increase order execution probability and prevent unexpected results.
* On streaming services, heartbeats (keep alive objects) are streamed when no information is sent during a time period.
* To avoid high data rates on streaming services, the user can provide an 'interval' parameter to reduce the amount of traffic (mobile environments).

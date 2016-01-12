Welcome to Arthika's API-REST Reference wiki

### Table of Contents:
[0. Home](https://github.com/Arthika/API-REST/wiki/Authentication) (This file)          
[1. Authentication](https://github.com/Arthika/API-REST/wiki/Authentication)    
[2. Accounts and trading interfaces](https://github.com/Arthika/API-REST/wiki/Accounts-and-TIs)    
[3. Pricing](https://github.com/Arthika/API-REST/wiki/Pricing)    
[4. Order status](https://github.com/Arthika/API-REST/wiki/Orders)    
[5. Trading](https://github.com/Arthika/API-REST/wiki/Trading)    
[6. Position and accounting](https://github.com/Arthika/API-REST/wiki/Position-and-Accounting)    

### General API considerations

* This API conforms a group of web-services that can be called according to a REST architecture by using JSON objects (for requests and replies).
* Services can be requested in streaming mode and non-streaming (polling) mode.
* Streaming services adheres to the chunked transfer encoding data transfer mechanism of HTTP 1.1.
* Services are provided as a RESTful HTTP "POST" web services.
* Requests (streaming/polling) are individually authenticated with a token obtained from the authentication process.
* Low latency mechanism is provided to increase order execution probability and prevent unexpected results.
* On streaming services, heartbeats (keep alive objects) are streamed when no information is sent during a time period.
* To avoid high data rates on streaming services, the user can provide an 'interval' parameter to reduce the amount of traffic (mobile environments).

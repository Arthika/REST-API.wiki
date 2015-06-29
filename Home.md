Welcome to Arthika's API-REST wiki!
### API-REST Overview:

[1. Prices, streaming mode](https://github.com/Arthika/API-REST/wiki/1:-Prices,-streaming-mode)  
Done (**getPrice**: Configurable price depth, Top Of Book, Full Book Aggregated, Full Desagregated Book)    
[2. Prices, Polling mode](https://github.com/Arthika/API-REST/wiki/2:-Prices,-polling-mode)  
Under development  
[3. Order management](https://github.com/Arthika/API-REST/wiki/3:-Order-management)  
Done (**setOrder**)  
Under development: replaceOrder, cancelOrder  
[4. Order status streaming](https://github.com/Arthika/API-REST/wiki/4:-Order-Status-(Streaming))  
Done (**getOrder**)   
[5. Position and accounting status streaming](https://github.com/Arthika/API-REST/wiki/5:-Position-and-accounting-status-Streaming)  
Under development  

### General API considerations
* This API is a group of web services that can be called according to the REST architecture by using JSON objects for requests and replies.
* All services can be divided in two groups: "Streaming services" and "Non-streaming (polling) services".
* All services are provided as a RESTful HTTP "POST" web services.
* The streaming services adheres to the chunked transfer encoding data transfer mechanism of HTTP 1.1.
* All requests (streaming/non-streaming) are individually authenticated.
* Low latency mechanism is provided to increase order execution probability and prevent unexpected results.
* On streaming services, heartbeats (keep alive objects) are streamed when no information is sent during a time period.
* A maximum number of streaming connections are allowed depending on specific customization.
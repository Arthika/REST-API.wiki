## General Information:
* Order services allow a trading strategy to send buy or sell orders, modify (replace) or cancel them or check the status of any order.
* Any order can be accepted (before generating a 'trade') or refused by many reasons (not enough margin, invalid trading interface or security, ...) After an order is accepted, it will remain in a 'pending order' state, till it will be executed.
* Once an order is accepted, it can be modified or cancelled by the trading strategy.
* The result of executing an order is a 'trade'. Any trade object has much more properties than the original order sent by the strategy. 
 
## Examples  

*  Sending a 100,000 EUR-USD 'ask' order of type market, using a given venue connection and Prime Broker:  
```javascript
$ curl -i --data '{"setOrder":{"user":"fedenice","password":"fedenice","customer":11,"order":[{"security":"EUR_USD","interface":"Baxter_CNX","quantity":100000,"side":"ask","type":"market"}]}}' http://certification.arthikatrading.com:81/fcgi-bin/IHFTRestAPI/setOrder --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Thu, 02 Jul 2015 07:47:30 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"setOrderResponse":{"order":{"security":"EUR_USD","interface":"Baxter_CNX","quantity":"100000","side":"ask","type":"market","tempid":"1"},"timestamp":"1435823250.578115"}}
```

*  Sending a 100,000 EUR-USD 'bid' order of type market, using a given venue connection and Prime Broker:
```javascript
$ curl -i --data '{"setOrder":{"user":"fedenice","password":"fedenice","customer":11,"order":[{"security":"EUR_USD","interface":"Baxter_CNX","quantity":100000,"side":"bid","type":"market"}]}}' http://certification.arthikatrading.com:81/fcgi-bin/IHFTRestAPI/setOrder --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Thu, 02 Jul 2015 15:23:19 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"setOrderResponse":{"order":{"security":"EUR_USD","interface":"Baxter_CNX","quantity":"100000","side":"bid","type":"market","tempid":"2"},"timestamp":"1435850599.775699"}}
```

## Reference
###Input: setOrder | replaceOrder | cancelOrder
setOrder, replaceOrder and cancelOrder take the following input parameters:
* **user**: 		*Required*.	Trader login name assigned by the backend administrator.
* **password**: 	*Required*.	SHA256 digest of the trader password.
* **customer**: 	*Required*.	Customer code (an integer) assigned by Arthika Trading Solutions.
* **interface**: 	*Optional*.	List of trading interfaces order changes will be streamed.	
* **order**:            *Required*. List of orders to be created (one or more orders). Each order will have following fields:
    * security: 	Required.	Security/instrument to be applied for this order.
    * interface: 	Optional.	Trading interface where order will be routed through. Default value: 	Trading interface with the top-of-book price (best price).
    * quantity: 	Required.	Number of security items to be bought/sell.
    * side: 		Required.	"buy" or "sell".
    * type: 		Required.	"market" or "limit".
    * price: 		Optional.	Can be set only with "limit" orders. Defines the price to be reached before executing the order. If price is not reached, order will remain "pending" till expiration time will be reached. Default value: 	Trading interface with the top-of-book price (best price).
    * expiration: 	Optional.	Can be set only with "limit" orders. Defines the maximum time in seconds that order can exist as 'pending'. When expiration time is reached, order is self-destroyed. Default value: 	Trading interface with the top-of-book price (best price).
    * reserved: 	Optional.	Private string defined by the user for custom usage.

### Output: setOrderResponse
  * result: 		If positive: Number of created orders. Zero should never be returned.
			If negative: Error code.

  * resultString: 	String with the result message of the operation.

  * order: 		List of created orders with following fields:
      * security: 	Security/instrument applied for the order.
      * interface: 	Trading interface where order will be routed through.
      * quantity: 	Number of security items to be bought/sell.
      * side: 		"buy" or "sell".
      * type: 		"market" or "limit".
      * price: 		Only present on "limit" orders.
	Defines the price to be reached before executing the order.
	If price is not reached, order will remain "pending" till expiration time will be reached.
      * expiration: 	Only present on "limit" orders. Defines the maximum time that order can exist as 'pending'. It is defined in seconds. When expiration time is reached, order is self-destructed.
      * reserved: 	Private string defined by the user for custom usage.
      * id: 		Temporary order ID assigned by Arthika server.
### Example
```
curl -i --data '{"setOrder":
                  {"user":"login_name",
                   "password":"2c70e12b7a0646f92279f427c7b38e7334d8e5389cff167a1dc30e73f826b683",
                   "customer":1,
                   "order":[
                        {"security":"EUR_USD",
                         "interface":"TI1",
                         "quantity":100000,
                         "side":"buy",
                         "type":"limit",
                         "price":1.11475,
                         "expiration":0.0300000,
                         "reserved":"test"}]
                }' https://api.arthikatrading.com/poll/setOrder --header 'Content-Type: application/json'
curl -i --data '{"replaceOrder":
                  {"user":"login_name",
                   "password":"2c70e12b7a0646f92279f427c7b38e7334d8e5389cff167a1dc30e73f826b683",
                   "customer":1,
                   "order":[
                        {"orderid":"TRD_20150519113012865_1024",
                         "quantity":200000,
                         "price":1.11475,
                         "expiration":0.0300000}]
                }' https://api.arthikatrading.com/poll/replaceOrder --header 'Content-Type: application/json'
curl -i --data '{"cancelOrder":
                  {"user":"login_name",
                   "password":"2c70e12b7a0646f92279f427c7b38e7334d8e5389cff167a1dc30e73f826b683",
                   "customer":1,
                   "orderid":["TRD_20150519113012865_1024","TRD_20150519113012866_1024"]
                }' https://api.arthikatrading.com/poll/cancelOrder --header 'Content-Type: application/json'
{"setOrderResponse":{
   "result":1,
   "resultString":"OK",
   "order":[
      {"security":"EUR_USD",
       "interface":"TI1",
       "quantity":100000,
       "side":"buy",
       "type":"limit",
       "price":1.11475,
       "expiration":0.030000,
       "reserved":"test",
       "orderid","TRD_20150519113012865_1024"}]
}}
{"replaceOrderResponse":{
   "result":1,
   "resultString":"OK",
   "order":[
      {"security":"EUR_USD",
       "interface":"TI1",
       "quantity":200000,
       "side":"buy",
       "type":"limit",
       "price":1.11475,
       "expiration":0.030000,
       "reserved":"test",
       "orderid","TRD_20150519113012866_1024"}]
}}
{"cancelOrderResponse":{
   "result":1,
   "resultString":"OK",
}}
```
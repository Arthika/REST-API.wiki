### General Information:
* Order services allow a trading strategy to send buy or sell orders, modidy (replace) or cancel them or check the status of any order.
* Any order can be accepted (before generating a 'trade') or refused by many reasons (not enough margin, invalid trading interface or security, ...) After an order is accepted, it will remain in a 'pending order' state, till it will be executed.
* Once an order is accepted, it can be modified or cancelled by the trading strategy.
* The result of executing an order is a 'trade'. Any trade object has much more properties than the original order sent by the strategy.

###Input: setOrder | replaceOrderResponse | cancelOrderResponse
getOrder takes the following input parameters:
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

### Output: setOrderResponse | replaceOrderResponse | cancelOrderResponse
resultString: order:
• security:
• interface:
• quantity:
• side:
• type:
• price:
• expiration:
• reserved:
• id:
Response object.
If positive: Number of created orders. Zero should never be returned. If negative: Error code.
String with the result message of the operation. List of created orders with following fields:
Security/instrument applied for the order.
Trading interface where order will be routed through.
Number of security items to be bought/sell.
"buy" or "sell".
"market" or "limit".
Only present on "limit" orders.
Defines the price to be reached before executing the order.
If price is not reached, order will remain "pending" till expiration time will be reached. Only present on "limit" orders.
Defines the maximum time that order can exist as 'pending'. It is defined in seconds. When expiration time is reached, order is auto-destroyed.
Private string defined by the user for custom usage.
Temporary order ID assigned by Arthika server.

###Output Example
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
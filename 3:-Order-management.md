### General Information:
* Order services allow a trading strategy to send buy or sell orders, modidy (replace) or cancel them or check the status of any order.
* Any order can be accepted (before generating a 'trade') or refused by many reasons (not enough margin, invalid trading interface or security, ...) After an order is accepted, it will remain in a 'pending order' state, till it will be executed.
* Once an order is accepted, it can be modified or cancelled by the trading strategy.
* The result of executing an order is a 'trade'. Any trade object has much more properties than the original order sent by the strategy.

###CURL Example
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
```


###Input: getOrder
getOrder takes the following input parameters:
* **user**: 		*Required*.	Trader login name assigned by the backend administrator.
* **password**: 	*Required*.	SHA256 digest of the trader password.
* **customer**: 	*Required*.	Customer code (an integer) assigned by Arthika Trading Solutions.
* **interface**: 	*Optional*.	List of trading interfaces order changes will be streamed.	
* **order**:            *Required*. List of orders to be created (one or more orders). Each order will have following fields:
  * 
### Output: getOrderResponse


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
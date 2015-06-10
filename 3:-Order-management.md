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
getOrderResponse objects are continuously streamed. They may consist of a list of order changes or a heartbeat, both  followed by a timestamp.

**order**: Object that includes a list of orders with the following fields:
	
* security:	Instrument name.
* interface:	Trading intarface name where price has been reported.
* price:		Price or "level" of the instrument.
* pips:		Number of decimals that defines the "pips" of the price.
* liquidity:	Total depth for this level.
* side:		"ask" or "bid".
* quotes:	Only available with FDB granularity. Number of orders/quotes detected at this level.
* providers:	Only available with FDB granularity. List with liquidity provider names associated to each quote.
* depth:	Only available with FDB granularity. Liquidity/depth associated to eacg quote.

**heartbeat**: 	Keep alive object which is sent when there is no change in orders during 500ms. It includes a list of all trading interfaces associated to the streaming with following fields:

* interface:	Trading interface from which price is being reported.

**timestamp**:		Epoch time of the orders or heartbeat. Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.

###Output Example
```
{"getOrderResponse":{
   "order":[ ... ],
   "timestamp":"1430489371.836482"}}
{"getOrderResponse":{
   "heartbeat":[{"interface":"TI1"},{"interface":"TI2"}]
   "timestamp":"1430489367.384523"}}

... more JSON objects ...
```
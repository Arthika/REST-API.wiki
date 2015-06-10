### General Information:
* This streaming order service provides a constant flow of events when there is a change in the status of an order or a trade.
* Trading strategies should open a single stream to receive all order events from different trading interfaces.
* Minimum latency is provided by this service to increase execution probability of a cancel or modification on an order.
* Heartbeat JSON object are sent each 50ms when there is no status change on any order/trade in any opened trading interface.
* Typically a trading strategy will send new orders when a price change is detected, but also when an order is executed and more margin is available for trading.
* Typically a trading strategy will cancel a 'pending order' on a price change if order would be 'unexecutable' because of a far price.
* Cancelling pending orders will give more margin for trading.

###CURL Example
```
curl -i --data '{"getOrder":
{"user":"login_name",
 "password":"2c70e12b7a0646f92279f427c7b38e7334d8e5389cff167a1dc30e73f826b683",
 "customer":1,
 "interface":["TI1","TI2"]}
    }' https://api.arthikatrading.com/stream/getOrder --header 'Content-Type: application/json'
```


###Input: getOrder
getOrder takes the following input parameters:
* **user**: 		*Required*.	Trader login name assigned by the backend administrator.
* **password**: 	*Required*.	SHA256 digest of the trader password.
* **customer**: 	*Required*.	Customer code (an integer) assigned by Arthika Trading Solutions.
* **interface**: 	*Optional*.	List of trading interfaces order changes will be streamed.	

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
## General Information:
* This streaming order service provides a constant flow of events when there is a change in the status of an order or a trade.
* Trading strategies should open a single stream to receive all order events from different trading interfaces.
* Minimum latency is provided by this service to increase execution probability of a cancel or modification on an order.
* Heartbeat JSON object are sent each 50ms when there is no status change on any order/trade in any opened trading interface.
* Typically a trading strategy will send new orders when a price change is detected, but also when an order is executed and more margin is available for trading.
* Typically a trading strategy will cancel a 'pending order' on a price change if order would be 'unexecutable' because of a far price.
* Cancelling pending orders will give more margin for trading.

## Examples  
### Order Streaming request
```javascript
$ curl -i --data '{"getOrder":{"user":"fedenice","password":"fedenice","customer":11}}' http://certification.arthikatrading.com:81/fcgi-bin/IHFTRestAPI/getOrder --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Wed, 01 Jul 2015 16:36:40 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getOrderResponse":{"timestamp":"1435768600.736587"}}
```
### Order Streaming request
```javascript
$ curl -i --data '{"getOrder":{"user":"fedenice","password":"fedenice","customer":11}}' http://certification.arthikatrading.com:81/fcgi-bin/IHFTRestAPI/getOrder --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Thu, 02 Jul 2015 07:13:43 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getOrderResponse":{"order":{"tempid":"2","orderid":"TRD_20150701231612203_0128","fixid":"TRD_20150701231612203_0128","account":"Baxter","interface":"Baxter_CNX","security":"EUR_USD","pips":"5","quantity":"100000","side":"ask","type":"market","finishedprice":"1.104590","finishedquantity":"100000","commcurrency":"USD","commission":"10.000000","priceatstart":"1.104590","userparam":"0","status":"executed"},"timestamp":"1435821223.136320"}}
```
### Order Streaming request (Empty)
```bash
$ curl -i --data '{"getOrder":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getOrder --header 'Content-Type: application/json'

HTTP/1.1 200 OK
Date: Thu, 02 Jul 2015 07:44:58 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getOrderResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"]},"timestamp":"1435823099.728167"}}
{"getOrderResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"]},"timestamp":"1435823100.728961"}}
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
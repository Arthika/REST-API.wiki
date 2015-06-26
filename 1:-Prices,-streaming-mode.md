## General Information:
* This pricing/rates service provides a constant flow of ticks when there is a change in the price of selected securities.
* Trading strategies should open a single stream to receive all ticks from different trading interfaces.
* Minimum latency is provided by this service to increase execution probability and minimize tick-to-trade time.
* Heartbeat JSON object are sent each 50ms when there is no price change on any opened trading interface.
* Maximum granularity depends on the 'maximum subscription mode' configured on each trading interface.
If a trading interface is configured in 'top of book' subscription mode, received ticks in the streaming will have a 'top of book' granularity.
* Tipically a trading strategy will send new orders when a price change is detected.  

## Examples  
### Top of Book (TOB) Streaming request
```bash
curl -i --data '{"getPrice":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer.cgi/getPrice --header 'Content-Type: application/json'
```
### Full Book Aggregated (FBA) Streaming request:
```bash
curl -i --data '{"getPrice":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD"],"interface":"Baxter_CNX","granularity":"FBA","levels":3}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer.cgi/getPrice --header 'Content-Type: application/json'
```

## Reference:
###Input: GetPrice
GetPrice takes the following input parameters:
* **user**: 	Required.	Trader login name assigned by the backend administrator.
* **password**: 	Required.	SHA256 digest of the trader password.
* **customer**: 	Required:	Customer code (an integer) assigned by Arthika Trading Solutions.
 	 	Non-required:	At some broker customizations this parameter is internally set by the server.
* **security**: 	Required.	List of securities/instruments whose prices will be streamed.
* **interface**: 	Optional.	List of trading interfaces whose prices will be streamed.	
 	 	Default value: 	All enabled trading interfaces	
* **granularity**: 	Optional.	Aggregation level while streaming: "tob" (top of book) "fab" (full aggregated book) "fdb" (disaggregated)
   * When TOB granularity is set, single level ASK and BID level are streamed.
   * When FAB granularity is set, ASK price levels and BID price levels are streamed on any price/liquidity change for selected levels.
   * When FDB granularity is set, ASK price levels and BID price levels are streamed on any price/liquidity change for selected levels OR on any provider/depth change on any affected quote.
   * Default value: 	"TOB"	
* **levels**: 	Optional.	Number of prices levels to be streamed for ASK and BID rates when a full book granularity is set.	
 	 	Default value: 	3

### Output: GetPriceResponse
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
{"getPriceResponse":{
   "tick":[
      {"security":"EUR_USD","interface":"TI1","price":"1.11529","pips":"4","liquidity":"800000","side":"ask"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11530","pips":"4","liquidity":"1000000","side":"ask"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11525","pips":"4","liquidity":"500000","side":"bid"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11524","pips":"4","liquidity":"1500000","side":"bid"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55183","pips":"4","liquidity":"3000000","side":"ask"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55182","pips":"4","liquidity":"1500000","side":"ask"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55177","pips":"4","liquidity":"1000000","side":"bid"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55176","pips":"4","liquidity":"200000","side":"bid"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11527","pips":"4","liquidity":"800000","side":"ask"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11528","pips":"4","liquidity":"1000000","side":"ask"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11523","pips":"4","liquidity":"1500000","side":"bid"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11522","pips":"4","liquidity":"2000000","side":"bid"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55184","pips":"4","liquidity":"500000","side":"ask"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55183","pips":"4","liquidity":"1000000","side":"ask"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55177","pips":"4","liquidity":"1500000","side":"bid"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55177","pips":"4","liquidity":"250000","side":"bid"}],
   "timestamp":"1430489317.357843"}}
{"getPriceResponse":{
   "heartbeat":[
      {"security":"EUR_USD","interface":"TI1"},
      {"security":"GBP_USD","interface":"TI1"},
      {"security":"EUR_USD","interface":"TI2"},
      {"security":"GBP_USD","interface":"TI2"}]
   "timestamp":"1430489367.384523"}}
{"getPriceResponse":{
   "tick":[
      ... ],
   "timestamp":"1430489371.836482"}}
... more JSON objects ...

{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712010","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"11000000","side":"BID"}],"timestamp":"1435317972.144547"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712010","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"11000000","side":"BID"}],"timestamp":"1435317972.145519"}}
{"getPriceResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"},"timestamp":"1435317973.146112"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712000","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"12000000","side":"BID"}],"timestamp":"1435317973.146915"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712000","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"12000000","side":"BID"}],"timestamp":"1435317973.147625"}}
```
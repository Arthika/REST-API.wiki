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
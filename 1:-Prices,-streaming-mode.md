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
$ curl -i --data '{"getPrice":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getPrice --header 'Content-Type: application/json'

Date: Wed, 01 Jul 2015 16:04:25 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.709810","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.709740","pips":"5","liquidity":"500000","side":"bid"}],"timestamp":"1435766666.325391"}}
{"getPriceResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"},"timestamp":"1435766667.326753"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.709830","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.709760","pips":"5","liquidity":"10000000","side":"bid"}],"timestamp":"1435766667.828558"}}
```
### Full Book Aggregated (FBA) Streaming request:
```bash
$ curl -i --data '{"getPrice":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD"],"interface":"Baxter_CNX","granularity":"FBA","levels":3}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getPrice --header 'Content-Type: application/json'

HTTP/1.1 200 OK
Date: Wed, 01 Jul 2015 16:08:26 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPriceResponse":{"tick":[{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107730","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107750","pips":"5","liquidity":"11000000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107760","pips":"5","liquidity":"2000000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107680","pips":"5","liquidity":"1000000","side":"bid"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107670","pips":"5","liquidity":"1000000","side":"bid"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107650","pips":"5","liquidity":"10000000","side":"bid"}],"timestamp":"1435766907.407126"}}
{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","interface":"Baxter_CNX"},"timestamp":"1435766908.408251"}}
{"getPriceResponse":{"tick":[{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107670","pips":"5","liquidity":"4000000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107680","pips":"5","liquidity":"11000000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107740","pips":"5","liquidity":"1500000","side":"ask"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107570","pips":"5","liquidity":"11000000","side":"bid"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107550","pips":"5","liquidity":"3000000","side":"bid"},{"security":"EUR_USD","interface":"Baxter_CNX","price":"1.107520","pips":"5","liquidity":"2500000","side":"bid"}],"timestamp":"1435766908.409753"}}
```

```bash
$ curl -i --data '{"getPrice":{"user":"fedenice","password":"fedenice","customer":11,"security":["EUR_USD"],"interface":"Baxter_CNX","granularity":"FBA","levels":3}}' http://certification.arthikatrading.com:81/cgi-bin/IHFTRestStreamer.cgi/getPrice --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Mon, 29 Jun 2015 12:51:28 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","interface":"Baxter_CNX"},"timestamp":"1435582289.578496"}}
{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","interface":"Baxter_CNX"},"timestamp":"1435582290.579494"}}
{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","interface":"Baxter_CNX"},"timestamp":"1435582291.580257"}}
{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","interface":"Baxter_CNX"},"timestamp":"1435582292.580974"}}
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
GetPriceResponse objects are continuously streamed. They can be of 'tick' or 'heartbeat' type and will always include a timestamp.

* **tick:** Price tick object that includes a list of prices with following fields:
  * **security:** Instrument name.
  * **interface:**  Trading intarface name where price has been reported.
  * **price:** Price or "level" of the instrument.
  * **pips:** Number of decimals that defines the "pips" of the price
  * **liquidity:** Total depth for this level.
  * **side:** "ask" or "bid".
  * **quotes :** Number of orders/quotes detected at this level. Only available with FDB granularity.
  * **providers:** List with liquidity provider names associated to each quote. Only available with FDB granularity.
  * **depth :** Liquidity/depth associated to each quote. Only available with FDB granularity.

* **heartbeat**: Keep alive object which is sent when there is no change in pricing during 50ms.
It includes a list with all securities associated to the streaming with following fields:

  * **security**: Instrument name.
  * **interface**: Trading intarface name where price is being reported.

* **timestamp**: Epoch time of the tick or heartbeat. Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.

###Output Example
```javascript
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712010","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"11000000","side":"BID"}],"timestamp":"1435317972.144547"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712010","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"11000000","side":"BID"}],"timestamp":"1435317972.145519"}}
{"getPriceResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"],"interface":"Baxter_CNX"},"timestamp":"1435317973.146112"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712000","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"12000000","side":"BID"}],"timestamp":"1435317973.146915"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.712000","pips":"5","liquidity":"1000000","side":"ASK"},{"security":"EUR_GBP","interface":"Baxter_CNX","price":"0.711920","pips":"5","liquidity":"12000000","side":"BID"}],"timestamp":"1435317973.147625"}}
```
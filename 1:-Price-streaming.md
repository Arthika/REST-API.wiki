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
```javascript
$ curl -i --data '{"getPrice":{"user":"demo","token":"2CED987C005B12A7C45EE8009EC2797B1C8DACFF","security":["EUR_USD","EUR_GBP"],"tinterface":"Baxter_CNX"}}' http://demo.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getPrice --header 'Content-Type: application/json'

Date: Wed, 01 Jul 2015 16:04:25 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPriceResponse":{"tick":[{"security":"EUR_GBP","tinterface":"Baxter_CNX","price":"0.709810","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_GBP","tinterface":"Baxter_CNX","price":"0.709740","pips":"5","liquidity":"500000","side":"bid"}],"timestamp":"1435766666.325391"}}
{"getPriceResponse":{"heartbeat":{"security":["EUR_USD","EUR_GBP"],"tinterface":"Baxter_CNX"},"timestamp":"1435766667.326753"}}
{"getPriceResponse":{"tick":[{"security":"EUR_GBP","tinterface":"Baxter_CNX","price":"0.709830","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_GBP","tinterface":"Baxter_CNX","price":"0.709760","pips":"5","liquidity":"10000000","side":"bid"}],"timestamp":"1435766667.828558"}}
```
### Full Aggregated Book (FAB) Streaming request:
```javascript
$ curl -i --data '{"getPrice":{"user":"demo","token":"2CED987C005B12A7C45EE8009EC2797B1C8DACFF","security":["EUR_USD"],"tinterface":"Baxter_CNX","granularity":"FAB","levels":3}}' http://demo.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getPrice --header 'Content-Type: application/json'

HTTP/1.1 200 OK
Date: Wed, 01 Jul 2015 16:08:26 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPriceResponse":{"tick":[{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107730","pips":"5","liquidity":"1000000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107750","pips":"5","liquidity":"11000000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107760","pips":"5","liquidity":"2000000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107680","pips":"5","liquidity":"1000000","side":"bid"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107670","pips":"5","liquidity":"1000000","side":"bid"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107650","pips":"5","liquidity":"10000000","side":"bid"}],"timestamp":"1435766907.407126"}}
{"getPriceResponse":{"heartbeat":{"security":"EUR_USD","tinterface":"Baxter_CNX"},"timestamp":"1435766908.408251"}}
{"getPriceResponse":{"tick":[{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107670","pips":"5","liquidity":"4000000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107680","pips":"5","liquidity":"11000000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107740","pips":"5","liquidity":"1500000","side":"ask"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107570","pips":"5","liquidity":"11000000","side":"bid"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107550","pips":"5","liquidity":"3000000","side":"bid"},{"security":"EUR_USD","tinterface":"Baxter_CNX","price":"1.107520","pips":"5","liquidity":"2500000","side":"bid"}],"timestamp":"1435766908.409753"}}
```
## Reference:
###Input: GetPrice
GetPrice takes the following input parameters:
* **user**: 		Required.	Strategy login assigned by the backend administrator.
* **token**: 		Required.	SHA1 digest of a challenge+password (please refer to authentication procedure).
* **security**: 	Required.	List of securities/instruments whose prices will be streamed.
* **tinterface**:	Optional.	List of trading interfaces whose prices will be streamed.	
 	 	Default value: 	All enabled trading interfaces	
* **granularity**: 	Optional.	Aggregation level while streaming: "tob" (top of book) "fab" (full aggregated book) "fdb" (disaggregated)
   * When TOB granularity is set, single level ASK and BID level are streamed.
   * When FAB granularity is set, ASK price levels and BID price levels are streamed on any price/liquidity change for selected levels.
   * Default value: 	"TOB" (top-of-book)	
* **levels**: 		Optional.	Number of prices levels to be streamed for ASK and BID rates when a full book granularity is set.
 	 	Default value: 	3
* **interval**: 	Optional.	Inter-message time interval (in milliseconds). When defined streamed prices are sent at a given rate to prevent high throughputs and overkilling a mobile data plan.
 	 	Default value: 	Prices are streamed in real-time (no interval is defined)

### Output: GetPriceResponse
GetPriceResponse objects are continuously streamed. They can be of 'tick' or 'heartbeat' type and will always include a timestamp.

* **tick:** Price tick object that includes a list of prices with following fields:
  * **security:** 	Instrument name.
  * **tinterface:**  	Trading intarface name where price has been reported.
  * **price:** 		Price or "level" of the instrument.
  * **pips:** 		Number of decimals that defines the "pips" of the price
  * **liquidity:** 	Total depth for this level.
  * **side:** 		"ask" or "bid".

* **heartbeat**: Keep alive object which is sent when there is no change in pricing during 1000ms.
It includes a list with all securities associated to the streaming with following fields:

  * **security**: 	List of instrument names.
  * **tinterface**: 	List of trading intarface names where prices are being reported.

* **timestamp**: Epoch time of the tick or heartbeat. Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.


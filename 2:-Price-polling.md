## General Information:
* This pricing/rates service provides the same information as the 'streaming' service but on request (a 'poll')
* It is recommended the streaming pricing/rates service rather than this to obtain a low tick-to-trade latency.
* Maximum granularity depends on the 'maximum subscription mode' configured on each trading interface.
* If a trading interface is configured in 'top of book' subscription mode, received ticks in the streaming will have a 'top of book' granularity.
* Typically a trading strategy will send new orders when a price change is detected.
* This service only provides up-to-date prices/rates. To request historical ticks please refer to 'getHistoricalPrice' service.  

## Examples   
### Coming soon  
```bash
$ 
```
###Input: GetPrice
GetPrice takes the following input parameters:
* **user**: 	Required.	Trader login name assigned by the backend administrator.
* **password**: 	Required.	SHA256 digest of the trader password.
* **customer**: 	Required:	Customer code (an integer) assigned by Arthika Trading Solutions.
 	 		Non-required:	At some broker customizations this parameter is internally set by the server.
* **security**: 	Required.	List of securities/instruments whose prices will be streamed.
* **interface**: 	Optional.	List of trading interfaces whose prices will be streamed.	
 	 	Default value: 	All enabled trading interfaces	
* **begin**: 		Optional.	Beggining epoch time to applied while obtaining historic prices.
* **end**: 		Optional.	Ending epoch time to applied while obtaining historic prices.
Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.
Default value: 	Current epoch time (now)

* **granularity**: 	Optional.	Aggregation level while streaming: "tob" (top of book) "fab" (full aggregated book) "fdb" (disaggregated)

When TOB granularity is set, a single level ASK and BID level are streamed.
 	 	When FAB granularity is set, ASK price levels and BID price levels are streamed on any price/liquidity change for selected levels.
 	 	When FDB granularity is set, ASK price levels and BID price levels are streamed on any price/liquidity change for selected levels OR on any provider/depth change on any affected quote.
 	 	Default value: 	"tob"	
* **levels**: 	Optional.	Number of prices levels to be streamed for ASK and BID rates when a full book granularity is set.	
 	 	Default value: 	3

### Output: **GetPriceResponse**: Response object.

* **result**: 		If positive: Number of returned ticks. Zero represents a successful execution without data to be returned.
			If negative: Error code.

* **resultString**: 	String with the result message of the operation.

* **tick**: 		List of price tick objects with following fields:	
  * security:	Instrument name.
  * interface:	Trading intarface name where price has been reported.
  * price:		Price or "level" of the instrument.
  * pips:		Number of decimals that defines the "pips" of the price.
  * liquidity:	Total depth for this level.
  * side:		"ask" or "bid".
  * quotes:	Only available with FDB granularity. Number of orders/quotes detected at this level.
  * providers:	Only available with FDB granularity. List with liquidity provider names associated to each quote.
  * depth:	Only available with FDB granularity. Liquidity/depth associated to each quote.
  * timestamp:	Epoch time. Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.

###Output Example
```
curl -i --data '{"getPrice":
	▪	{"user":"login_name",
 "password":"2c70e12b7a0646f92279f427c7b38e7334d8e5389cff167a1dc30e73f826b683",
 "customer":1,
 "security":["EUR_USD","GBP_USD"],
 "interface":["TI1","TI2"],
 "begin":"1430489317.357000",
 "end":"1430489317.357999",
 "granularity":"FBA",
 "levels":2}
    }' https://api.arthikatrading.com/poll/getPrice --header 'Content-Type: application/json'

{"getPriceResponse":{
   "result":16,
   "resultString":"OK",
   "tick":[
      {"security":"EUR_USD","interface":"TI1","price":"1.11529","pips":"4","liquidity":"800000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11530","pips":"4","liquidity":"1000000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11525","pips":"4","liquidity":"500000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI1","price":"1.11524","pips":"4","liquidity":"1500000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55183","pips":"4","liquidity":"3000000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55182","pips":"4","liquidity":"1500000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55177","pips":"4","liquidity":"1000000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI1","price":"1.55176","pips":"4","liquidity":"200000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11527","pips":"4","liquidity":"800000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11528","pips":"4","liquidity":"1000000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11523","pips":"4","liquidity":"1500000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"EUR_USD","interface":"TI2","price":"1.11522","pips":"4","liquidity":"2000000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55184","pips":"4","liquidity":"500000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55183","pips":"4","liquidity":"1000000","side":"ask",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55177","pips":"4","liquidity":"1500000","side":"bid",
       "timestamp":"1430489317.357843"},
      {"security":"GBP_USD","interface":"TI2","price":"1.55177","pips":"4","liquidity":"250000","side":"bid",
       "timestamp":"1430489317.357843"}]
}}
```
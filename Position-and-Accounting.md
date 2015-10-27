### General Information

* This streaming accounting service provides a constant flow of events when there is a change in the accounting status of selected accounts.
* Trading strategies should open a single stream to receive all accounting changes/events from different accounts.
* Minimum latency is provided by this service to increase execution probability of a cancel or modification request on an order.
* Heartbeat JSON object are sent each 50ms when there is no accounting change in any account.
* Typically a trading strategy will send new orders when a price change is detected, an order is executed, or an accounting event indicates that there is more margin available for trading.
* Typically a trading strategy will cancel a 'pending order' if accounting events indicate that a margin call could be generated.
* Margin call events are signaled through this service when there is no margin for trading on any of the accounts, or if a trading strategy has a specific limit (margin) for trading.
* Any opened position by a trading strategy can be a 'cash' position or a 'swap' position. Please refer to Arthika trading documentation.

## Examples
```javascript
$ curl -i --data '{"getPosition":{"user":"demo","token":"FD4EAB8DF82691E8942F1A0C314FD48F6563B994"}}' http://demo.arthikatrading.com:81/cgi-bin/IHFTRestStreamer/getPosition --header 'Content-Type: application/json'
HTTP/1.1 200 OK
Date: Thu, 02 Jul 2015 15:16:05 GMT
Server: Apache/2.4.7 (Ubuntu)
Transfer-Encoding: chunked
Content-Type: application/json;charset=iso-8859-1

{"getPositionResponse":{"heartbeat":{"asset":"ALL","security":"ALL","account":"ALL"},"timestamp":"1435850166.201552"}}
{"getPositionResponse":{"heartbeat":{"asset":"ALL","security":"ALL","account":"ALL"},"timestamp":"1435850167.202402"}}
```

### Input parameters: getPosition

* **user**: 	*Required.*	Strategy login assigned by the backend administrator.
* **token**:    *Required.*	SHA1 digest of the challenge + strategy password (please refer to authentication procedure)
* **asset**: 	*Optional.*	List of assets where detected accounting changes/events will be streamed. When non defined all assets will be used.
* **security**: *Optional.*	List of securities where detected accounting changes/events will be streamed. When non defined all securities will be used.
* **account**: 	*Optional.*	List of accounts where detected accounting changes/events will be streamed. When non defined all accounts will be used.
* **interval**:         *Optional*.     Inter-message time interval (in milliseconds). When defined streamed positions are sent at a given rate to prevent high throughputs and overkilling a mobile data plan. Default value: Positions are streamed in real-time (no interval is defined) when any change on a position is detected.

### Output parameters: getPositionResponse
*getPositionResponse* is continuously streamed. It can include a list of accounting changes/event or heartbeats. It also includes a timestamp.

* **assetposition**: 	Object that includes a list of open 'cash' positions with following fields:	
    * **account**:	Account name of the prime broker account where position is opened.
    * **asset**:	Name of the asset with the opened 'cash' position.
    * **exposure**:	Total amount of the opened position (in 'asset' units).
    * **totalrisk**:    Total position amount considering the asset exposure and all security positions based on this asset (see 'securityposition' object).

* **securityposition**: Object that includes a list 'swap' positions with following fields:	
    * **account**:	Account name of the prime broker account where position is opened. A special '<AGGREGATED>' account will be provided with the sum of all account positions.
    * **security**:	Name of the security with the opened 'swap' position.
    * **exposure**:	Total amount of the opened position.
    * **side**:		Side of the position ("buy" or "sell").
    * **price**:	Closed price of the position.
    * **pips**:		Number of decimals that defines the "pips" of the price.

* **accounting**: Object that includes global accounting information. The currency of these fields depends on the denomination currency (usually USD):
    * **strategyPL**:	Equity of the strategy (that can be considered the 'strategy P&L').
    * **totalequity**:	Total equity from all user strategies (that can be considered the final 'user P&L').
    * **usedmargin**:	Equity used in open positions (considering all asset and security positions).
    * **freemargin**:	Equity available for trading (this equals to 'totalequity' minus 'usedmargin'). All strategies of the same user share the equity (and therefore the 'freemargin').

* **heartbeat**: 	Keep alive object which is sent when there is no change in orders during 1000ms.
It includes a list of all accounts associated to the streaming with following fields:

* **timestamp**:	Epoch time of the orders or heartbeat. Decimals define the number of micro-seconds. Integer part represents the seconds from "epoch" time.
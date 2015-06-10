### General Information
* This streaming accounting service provides a constant flow of events when there is a change in the accounting status of selected accounts.
* Trading strategies should open a single stream to receive all accounting changes/events from different accounts.
* Minimum latency is provided by this service to increase execution probability of a cancel or modification request on an order.
* Heartbeat JSON object are sent each 50ms when there is no accounting change in any account.
* Typically a trading strategy will send new orders when a price change is detected, an order is executed, or an accounting event indicates that there is more margin available for trading.
* Typically a trading strategy will cancel a 'pending order' if accounting events indicate that a margin call could be generated.
* Margin call events are signaled through this service when there is no margin for trading on any of the accounts, or if a trading strategy has a specific limit (margin) for trading.
* Any opened position by a trading strategy can be a 'cash' position or a 'swap' position. Please refer to Arthika trading documentation.

### Input function: ** *getOrder* **, parameters:

* user: 		Required.	Trader login name assigned by the backend administrator.
* password: 	Required.	SHA256 digest of the trader password.
* customer: 	Required.	Customer code (an integer) assigned by Arthika Trading Solutions.
* Non-required.	At some broker customizations this parameter is internally set by the server.
* account: 	Optional.	List of accounts where detected accounting changes/events will be streamed.	
* Default value: 	All enabled trading interfaces	

###Output:
getOrderResponse
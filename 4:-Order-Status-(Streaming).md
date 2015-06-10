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


###Input:
getOrder
###Output:
getOrderResponse
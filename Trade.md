## Orders and Trades

Orders and trades are similar concepts to identify a buy/sell operation that a trader performs in a market.    

An **order** is what a trader (or trading strategy) wants to do.
A **trade** is the result of executing an order in the market (a completed transaction)

An order can be identified by the following parameters:

 * **Security**: 	Security/instrument to be applied in the transaction.
 * **Trading interface**: 	Trading interface where order will be routed through.
 * **Quantity**: 	Number of security items to be bought/sell.
 * **Side**: 	"buy" or "sell".
 * **Type**: 	"market" or "limit". A market order will be sent to the market instantly (instantly executed). A limit order might be executed instantly or could remain as a 'pending order' till some condition would match.
 * **Time-in-force**:	When an order is received by the venue, its execution might take some time. This parameter defines some conditions to control the execution of an order. Tipical time-in-force type are: "day", "good till cancel", "inmediate or cancel" or "fill or kill".
 * **price**: 	Defines the target price desired by the trader in the final transaction.
 * **expiration**: 	With some special time-in-force 'limit' orders, this field defines the maximum time in seconds that order can exist as 'pending'. When expiration time is reached, order is usually self-destroyed.


#### Example

A trader sent the following order:   
    

The resulting trade (extracted from the blotter) was:    

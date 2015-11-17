## Leverage and Maximum total-risk

Leverage is a platform-parameter associated with a [PB account](https://github.com/Arthika/API-REST/wiki/PB-Account) that determines the maximum total-risk that a trader can reach.    

The maximum leverage parameter is agreed between the trader and the prime broker.    
Leverage allows a trader to open positions with a higher [total-risk](https://github.com/Arthika/API-REST/wiki/Total-Risk) than the equity deposited in the [account](https://github.com/Arthika/API-REST/wiki/PB-Account).    

#### Example

1. Suppose a defined leverage of 40
2. Suppose that current cash in the account is 100,000 USD (== 100K USD)
3. Suppose current EUR_USD market price is 1.11111
4. Suppose there is a cash open position (spot market) of 10,000 USD (== 10K USD)

If platform denomination currency is EUR, following calculations can be done:

**Maximum total-risk** that trader can reach in USD = 100K x 40 = 4.0M (USD)    
**Maximum total-risk** that trader can reach in EUR = 4.0M x (1 / 1.11111) = 3,600,003 (EUR) (about 3.6M EUR)    
    
**Available margin** (calculated in USD) =  4.0M - 10K = 3,990K (USD)    
**Available margin** (calculated in EUR) = (4.0M - 10K) x (1 / 1.11111) = 3,591,003 (EUR)    

This means that trader (the trading strategy) can send an order to buy USD with a maximum quantity of 3,990K or an order to buy EUR a maximum quantity of 3,590K, **but not both simoultaneously**.


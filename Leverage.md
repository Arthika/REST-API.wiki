## Leverage

Leverage is a platform-parameter associated with a [PB account](https://github.com/Arthika/API-REST/wiki/PB-Account).    

The maximum leverage parameter is agreed between the trader and the prime broker.    
Leverage allows a trader to open positions with a higher [total-risk](https://github.com/Arthika/API-REST/wiki/Total-Risk) than the equity deposited in the [account](https://github.com/Arthika/API-REST/wiki/PB-Account).    

#### Example 1

1. Suppose a defined leverage of 40
2. Suppose that current cash in the account is 100.000 USD
3. Suppose current EUR_USD market price is 1.10
4. Suppose there are an open position of 10.000 USD

If platform denomination currency is EUR, following calculations can be done:

Maximum **total-risk** (called 'available margin') = 100K x (1 / 1.11111) x 40 = 3.6M (EUR)    




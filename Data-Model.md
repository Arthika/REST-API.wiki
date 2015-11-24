## Platform Concepts

Arthika's Currency Trading Platform (called ACTP) allows any user operate in different trading markets  by using automated trading algorithms (trading strategies).

Before trading in these markets, all users should undertand following main concepts used by the Arthika's trading platform (ACTP):

[1. Prime broker account (PB Account)](https://github.com/Arthika/API-REST/wiki/PB-Account) : Account provided by a licensed brokerage where the trader deposits his funds (used for trading).    
[2. Venue](https://github.com/Arthika/API-REST/wiki/Venue) : Trading system where orders from traders are matched (executed) and, therefore, traders obtain their profits or their loses.    
[3. Trading interface (TI)](https://github.com/Arthika/API-REST/wiki/TI) : Communication channel (often called a FIX connection) between the venue and ACTP. Over these channels prices are sent from the venue to ACTP and orders are sent back from ACTP to the venue.    
[4. Strategy (AU or Accounting Unit)](https://github.com/Arthika/API-REST/wiki/AU) : Algorithm or program developed by a trader which receives prices from ACTP and send orders to the ACPT (ACPT will route these prices and orders between the venues to/from the strategy).    
[5. Equity pool (EP)](https://github.com/Arthika/REST-API/wiki/AU) : Set of strategies who shares equity and margin in order to operate in different markets.    
[6. Trading concepts](https://github.com/Arthika/API-REST/wiki/Trading-Concepts) : [Assets](https://github.com/Arthika/API-REST/wiki/Asset), [securities](https://github.com/Arthika/API-REST/wiki/Security), [book](https://github.com/Arthika/API-REST/wiki/Book), [trades](https://github.com/Arthika/API-REST/wiki/Trade), [orders](https://github.com/Arthika/API-REST/wiki/Trade), [positions](https://github.com/Arthika/API-REST/wiki/Positions)...    


## Data Model

Once previous trading concepts has been understood, the Arthika's data model is shown the following figure:

[[images/data_model_1.png]]

This data model will define a set of [equity pools](https://github.com/Arthika/REST-API/wiki/AU) (EPs) and [accounting units](https://github.com/Arthika/REST-API/wiki/AU) (AUs) which held all the system's accounting information.

Arthika's trading platorm is typically made of the following [equity pools](https://github.com/Arthika/REST-API/wiki/AU):

* One **UNASSIGNED equity pool** : When system helds non unasigned equity (equity not owned by any system's trader)
* Many **TRADING equity pools** : Where a system user can own one or more equity pools.

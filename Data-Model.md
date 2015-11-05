## Platform Concepts

Arthika's algorithm currency trading platform (called ACTP) allows any user user can operate in different trading markets (actually FX markets, but upcoming new markets on next releases) by using automated trading algorithms (strategies).

Before operating in these FX markets, any user should first undertand following main concepts used by the Arthika's trading platform (ACTP):

[1. Prime broker account (PB Account)](https://github.com/Arthika/API-REST/wiki/PB-Account) : Account provided by a licensed brokerage where the trader deposits his funds (used for trading).    
[2. Venue](https://github.com/Arthika/API-REST/wiki/Venue) : Trading system where orders from traders are matched (executed) and, therefore, traders obtain their profits or their loses.    
[3. Trading interface (TI)](https://github.com/Arthika/API-REST/wiki/TI) : Communication channel (often called a FIX connection) between the venue and ACTP. By these channels prices are sent from the venue to ACTP and orders are sent from ACTP to the venues.    
[4. Strategy (AU or Accounting Unit)](https://github.com/Arthika/API-REST/wiki/AU) : Algorithm or program developed by a trader which receives prices from ACTP and send orders to the ACPT (ACPT will route these prices and orders between the venues to/from the strategy).    
[5. Equity pool (EP)](https://github.com/Arthika/API-REST/wiki/EP) : Set of strategies who shares equity and margin in order to operate in different markets.    
[6. Trading concepts](https://github.com/Arthika/API-REST/wiki/Trading-Concepts) : [Assets](https://github.com/Arthika/API-REST/wiki/Asset), [securities](https://github.com/Arthika/API-REST/wiki/Security), [trades](https://github.com/Arthika/API-REST/wiki/Trade), [orders](https://github.com/Arthika/API-REST/wiki/Order), [positions](https://github.com/Arthika/API-REST/wiki/Positions)...    
    

## Data Model

Once previous trading concepts has been understood, the Arthika's data model is shown the following figure:
    
[[images/data_model_1.png]]    

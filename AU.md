## Accounting Units (AU) and Equity Pools (EP)

Arthika's trading platform holds all its accounting information into small units called 'accounting units' (AUs).
An 'equity pool' (EP) is defined as a group of accounting units.
Any accounting unit must be assigned to one equity pool.

An equity pool is typically formed by the following accounting units:

* **Wallet AU** : This accounting unit holds all the manual cash transfers executed from the backoffice. When a trader begins to trade, the starting cash will be present in this AU (which would be transferred from his bank account). This AU can not be used to open positions ([cash positions](https://github.com/Arthika/REST-API/wiki/Spot) when account is configured to operate in [spot markets](https://github.com/Arthika/REST-API/wiki/Spot) or [security positions](https://github.com/Arthika/REST-API/wiki/Single-Swap) when account is configured to operate in [swap markets](https://github.com/Arthika/REST-API/wiki/Single-Swap)).

* **Manual Trading AU** : This accounting unit 


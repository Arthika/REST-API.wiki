## Book and prices

A book is a data structure that mixes all received prices from different [trading interfaces](https://github.com/Arthika/REST-API/wiki/TI).

When a [trading interface](https://github.com/Arthika/REST-API/wiki/TI) is configured, platform's adminitrator defines a set a of [securities](https://github.com/Arthika/REST-API/wiki/Security) whose prices must be received.
Different [securities](https://github.com/Arthika/REST-API/wiki/Security) can be subscribed at different [trading interfaces](https://github.com/Arthika/REST-API/wiki/TI), and prices from all of them will be mixed in the book.

A security price, is typically a pair of rates between the **base** and the **term** [asset](https://github.com/Arthika/REST-API/wiki/Asset) of the security:

* **BID price** : Amount that a buyer is willing to pay for a particular security.
* **ASK price** : Amount that a seller wants for that security.

Ask price it is always a little higher than the bid price. The difference between the bid and ask prices is what is called the **'bid-ask spread'** and this difference represents a profit for the broker or specialist handling the transaction.

A [trading interface](https://github.com/Arthika/REST-API/wiki/TI) can be configured to receive only the best pair of rates (ASK/BID) for each security (this mode is called **'top-of-book'**), or different prices where trading is possible (this mode is called **'full-book'**).

The last parameter associated to each price (ASK or BID) is the **depth**, which represents tha maximum amount that can be traded in the base [asset](https://github.com/Arthika/REST-API/wiki/Asset) of the [security](https://github.com/Arthika/REST-API/wiki/Security).

#### Example

Security ASK price for EUR/USD security is 1.10326 and the BID price is 1.10322, then:

* If a **'100K BUY'** [order](https://github.com/Arthika/REST-API/wiki/Trade) is executed, then **+100.000 EUR**, and **-110.326 USD** will be settled.
* If a **'100K SELL'** [order](https://github.com/Arthika/REST-API/wiki/Trade) is executed, then **-100.000 EUR**, and **+110.322 USD** will be settled.

## GUI

Arthika's trading platorm shows current book prices from all configured [trading interfaces](https://github.com/Arthika/REST-API/wiki/TI):

[[images/gui_market_watch.png]]

This screens shows a full aggregated book where maximum **depth** is shown for each price pair (ASK/BID)

#### Programming

Arthika's trading platform API offers several [JSON services](https://github.com/Arthika/REST-API/wiki/Pricing) that can be used to retrieve all book prices.

To trade keys both keys have to be authorized to trade by their respective services. To make a trade offer pass the key you have and the key you want to the tradeKey function. If a matching trade offer exists the trade will complete, otherwise a trade offer will be created to potentially be filled at a later time. 

You can cancel a trade offer by creating another trade offer to override the previous one; only one trade offer can exists for a key at a time. Completing a trade offer returns a transaction with a logged KeysTraded event and cancels any related sales offer. 

### Solidity 
```js

    //one trade offer per key
    mapping(bytes32 => bytes32) public tradeOffers;

    event KeysTraded(bytes32 indexed _key1, bytes32 indexed _key2);

    function tradeKey(bytes32 have, bytes32 want)
        public
        ownsKey(have)
        canTrade(have)        
        canTrade(want)        
    {
       if (tradeOffers[want] == have) {
           
           KeysTraded(want, have);
           tradeOffers[want] = ""; //remove the tradeOffer

           //complete the trade
           keys[have].owner = keys[want].owner;
           keys[want].owner = msg.sender;

        } else {
            //create a trade offer & cancel sales offer
            cancelSalesOffer(have);
            tradeOffers[have] = want;
        }
    }

```
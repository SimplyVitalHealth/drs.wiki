Keys are created unable to sell, trade, or share. The service owner can selectively enable or disable these permissions by passing boolean values for canShare, canTrade, and canSell along with the key id to setKeyPermissions function. 

When disabling these permission any active trade offers, sales offers, or shared owners will be disable for that key. 

### Solidity 
```js

    function setKeyPermissions(
        bytes32 key, 
        bool canShare_, 
        bool canTrade_, 
        bool canSell_)
        public
        validKey(key)
        ownsService(keys[key].service)           
    {
        keys[key].canShare = canShare_;
        if (canShare_ == false) {
            owners[key].length = 0;
        }

        keys[key].canTrade = canTrade_;
        if (canTrade_ == false) {
            tradeOffers[key] = "";
        }

        keys[key].canSell = canSell_;
        if (canSell_ == false) {                
            salesOffers[key].buyer = 0;
            salesOffers[key].price = 0;
        }            

    }

```
Keys can only be sold if assigned canSell permissions by the service owner. If enabled, a key owner can then sell a key by creating a sales offer for a specific buyer. To create a sales offer pass the key, the buyer's account address, the price (in HLTH), and after sale permissions to the createSalesOffer function. 

When creating a sales offer with a _canSell value of false, future sales of the key will be disabled at the point of sale. The key owner can cancel a sales offer by passing the key to the cancelSalesOffer function. 

To purchase a key that's been offered to you pass the key and the price you agree to pay to the purchaseKey function. This requires that you have previously authorized the HealthDRS contract to spend a sufficient amount of HLTH to cover the purchase price. 

A successful sale will return a transaction with a logged KeySold event. 


### Solidity 
```js

    struct SalesOffer {
        address buyer;
        uint price;
        bool canSell;
    }
    mapping(bytes32 => SalesOffer) public salesOffers;
    event KeySold(bytes32 _key, address indexed _seller, address indexed _buyer, uint _price);

    /**
    * Sell Keys
    * Services have to authorize keys for sale. 
    * Key owners can disable key selling at time 
    * of sale to prevent re-selling. 
    */
    function createSalesOffer(bytes32 key, address buyer, uint price, bool _canSell)
        public
        ownsKey(key)
        canSell(key)
    {
        //cancell trade offer & create sales offer
        tradeOffers[key] = bytes32(0);
        salesOffers[key].buyer = buyer;
        salesOffers[key].price = price;
        salesOffers[key].canSell = _canSell;        
    }

    function cancelSalesOffer(bytes32 key)
        public
        ownsKey(key)
    {
        salesOffers[key].buyer = address(0);
        salesOffers[key].price = 0;
        salesOffers[key].canSell = false;
    }

    function purchaseKey(bytes32 key, uint value) 
        public
        canSell(key)                
    {

       //require explicit authority to spend tokens on the purchasers behalf
       require(value <= authorizedToSpend()); 
       require(salesOffers[key].buyer == msg.sender);
       require(salesOffers[key].price == value);       

       /** 
       * Price in HLTH tokens is transferred from the purchaser
       * to the primary owner of the key.
       */
       assert(token.transferFrom(msg.sender, keys[key].owner, value));
       
       KeySold(key, keys[key].owner, msg.sender, value);
       keys[key].owner = msg.sender;

       //set canSell - allows for non-resellable keys
       keys[key].canSell = salesOffers[key].canSell; 
    }

```
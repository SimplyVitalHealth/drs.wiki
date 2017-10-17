If you lose your key there are two ways to recover it. 

* Lookup the key from the appropriate event, depending on how you acquired the key. For example, if you created the key you can filter the KeyCreated events by _owner to retrieve the _key. 
* Iterate through the keyList, calling getKey for each key until you find the key. 

The first method is fastest if you know the address of the account owner.  


### Solidity 
```js

    bytes32[] public keyList;

    function getKeyCount() public constant returns (uint) {
        return keyList.length;
    }

    function getKey(bytes32 key) 
        public
        constant
        validKey(key)
        returns(address, bool, bool, bool, bytes32) 
    {
       return (keys[key].owner, 
               keys[key].canShare, 
               keys[key].canTrade, 
               keys[key].canSell, 
               keys[key].service);
    }

```
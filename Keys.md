Keys establish a relationship between accounts and services. Only a service owner can create a key, and only for a service they own. A key's service is immutable granting irrevocable rights to the related service owners.  Additionally, key also records the owner and if it can be sold, shared, or traded. When created, a key is unable to be sold, shared, or traded. A service owner must explicitly enable these permissions for a key. 

### Solidity 
```js

    struct Key {
        address owner;
        bool canShare;
        bool canTrade;
        bool canSell;
        bytes32 service;
    }

    mapping(bytes32 => Key) keys;
    bytes32[] public keyList;

```

More: 

* [Creating & Issuing](https://github.com/Health-Nexus/drs/wiki/Creating-&-Issuing)
* [Permissions](https://github.com/Health-Nexus/drs/wiki/Permissions)
* [Sharing](https://github.com/Health-Nexus/drs/wiki/Sharing)
* [Selling](https://github.com/Health-Nexus/drs/wiki/Selling)
* [Trading](https://github.com/Health-Nexus/drs/wiki/Trading)
* [Key Data](https://github.com/Health-Nexus/drs/wiki/Key-Data)
* [Recovering a Key](https://github.com/Health-Nexus/drs/wiki/Recovering-a-Key)
* [Key Related Functions](https://github.com/Health-Nexus/drs/wiki/Key-Related-Functions)
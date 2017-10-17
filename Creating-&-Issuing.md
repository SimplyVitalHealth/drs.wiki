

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
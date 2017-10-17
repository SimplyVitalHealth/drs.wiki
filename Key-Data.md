### Solidity 
```js

    mapping(bytes32 => bytes32) public keyData; 

    function setKeyData(bytes32 key, bytes32 dataKey, bytes32 dataValue)
        public
        validKey(key)
        ownsService(keys[key].service)        
    {
        keyData[keccak256(key,dataKey)] = dataValue;
    }
    
    function getKeyData(bytes32 key, bytes32 dataKey)
        public
        constant
        validKey(key) 
        returns (bytes32)
    {
        return keyData[keccak256(key,dataKey)];
    }

```
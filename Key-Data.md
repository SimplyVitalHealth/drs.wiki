Optional public key data can be stored as required by the service using the setKeyData function. This can be used for any information that can be stored in 32 bytes. Only the key service owner can set a key's data. Anyone can read it. 

Because getKeyData returns btytes32 you will have to process the returned value to get it back to how you might have sent it in. Using the string type would have avoided this step, but would have made this unsuitable for cross-contract use. Javascript examples are provided to make these more clear. 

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

### Javascript (using web3.js)
```js

      //healthDRS is our contract artifact
      //key is our 32byte key id

      await healthDRS.setKeyData(key, 'permissions', 'read');		
      let permissions = await healthDRS.getKeyData(key, 'permissions');		
     		
      //see processing note above	
      console.log(web3.toAscii(permissions).replace(/\0/g,'')) // read
```

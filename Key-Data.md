Optional public key data can be stored as required by the service using the setKeyData function. This can be used for any information that can be stored in 32 bytes. Only the key service owner can set a key's data. Anyone can read it. 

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
      await healthDRS.setKeyData(key, 'permissions', 'read')		
      let permissions = await healthDRS.getKeyData(key, 'permissions')		
      		
      //because we are using bytes32 we have to do some processing 
      //to get it back to how we sent it, using the string type 
      //would avoid this but would prevent this functions from 
      //being useful to other contracts		
      console.log(web3.toAscii(permissions).replace(/\0/g,'')) // read
```

Key related functionality not covered elsewhere:

## Get url from key
You can retrieve a key's service's url, using web3.js by calling the getUrlFromKey function, passing the key. This function returns a string of variable length making it unsuitable for cross-contract use.      

### Solidity
```js

    function getUrlFromKey(bytes32 key)
        public
        constant
        validKey(key)
        returns (string) 
    {
        return services[keys[key].service].url;
    }
```

Service related functionality not covered previously includes:



## Get the URL
You can retrieve a service's url, using web3.js by calling the getUrl function, passing the service id. This function returns a string of variable length making it unsuitable for use cross-contract.      

### Solidity
```js

    function getUrl(bytes32 service) 
        public 
        constant 
        validService(service) 
        returns (string) 
    {
       return services[service].url;
    }
```
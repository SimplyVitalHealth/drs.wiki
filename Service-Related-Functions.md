Service related functionality not covered previously includes:



## Get the URL
You can retrieve a service's url, using web3.js by calling the getUrl function, passing the service id. This function returns a string of variable length making it unsuitable for cross-contract use.      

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

## Update the URL
A service owner can update the service's url. 

### Solidity
```js

    function updateUrl(bytes32 service, string url) 
        public
        ownsService(service)
    {
       services[service].url = url;
    }
```
If you lose your service id there are multiple ways to recover it. 

* Recreate it by calculating the keccak256 hash of the original url and original account address used to create the service. 
* Lookup the _service key from the ServiceCreated event, using your account's address for _owner.
* Iterate through the serviceList, calling getService for each key until you find one that matches your original url or account address.

### Solidity 
```js

    bytes32[] public serviceList;

    function getServiceCount() public constant returns (uint) {
        return serviceList.length;
    }

    function getService(bytes32 service) 
        public
        constant
        validService(service)
        returns(string, address) 
    {
       return (services[service].url, services[service].owner);
    }

```


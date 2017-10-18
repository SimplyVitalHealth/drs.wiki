The HealthDRS contract is decoupled from the EIP 20 token contract to enable a relatively straightforward upgrade path. If needed a new DRS contract can be deployed and associated with the Health Cash token leaving the original DRS contract intact for existing services and keys. 

If some issue with the existing contract makes it desirable to disable the Health Cash integration we can disassociate it from the Health Cash token by replacing the token address. 

If it is necessary or desirable to move existing services and keys to the new contract migrating functions will be integrated into the new contract and the keys and services will be moved using a third migration contract that uses the following functions to iterate through the services and keys. 

### Solidity 
```js
   
   struct Service {
       string url;
       address owner;
   }

   struct Key {
       address owner;
       bool canShare;
       bool canTrade;
       bool canSell;
       bytes32 service;
   }

   mapping (bytes32 => Service) public services;
   bytes32[] public serviceList;

   mapping(bytes32 => Key) keys;
   bytes32[] public keyList;
 
   function getServiceCount() public constant returns (uint) {
       return serviceList.length;
   }

   function getKeyCount() public constant returns (uint) {
       return keyList.length;
   }

   function getService(bytes32 service)
       public
       constant
       validService(service)
       returns(string, address)
   {
      return (services[service].url, services[service].owner);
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


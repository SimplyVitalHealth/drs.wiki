

### Solidity 
```js

    function createKey(bytes32 service) 
        public
        ownsService(service)        
    {
        issueKey(service, msg.sender);
    }
    
    function issueKey(bytes32 service, address issueTo) 
        public
        ownsService(service)  
    {
        bytes32 id = keccak256(service, now, issueTo);
        require(keys[id].owner == address(0));
        keys[id].owner = issueTo;       
        keys[id].service = service;
        keyList.push(id);        
        KeyCreated(issueTo, id);        
    } 

```
Services are uniquely identified by the keccak256 hash of their endpoint URL. To create a service pass the createService function a url, if that service has not already been created then a valid transaction will be returned containing a log with the ServiceCreated event. The Service created event contains the id as _service. 


### Solidity 
```js

    event ServiceCreated(address indexed _owner, bytes32 indexed _service);

    function createService(string url) public {
        bytes32 id = keccak256(url);
        require(services[id].owner == address(0)); //prevent overwriting
        services[id].owner = msg.sender;
        services[id].url = url;
        serviceList.push(id);
        ServiceCreated(msg.sender, id);
    }
```
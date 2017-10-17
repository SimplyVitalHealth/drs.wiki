Services are uniquely identified by the keccak256 hash of their endpoint URL. To create a service pass the createService function a url, if that service has not already been created then a valid transaction will be returned containing a log with the ServiceCreated event. The ServiceCreated event contains the new id as _service. 

You will need the service id to create or manage keys so it should be stored for future use. 

### Solidity 
```js

    struct Service {
        string url;
        address owner;
    }

    mapping (bytes32 => Service) public services;
    bytes32[] public serviceList;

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
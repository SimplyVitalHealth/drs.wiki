## Example
```js
   /**
   * Create Services & Keys
   * Keys can also be issued to accounts
   */
    function createService(string url) public {
        bytes32 id = keccak256(url);
        require(services[id].owner == address(0)); //prevent overwriting
        services[id].owner = msg.sender;
        services[id].url = url;
        serviceList.push(id);
        ServiceCreated(msg.sender, id);
    }
```
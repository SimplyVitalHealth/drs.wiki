At the core of HealthDRS is the immutable record of registered services, ownership and the authority service owners have over the keys they create and issue. Any account is free to create services and issue keys. 

In HealthDRS a service is represented by the keccak256 hash of its url & owner, and stored as struct containing url, and primary owner in the services mapping. 

### Solidity 
```js

    struct Service {
        string url;
        address owner;
    }

    mapping (bytes32 => Service) public services;
    bytes32[] public serviceList;

```
More:

* [Create a Service](https://github.com/Health-Nexus/drs/wiki/Create-a-Service)
* [Sharing a Service](https://github.com/Health-Nexus/drs/wiki/Sharing-a-Service)
* [Recovering a Service](https://github.com/Health-Nexus/drs/wiki/Recovering-a-Service)
* [Service Related Functions](https://github.com/Health-Nexus/drs/wiki/Service-Related-Functions)
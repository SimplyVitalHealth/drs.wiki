You will likely wish to share your service with multiple accounts to decentralize control over your service keys. To share a service pass your service id, and the account address you wish to share with to the shareService function. Only owners can share a service so make sure you use the service owners account to call shareService. 

Shared owners can be added and removed by any service owner, however the primary owner can never be changed. It resides in the service struct.  

### Solidity 
```js
    
    //used to insure only service owners can use certain functions
    modifier ownsService(bytes32 service) {
        require(isServiceOwner(service, msg.sender));
        _;
    }

    //can be owned by primary owner, or list of shared owners
    function isServiceOwner(bytes32 service, address account) 
        public 
        constant
        validService(service)
        returns (bool)
    {
        if (services[service].owner == account) {
            return true;
        } else {
            for (uint i = 0; i < owners[service].length; i++) {
                if (owners[service][i] == account) {
                    return true;
                }
           }
        }
        return false;
    }

    function shareService(bytes32 service, address account)
        public
        ownsService(service)
    {
        if (isServiceOwner(service, account) == false) {
            owners[service].push(account);
        }
    }

    function unshareService(bytes32 service, address account)
        public
        ownsService(service)
    {
        for (uint i = 0; i < owners[service].length; i++) { 
            if (owners[service][i] == account) {
                if (i != owners[service].length - 1) {
                    owners[service][i] = owners[service][owners[service].length - 1];
                }
                owners[service].length--;
                break;
            }
        }
    }
```


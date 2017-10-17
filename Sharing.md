A key with permission to share can be shared by the owner by passing the key and account address to the shareKey function. Shared owners have identical permissions as the primary owner. 

Any owner can also unshare a key by passing the key and account address to remove. Primary key owners can not be removed, only shared owners. 

### Solidity 
```js

    function shareKey(bytes32 key, address account)
        public
        ownsKey(key)
        canShare(key)
    {
        if (isKeyOwner(key, account) == false) {
            owners[key].push(account);
        }
    }

    function unshareKey(bytes32 key, address account)
        public
        ownsKey(key)
    {
        for (uint i = 0; i < owners[key].length; i++) { 
            if (owners[key][i] == account) {
                if (i != owners[key].length - 1) {
                    owners[key][i] = owners[key][owners[key].length - 1];
                }
                owners[key].length--;
                break;
            }
        }
    }

```
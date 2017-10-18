This contract provides two general purpose events, Message and Log, that a decentralized app or gatekeeper service can use. A third event, Access, can only be created by a service owner and only for their service's keys. This is to provide an immutable access record that can be audited.  

### Solidity 
```js
   
   event Access(address indexed _owner, 
                bytes32 indexed _from, 
                bytes32 indexed _to, 
                uint _time, 
                string _data);

   event Message(address indexed _owner, 
                 bytes32 indexed _from, 
                 bytes32 indexed _to, 
                 uint _time, 
                 string _category, 
                 string _data);   

   event Log(address indexed _owner, 
             bytes32 indexed _from, 
             uint _time, 
             string _data);  

   function logAccess(bytes32 key, string data)
       public
       validKey(key)
       ownsService(keys[key].service)
   {
       Access(msg.sender, keys[key].service, key, now, data);
   }

   //services and keys can log messages to each other
   function message(bytes32 from, bytes32 to, string category, string data)
       public
   {
       bool ownsFrom = false;
       if (isKeyOwner(from, msg.sender) || isServiceOwner(from, msg.sender)) {
           ownsFrom = true;
       }
       require(ownsFrom);

       bool validTo = false;
       if (keys[to].owner != address(0) || services[to].owner != address(0)) {
           validTo = true;
       }
       require(validTo);

       Message(msg.sender, from, to, now, category, data);
   }

   //any key or service can log
   function log(bytes32 from, string data)
       public
   {
       bool ownsFrom = false;
       if (isKeyOwner(from, msg.sender) || isServiceOwner(from, msg.sender)) {
           ownsFrom = true;
       }
       require(ownsFrom);

       Log(msg.sender, from, now, data);
   }

```


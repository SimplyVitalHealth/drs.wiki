If you lose your service id there are two ways to recover it. 
* You can recreate it by calculating the keccak256 hash of the original url used to create the service. 
* You can lookup the _service key from the ServiceCreated event, using your account's address for _owner.  
The HealthDRS contract allows for the purchase of keys using Health Cash (HLTH). To purchase a key with HLTH this contract needs to be allowed to spend HLTH on your behalf using the standard EIP 20 approve function. 

A dapp or service that uses this functionality will have to provide the two stage interface to pre-approve the necessary HLTH. 


### Javascript
```js

    //HealthCash is our ERC 20 contract 
    //HealthDRS is our DRS contract

    await HealthCash.approve(HealthDRS.address, 5);  

    //will fail because not enough HLTH is approved
    await HealthDRS.purchaseKey(key, 15); 
    
```


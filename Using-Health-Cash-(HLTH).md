The HealthDRS contract allows for the purchase of keys using Health Cash (HLTH). To purchase a key with HLTH this contract needs to be explicitly allocated HLTH to spend on your behalf using the standard EIP 20 approve function. 

### Javascript
```js

    //HealthCash is our ERC 20 contract 
    //HealthDRS is our DRS contract

    await HealthCash.approve(HealthDRS.address, 5);  

    //will fail because not enough HLTH is approved
    await HealthDRS.purchaseKey(key, 15); 
    
```


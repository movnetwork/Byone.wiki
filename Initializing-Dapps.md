# Initializing Dapps

Once you have your basic dev environment [set up](./Dapp-Developer-Guide), you are ready to start interacting with some smart contracts. There are some basic things you'll need regardless of what convenience library you're using, when communicating with a smart contract:

## Deploy Contract

You may need equity tool to create your own smart contract and deploy an smart contract. The control program can be obtain to build up your own Dapp.

### UTXO management
Since Bytom is an utxo based modal, you should manage your own utxo. In our demo, we manage our Utxo in our buffer server, match the best utxo in the frontend.

## Build a smart contract transaction.
Using the following types to build an advanced transaction that contains the smart contract program it will create an Unlock action. 
```
{ 
    "type":"spend_utxo", 
    "output_id":"37921eee9453d2598b6357dfeddd2cf351850f5be917bdac0d1cf208859ece06" 
}

{ 
    "type":"spend_wallet", 
    "asset":"ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff", 
    "amount":10000000000 
}

{ 
    "type":"control_address", 
    "amount":99, 
    "asset":"3152a15da72be51b330e1c0f8e1c0db669269809da4f16443ff266e07cc43680", 
    "address":"bm1q50u3z8empm5ke0g3ngl2t3sqtr6sd7cepd3z68" 
}

{ 
    "type":"control_program", 
    "amount":99, 
    "asset":"3152a15da72be51b330e1c0f8e1c0db669269809da4f16443ff266e07cc43680", 
    "control_program":"bm1q50u3z8empm5ke0g3ngl2t3sqtr6sd7cepd3z68" 
}
```

You might need to build `input`, `output` and `args` object, do the verify and the calculation according to the contract logic.


# Initializing Dapps

Once you have your basic dev environment [set up](./Dapp-Developer-Guide), you are ready to start interacting with some smart contracts. There are some basic things you'll need regardless before communicating with a smart contract:

## Deploy Contract

You may need [equity tool](https://github.com/Bytom/equity) to create your own smart contract and deploy an smart contract. The control program can be obtain to build up your own dapp.

### UTXO management
Since Bytom is an UTXO-based, you should manage your own UTXO. In our [dapp-demo](https://github.com/Bytom/Bytom-Dapp-Demo), we manage our UTXO in our buffer server. Select the most matches amount UTXO.

## Build a smart contract transaction.
Using the following types to build an advanced transaction that contains the smart contract program it will create an unlock action. 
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

### Example
Take FixedLimitCollect contract as the example:
```
contract FixedLimitCollect(assetDeposited: Asset,
                           totalAmountBill: Amount,
                           totalAmountCapital: Amount,
                           dueBlockHeight: Integer,
                           expireBlockHeight: Integer,
                           additionalBlockHeight: Integer,
                           banker: Program,
                           bankerKey: PublicKey) locks billAmount of billAsset {
  clause collect(amountDeposited: Amount, saver: Program) {
    verify below(dueBlockHeight)
    verify amountDeposited/100000000 > 0 && amountDeposited <= billAmount && totalAmountBill <= totalAmountCapital
    define sAmountDeposited: Integer = amountDeposited/100000000
    define sTotalAmountBill: Integer = totalAmountBill/100000000
    verify sAmountDeposited > 0 && sTotalAmountBill > 0
    define gain: Integer = totalAmountCapital*sAmountDeposited/sTotalAmountBill
    verify gain > 0
    if amountDeposited < billAmount {
      lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
      lock amountDeposited of billAsset with saver
      lock billAmount-amountDeposited of billAsset with FixedLimitCollect(assetDeposited, totalAmountBill, totalAmountCapital, dueBlockHeight, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
    } else {
      lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
      lock billAmount of billAsset with saver
    }
  }
  clause cancel(bankerSig: Signature) {
    verify above(dueBlockHeight)
    verify checkTxSig(bankerKey, bankerSig)
    unlock billAmount of billAsset
  }
}
```
Calling the list-utxo api will get the `billAmount`，`billAsset` and `utxohash` from the bufferserver. 
By comparing the `amountDeposited` and `billAmount` , will get the best matched UXTO. 

##### Building input
Following the contract, the input need spend_utxo type and the spend_wallet.

```ecmascript 6

export function spendUTXOAction(utxohash){
  return {
    "type": "spend_utxo",
    "output_id": utxohash
  }
}

export function spendWalletAction(amount, asset){
  return {
    "amount": amount,
    "asset": asset,
    "type": "spend_wallet"
  }
}
const input = []
input.push(spendUTXOAction(utxohash))
input.push(spendWalletAction(amount, Constant.assetDeposited))

```

#### Building output
Since this is the Lock-Lock type of contract.

Learning from :
```
if amountDeposited < billAmount {
  lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
  lock amountDeposited of billAsset with saver
  lock billAmount-amountDeposited of billAsset with FixedLimitCollect(assetDeposited, totalAmountBill, totalAmountCapital, dueBlockHeight, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
} else {
  lock amountDeposited of assetDeposited with FixedLimitProfit(billAsset, totalAmountBill, totalAmountCapital, expireBlockHeight, additionalBlockHeight, banker, bankerKey)
  lock billAmount of billAsset with saver
}
```

We can build it with either control program or control address actions.
```ecmascript 6
export function controlProgramAction(amount, asset, program){
  return {
    "amount": amount,
    "asset": asset,
    "control_program": program,
    "type": "control_program"
  }
}

export function controlAddressAction(amount, asset, address){
  return {
    "amount": amount,
    "asset": asset,
    "address": address,
    "type": "control_address"
  }
}
const output = []
if(amountDeposited < billAmount){
  output.push(controlProgramAction(amountDeposited, Constant.assetDeposited, Constant.profitProgram))
  output.push(controlAddressAction(amountDeposited, billAsset, saver))
  output.push(controlProgramAction((billAmount-amountDeposited), billAsset, Constant.depositProgram))
}else{
  output.push(controlProgramAction(amountDeposited, Constant.assetDeposited, Constant.profitProgram))
  output.push(controlAddressAction(billAmount, billAsset, saver))
}
```
_Please note that Lock-Lock, Lock-Unlock and Unlock Clause will create a different of output._

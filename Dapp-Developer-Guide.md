# Bytom-Chrome-Extension Developer Guide

While Bytom Chrome Extension exposes the [Bytom-JS-SDK](https://github.com/Bytom/Bytom-JS-SDK), there are few things to keep in mind. Below are requirements for Bytom Chrome Extension support as well as some best practices to keep in mind.

- [API references](./API_REFERENCE.md)
- [Initializing Dapps](./Initializing_Dapps.md)
## Requirements

### Http(s) - Web Server Required

Due to browser security restrictions, we can't communicate with dapps running on `file://`. Please use a local server for development.

### Bytom-JS-SDK - Bytom Browser Environment Check

Extension injects `Bytom` object and convenience Bytom-JS-SDK library into the javascript context.
Look for this before using your fallback strategy (local node / hosted node + in-dapp id mgmt / read-only / fail).

Note that the environmental `Bytom` check is wrapped in a `window.addEventListener('load', ...)` handler. This approach avoids race conditions with bytomJSSDK injection timing.

Environmental `Bytom` contains all the account and keys relevant functionality. 
```ecmascript 6
window.addEventListener('load', async function() {
  if (typeof window.bytom !== 'undefined') {

    let networks = {
      solonet: 'http://52.82.12.99:3000/',
      testnet: 'https://api-dev.bycoin.im:8000/',
      mainnet: 'https://api.bycoin.im:8000/'
    };

    try {
      const bytom = new Bytom(networks, '')
      bytom.setNetType(window.bytom.defaultAccount.net)
    } catch (err) {
      console.log(err);
    }

  }

 startApp();
});
```

### All Async - Think of Bytom-Chrome-extension as a light client

The user does not have the full blockchain on their machine, so data lookups can be a little slow.
Bytom-Chrome-Extension store doing the account and the key management in the indexedDB. Please DO NOT delete
the Bytom-Chrome-Extension, as it store all the keys and acount information.

* `balance` 
* `currentAccount` 
* `listAllAccount` 


## Best Practices 

### Network check

When a user interacts with a dapp via Bytom-JS-SDK, they may be on the mainnet or testnet.

For example:
```ecmascript 6
 window.bytom.request('currentAccount')
    .then((account) => {
        console.log(account.net);
    })
```


### Account management and transaction signing is managed externally to the dapp

Account management and the sent transaction function are managed by the Chrome-Extension. Chrome-extension wrap up all the both the basic transaction and the advanced transaction functionality.

Normal transaction calls:
```ecmascript 6
 window.bytom.transfer('address','amount')
```

Advanced transaction calls:
```ecmascript 6
 window.bytom.advancedTransfer(account, input, output, fee, args)
   .then((resp) => {
     if(resp.action === 'reject'){
       console.log('User reject the request.')
     }else if(resp.action === 'success'){
       console.log('Transaction transferred succeed.')
     }
 })
``` 


### Listening for Selected Account Changes

Since these variables reflect user intention, but do not (currently) have events representing their values changing, we somewhat reluctantly recommend using an interval to check for account changes.

For example, if your application only cares about the value of Bytom-Chrome-Extension's current account, you might add some code like this somewhere in your application:
```ecmascript 6
let accountInterval = setInterval(async function() {
const account = await window.bytom.request('currentAccount')
if ( account.guid !== window.bytom.defaultAccount.guid) {
      updateInterface();
}
}, 10000);
```

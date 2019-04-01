 # Transaction on ContentBox

Here is an introduction to sending a transaction in ContentBox  and verifying whether the transaction is successful.

## Prepare Accounts

In ContentBox, each address represents a unique account.

Prepare two accounts: an address to send tokens (the sending address, called "from") and an address to receive the tokens (the receiving address, called "to").

### The Sender

In this guide,we will use `b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz` as a sender.  We can use this address to generate transactions with other accounts.
Of course, you can use your own wallet address when you created it

### Recipient

Create a new wallet to receive the tokens.


```
SHELL

$ ./box wallet newaccount

and you will input a Passphrase, Do not forget this passphrase.
 
RESPONSE
Created new account. Address:b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1
```

>The Keystore file of the new wallet will be located in ../src/github.com/BOXFoundation/boxd/keyfile/


## Interacting with Nodes

ContentBox provides developers with HTTP API,gRPC API with the running nodes.here,we will share how to send a transaction using HTTP API.

### Check address
Validate address checks if the given address is valid
```
SHELL
./box ctl validateaddress b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

RESPONSE
validateing address b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz
b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz  is a valid address

```

### Get UTXO
You can get some virtual account balances for trading tests.
```
HTTP

echo '{"addr":"b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz","amount":10}' | http POST  http://localhost:19190/v1/faucet/claim

RESPONSE
{
    "code": 0,
    "hash": "486314b53e3e3d28cb8fb774e3f8fa400fd87334bbaad31e1b19c12fda42b519",
    "message": "success"
}

```

### Transfer
```
SHELL



```










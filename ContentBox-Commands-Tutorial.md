ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Block Height](#getblockheight)
  * [Get Block Hash](#getblockhash)
  * [Get Block Header](#getblockheader)
  * [Get Block](#getblock)
  * [Validate Address](#validateaddress)
  * [Sign Message](#signmessage)
  * [Get Balance](#getbalance)
  * [Get NetworkId](#getnetworkid)

* [Wallet Command](#wallet-commands)
  * [New Account](#newaccount)
  * [List Accounts](#listaccounts)
  * [Dump Private Key](#dumpprivkey)
  * [Import Private Key](#importprivkey)
* [Transaction Command](#transaction-commands)
  * [Send From](#sendfrom)
  * [Faucet Claim](#faucetclaim)
  * [View Transaction Detail](#viewtxdetail)
  * [View Block Detail](#viewblockdetail)
* [splitaddr](#splitaddr)
  * [create](#create)
* [Token Command](#token-commands)
  * [Issue Token](#issue-token)
  * [Transfer Token](#transfer-token)
  * [Get Token Balance](#get-token-balance)


## Endpoint
Default endpoints:

| URL | Protocol |
|-------|:------------:|
 |http://localhost:19190 | HTTP |


# control commands

## debug level
Sets the debug level of blockchain server, the value of parameter level must be one of the following:  debug|info|warning|error|fatal.


| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl debuglevel |
| HTTP | POST |  /v1/ctl/debuglevel |

###### Parameters
`level`
###### returns
none


###### Example
```
//request
http --json localhost:19190/v1/ctl/debuglevel level=info

//response
{
    "code": 0,
    "message": "Set debug level: info"
}

```

## getblockheight
Getblockheight returns height of current tail block
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getblockcount |
| HTTP | POST |  /v1/ctl/getblockheight |
###### Parameters
none
###### returns
`height`  block height
###### Example
```
//request
http post localhost:19190/v1/ctl/getblockheight

//response
{
    "code": 0,
    "height": 2227,
    "message": "ok"
}
```

## getblockhash
Getblockhash returns block hash of given height
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getblockhash |
| HTTP | POST |  /v1/ctl/getblockhash |
###### Parameters
`height` the block height
###### returns
`height`
`hash` The hash value corresponding to the block height
###### Example
```

./box ctl getblockhash 1234
or

//request
http --json localhost:19190/v1/ctl/getblockhash height=1234

//response
{
    "code": 0,
    "hash": "347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9",
    "message": "ok"
}
```

## getblockheader
Return information about the block header
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getblockheader |
| HTTP | POST |  /v1/ctl/getblockheader |
###### Parameters
`block_hash`  
###### returns
`blockinfo`
###### Example
```
./box ctl getblockheader 347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

or

http POST http://localhost:19190/v1/ctl/getblockheader block_hash=347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9


Response
{
    "code": 0,
    "message": "ok",
    "header": {
        "version": 0,
        "prev_block_hash": "zfmbIvzstry8AqStT5bJlw/vWuc/9MsO2W9dk2iftjE=",
        "txs_root": "CAxiuWQkka2Wnbj1DTP8hXRvwYWRRJ//dSfKH6CwWfo=",
        "time_stamp": "1542611660",
        "magic": 0,
        "period_hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
        "candidates_hash": "Xfbg4nYTWdMKgnUFjimfzAOBU0VF9Vz0PkGYP11MlFY="
    }
} 
```

## getblock
Returns a block information corresponding to the input hash value
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getblock |
| HTTP | POST |  /v1/ctl/getblock |
###### Parameters
`block_hash`  
###### returns
`blockinfo`
###### Example
```
./box ctl getblock  64666e3537d5b0da5234334848ec53fc15dbe9dec6b5653afb9a13f2814ad280


or
//request
http post http://localhost:19190/v1/ctl/getblock block_hash=64666e3537d5b0da5234334848ec53fc15dbe9dec6b5653afb9a13f2814ad280

//response

{
    "block": {
        "header": {
            "candidates_hash": "Xfbg4nYTWdMKgnUFjimfzAOBU0VF9Vz0PkGYP11MlFY=",
            "magic": 0,
            "period_hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "prev_block_hash": "ZveiKOQy3jl80Q33PqsrJ7xMQNX3SfVLzAb1Ij/agu8=",
            "time_stamp": "1553249313",
            "txs_root": "AMNXKyqsEg8k4WOuDjbeJQv8/u2D2SAUKECP0s8lDis=",
            "version": 0
        },
        "height": 1234,
        "irreversible_info": null,
        "signature": "IDebxMdzUhvw4cu6F4ZsDz4dIXV1ecZITw6NSmfxxrRBD+tO8uB3m6C/Z8FxSoYH/vJV158wwZcyL6gHKTkA6uM=",
        "txs": [
            {
                "data": null,
                "lock_time": "0",
                "magic": 0,
                "version": 1,
                "vin": [
                    {
                        "prev_out_point": {
                            "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                            "index": 4294967295
                        },
                        "script_sig": "AgTSAA==",
                        "sequence": 4294967295
                    }
                ],
                "vout": [
                    {
                        "script_pub_key": "dqkUzoYFZ4bjQVUw+Mxzn7QUqHQ1tLaIrA==",
                        "value": "5000000000"
                    }
                ]
            }
        ]
    },
    "code": 0,
    "message": "ok"
}

```
## validateaddress
Verify that the entered wallet address is valid
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl validateaddress  | 
###### Parameters
`address`  
###### returns
`true or false`
###### Example

```

./box ctl validateaddress b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm

Response
b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm  is a valid address
```

## signmessage
Sign a message digest of 32 bytes using managed accounts
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl signmessage |
###### Parameters
`message`
`address`  
###### returns
`signature`
###### Example
```
eg: ./box ctl signmessage 01b7215f1d73ed85bf031fa15d44aa75abaa0a37112233445566778899001122 b1Z83fMhGd7dVGkBw5yXA9jj3yrwRRmehUf

Response
Signature:  304502210096ed85e89890ac6f636b84340981f69681ddb8f9f7c09d99e09d24dd1346aeaa0220063f3614d1a77c9ac8be26075b2d6ba72f7bb8a376d46676eb8a2ef2768c0630

```

## getbalance
Get the balance of an address

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getbalance |
| HTTP | POST |  /v1/tx/getbalance |
###### Parameters
`wallet address`  
###### returns
`amount`
###### Example
```
./box ctl getbalance b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

or

//request
echo '{"addrs":["b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz"] }'|  http post http://localhost:19190/v1/tx/getbalance

//response
{
    "balances": [
        "999949805"
    ],
    "code": 0,
    "message": "ok"
}

```
## getnetworkid

| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST |  /v1/ctl/getnetwork |
###### Parameters
`id` 
`literal` 
###### returns
`networkid`
###### Example
```
http post http://localhost:19190/v1/ctl/getnetwork id=1234 literal=sadasc

RESPONSE

{
    "id": 299792458,
    "literal": "Mainnet"
}

```







# Wallet Commands

## newaccount
New account command creates a new pair of secp256k1 key and store it in a new keystore file. The keystore file is in the wallet folder which is specified by tag "wallet_dir", and the default path of the folder is $USER_HOME/.box_keystore. 

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  wallet newaccount |
###### Parameters
none 
###### returns
none
###### Example

```
./box wallet newaccount

//response
Please Input Your Passphrase
Created new account: fd4b3ab8da1e735c759896a2beed54fbbd0de48d
Address:b1ru6jrkmK1K7yk8AUrfTYoPGv1Nwnj4KNQ
```

## listaccounts
List accounts command prints all the valid accounts in the keystore folder.

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | wallet listaccounts|
###### Parameters
none 
###### returns
none
###### Example


```
./box wallet listaccounts

//response
Managed Accounts:
01b7215f1d73ed85bf031fa15d44aa75abaa0a37
338435f54a5d3854750f5a9dbadfdd3f12f419ec
```

## dumpprivkey
Dumpprivkey command dumps the private key of an account in hex string format

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | wallet dumpprivkey|
###### Parameters
`wallet address`
###### returns
`private key`
###### Example

```
./box wallet dumpprivkey 01b7215f1d73ed85bf031fa15d44aa75abaa0a37

//response
Please Input Your Passphrase
Address: 01b7215f1d73ed85bf031fa15d44aa75abaa0a37
Private Key: 997b4c62e8a876b80xxx6efadb8c8e5fxxxc9a2d0b75a49f1ce791a8ac9de22f
```




## importprivkey
Import a private key from other wallets

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | wallet importprivkey|
###### Parameters
private key
###### returns
none
###### Example
```
./box wallet importprivkey bb8e90f95d7f96b6e8a03c5d8be4de100af5f52e2228e8defbe12dbbf9be828f
```
# Split Address Commands
Split address subcommand
## create 
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | splitaddr create|
| HTTP | POST |v1/tx/makeunsignedtx/splitaddr|
###### Parameters
`address`
`weight`
###### returns
`split address`
`transaction info`
###### Example
```
./box splitaddr create b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye 1 b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ 2

or

http --json localhost:19190/v1/tx/makeunsignedtx/splitaddr from=b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye addrs[0]=b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN weights[0]=1 addrs[1]=b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ weights[1]=2 fee=2


//response
{
    "code": 0,
    "message": "success",
    "rawMsgs": [
        "Ej8KIgog1kYRkS9d+JreE9b0MJDVf4Uj+1AaDMlWPPkBxdEICUoSGXapFOY3op+EgNCRRk3gA/ngqi3C5NfqiKwaGBIWahS0cqJm0L2JwTcGpBMsz7FvfDufyxohCP6T69wDEhl2qRTmN6KfhIDQkUZN4AP54KotwuTX6ois"
    ],
    "splitAddr": "b2Yw8aymEZMDPgnooq2QxV3Qpt7z2LKhXhM",
    "tx": {
        "data": null,
        "lock_time": "0",
        "magic": 0,
        "version": 0,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "1kYRkS9d+JreE9b0MJDVf4Uj+1AaDMlWPPkBxdEICUo=",
                    "index": 0
                },
                "script_sig": null,
                "sequence": 0
            }
        ],
        "vout": [
            {
                "script_pub_key": "ahS0cqJm0L2JwTcGpBMsz7FvfDufyw==",
                "value": "0"
            },
            {
                "script_pub_key": "dqkU5jein4SA0JFGTeAD+eCqLcLk1+qIrA==",
                "value": "999999998"
            }
        ]
    }
}
```

# Transaction Commands

## sendfrom
Sendfrom function sends an amount of box from a managed account to another account. There are 3 internal steps during excution:
1. Get valid utxos of the managed account
2. Generate a transaction using part of the utxos and input params
3. Unlock the managed account and sign the transaction

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | tx sendfrom|

###### Parameters
`from address`
`to address`
`amount`
###### returns
`transaction info`
###### Example
```
./box tx sendfrom b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN 50000

//response

Tx Hash: 91a3f13a229e206b9c2f7bb1fdb925f89037fd6eeb502e9164bd6e1a2557eaca
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	45f8a2f50453ef10d64beec9e398220aedb0c6d84291d7c0eb758f9375cdeca3
----Index:	0
--ScriptSig:	0x3437333034353032323130306432623761383037386532373139663330336435636636393664653362643034336338363662613534653861366338616566616335323039323062396532346130323230323938346337373834663066366634376432373566633536613831663065373832326335333033353636376532623037316538353635393831626263316665643231303266333261613166666561326633313739343934393734376238363535373934613666616331663235313763316531643934626364376465386135656230333466
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	50000
--ScriptPubKey:	0x3736613931343035363966386262656135366431396563333861613466646665636261316366633664623463393238386163
--1	:TxOut
--Value:	999949995
--ScriptPubKey:	0x3736613931343331616434643536353165323830643030626134623265633364393538386539653738323735393838386163
Data:	Nil
Magic:	0
LockTime:	0
23deMacBook-Pro:boxd mac$ ./box ctl getbalance b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN
b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN: 50000
```

## faucetclaim


| Protocol | Method | API |
|----------|--------|-----|
| HTTP |  | tx sendfrom|

```
HTTP

echo '{"addr":"  [address]  ","amount": [amount] }' | http POST  http://localhost:19190/v1/faucet/claim

eg: echo '{"addr":"b1nYPEQWC34ca2XBBD9moV4FFMJz95inY24","amount":10}' | http POST  http://localhost:19190/v1/faucet/claim


RESPONSE
{
    "code": 0,
    "hash": "b365f282520a53717665fcfb32fc8db549961447b90e40f919107a1b6d8aa48f",
    "message": "success"
}
```

## viewtxdetail

| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST |  /v1/tx/detail |
###### Parameters
`transaction hash` 
###### returns
`transaction info`
###### Example


```
//request
echo '{"hash":"4b71b2066ba8fc53b2f3685ab990d3f96f94609061d10eb107bcdc74c8f51923"}' | http POST http://127.0.0.1:19190/v1/tx/detail

//response
{
    "block_height": 6000,
    "block_time": "1553569920",
    "code": 0,
    "detail": {
        "hash": "4b71b2066ba8fc53b2f3685ab990d3f96f94609061d10eb107bcdc74c8f51923",
        "vin": [
            {
                "prev_out_detail": null,
                "prev_out_point": "",
                "script_sig": "",
                "sequence": 0
            }
        ],
        "vout": [
            {
                "addr": "b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o",
                "script_disasm": "OP_DUP OP_HASH160 ce86056786e3415530f8cc739fb414a87435b4b6 OP_EQUALVERIFY OP_CHECKSIG",
                "script_pub_key": "76a914ce86056786e3415530f8cc739fb414a87435b4b688ac",
                "type": "pay_to_pubkey_hash",
                "value": "5000000000"
            }
        ]
    },
    "message": "",
    "status": "onchain",
    "version": 1
}
```


## viewblockdetail
| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST |  /v1/block/detail |
###### Parameters
`block hash` 
###### returns
`block info`
###### Example



```
//request
echo '{"hash":"e6ed34a5e335360b09cff34571ceba03fa364bc172601000e93d050a1e29f617"}' | http POST localhost:19190/v1/block/detail

//response
{
    "code": 0,
    "detail": {
        "coin_base": "b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o",
        "confirmed": false,
        "hash": "e6ed34a5e335360b09cff34571ceba03fa364bc172601000e93d050a1e29f617",
        "height": 6000,
        "prev_block_hash": "89392df1271930828aee27e00d0b1301f9e88d908a27a75ea88da10dd7409bc9",
        "signature": "1f9ef7d43099563de3456fddf375414f0bbab88a6324e886936a97f0984dd1547b7a11b50769eb5a466940a5bf70af281b78c5c64666d5607bc1c4b565e5022dca",
        "size": 310,
        "time_stamp": "1553569920",
        "txs": [
            {
                "hash": "4b71b2066ba8fc53b2f3685ab990d3f96f94609061d10eb107bcdc74c8f51923",
                "vin": [
                    {
                        "prev_out_detail": null,
                        "prev_out_point": "",
                        "script_sig": "",
                        "sequence": 0
                    }
                ],
                "vout": [
                    {
                        "addr": "b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o",
                        "script_disasm": "OP_DUP OP_HASH160 ce86056786e3415530f8cc739fb414a87435b4b6 OP_EQUALVERIFY OP_CHECKSIG",
                        "script_pub_key": "76a914ce86056786e3415530f8cc739fb414a87435b4b688ac",
                        "type": "pay_to_pubkey_hash",
                        "value": "5000000000"
                    }
                ]
            }
        ],
        "version": 0
    },
    "message": ""
}

```



# Token Commands

## issue token
"Issue" command creates a new token with a certain name and total amount.

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  token issue |
###### Parameters
`issuer` the address to create the token, and to pay for the mining fee
`owner`initial owner of the token
`name`token name
`symbol`token symbol
`amount`total supply of the token
`decimals`decimals of token amount

###### returns
`token address`
###### Example




```
./box token issue b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz box box-symbol 10000 10

//response

Created Token Address:  6DXwtJyfvK5eeo2UrnvuUXm6bvv2k1fc75aBRojFhucdTQ8KgLP
```

## transfer token
Transfer command transfer token from a managed account to another account.

Params:
- fromAddr: address of the token owner
- tokenAddr: address of the token
- toAddr: transfer target account address
- amount: number of tokens to transfer

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  token transfer |
###### Parameters
`fromAddr`address of the token owner
`tokenAddr`address of the token
`toAddr`transfer target account address
`amount`number of tokens to transfer
###### returns
`transaction hash`
###### Example
```

./box --wallet_dir keyfile token transfer b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu  b1TxsicFLcgZ1HKp22z9QsyBCpqDq5ejP6v  400
```


## get token balance
Get the token balance of an account

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  token transfer |
###### Parameters
`address`the address to query about
`tokenAddr`address of the token

###### returns
`address`
`amount`
###### Example




```

./box token getbalance b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu
```

 
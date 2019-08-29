ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Block Height](#getblockheight)
  * [Get Block Hash](#getblockhash)
  * [Get Block Header](#getblockheader)
  * [Get Block BY Hash](#getBlockByHash)
  * [Get Block BY Height](#getBlockByHeight)
  * [Get Transaction Count BY Hash](#getTxCountByHash)
  * [Get Transaction Count BY Height](#getTxCountByHeight)
  * [Get Transaction BY Hash](#getTxByHash)
  * [Get Transaction BY Height](#getTxByHeight)
  * [Validate Address](#validateaddress)
  * [Sign Message](#signmessage)
  * [Get Balance](#getbalance)
  * [Get NetworkId](#getnetworkid)
* [Wallet Command](#wallet-commands)
  * [New Account](#newaccount)
  * [List Accounts](#listaccounts)
  * [Get Wallet Info](#getwalletinfo)
  * [Dump Wallet](#dumpwallet)
  * [Dump Private Key](#dumpprivkey)
  * [Import Private Key](#importprivkey)
* [Transaction Command](#transaction-commands)
  * [Make Unsigned Transaction](#makeunsignedtx)
  * [Sign Transaction](#signtx)
  * [Create Raw Trasaction](#createrawtx)
  * [Send Raw Transaction](#sendrawtx)
  * [Get Raw Transaction](#getrawtx)
  * [Decode Raw Transaction](#decoderawtx)
  * [Send From](#sendfrom)
  * [Fetch Utxo](#fetchutxos)
  * [View Transaction Detail](#viewtxdetail)
  * [View Block Detail](#viewblockdetail)
  * [Make Unsigned Contract Transaction](#makeunsignedcontracttx)
* [splitaddr](#Split-Address-Commands)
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

## Config
You can insert configuration files from the command line

>--config="./integration_tests/.devconfig/.box-1.yaml"

###### Example
```
./box ctl --config="./integration_tests/.devconfig/.box-1.yaml" getbalance b1n4ffVkctWmXptM6ojVkrA3vsrtyf9nm1e 

```

# control commands

## debug level
Sets the debug level of blockchain server.


| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl debuglevel |
| HTTP | POST |  /v1/ctl/debuglevel |

###### Parameters
`level`  the value of parameter level must be one of the following:  debug|info|warning|error|fatal.
###### returns
none
###### Example



```
SHELL

./box ctl debuglevel info

//response
success
```


```
HTTP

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
SHELL

./box ctl getblockcount

//response
getblockcount called
Current Height:  134

```

```
HTTP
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
SHELL
./box ctl getblockhash 134

//response
getblockhash called
Block hash of height 134 is 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

```

```
HTTP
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
SHELL

./box ctl getblockheader 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

//response

getblockheader called
Block Header of hash 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a is
BlockHeader
Version:	0
PrevBlockHash:	1549bf3d5dcdbf5960abcbfde69216846d3962a0ee8b3486b0392490e0d3c89d
TxsRoot:	69f3acbd7790109ecdaf4bc8b817f3d0c4b36d25515cbf66ee3133ddd61080f1
TimeStamp:	1554107582
Magic:	0
PeriodHash:	0000000000000000000000000000000000000000000000000000000000000000
CandidatesHash:	56944c5d3f98413ef45cf54545538103cc9f298e0575820ad3591376e2e0f65d

```

```
HTTP

http POST http://localhost:19190/v1/ctl/getblockheader block_hash=347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

//response
{
    "code": 0,
    "header": {
        "candidates_hash": "Xfbg4nYTWdMKgnUFjimfzAOBU0VF9Vz0PkGYP11MlFY=",
        "magic": 0,
        "period_hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
        "prev_block_hash": "ncjT4JAkObCGNIvuoGI5bYQWkub9y6tgWb/NXT2/SRU=",
        "time_stamp": "1554107582",
        "txs_root": "8YAQ1t0zMe5mv1xRJW2zxNDzF7jIS6/NnhCQd72s82k=",
        "version": 0
    },
    "message": "ok"
}
```

## getBlockByHash
Returns a block information corresponding to the input hash value

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl getblock |
| HTTP | POST |  /v1/ctl/getblock |

###### Parameters
`block_hash`  or `height` of the block height
###### returns
`blockinfo`
###### Example
```
SHELL
./box ctl getblock 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

//response

getblock called
Block info of hash 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a is
Block
Hash:	922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a
Header:	BlockHeader
--Version:	0
--PrevBlockHash:	1549bf3d5dcdbf5960abcbfde69216846d3962a0ee8b3486b0392490e0d3c89d
--TxsRoot:	69f3acbd7790109ecdaf4bc8b817f3d0c4b36d25515cbf66ee3133ddd61080f1
--TimeStamp:	1554107582
--Magic:	0
--PeriodHash:	0000000000000000000000000000000000000000000000000000000000000000
--CandidatesHash:	56944c5d3f98413ef45cf54545538103cc9f298e0575820ad3591376e2e0f65d
Txs:	Array
--0	:Transaction
--Version:	1
--Vin:	Array
----0	:TxIn
----PrevOutPoint:	OutPoint
------Hash:	0000000000000000000000000000000000000000000000000000000000000000
------Index:	4294967295
----ScriptSig:	0x303138363030
----Sequence:	4294967295
--Vout:	Array
----0	:TxOut
----Value:	5000000000
----ScriptPubKey:	0x3736613931346365383630353637383665333431353533306638636337333966623431346138373433356234623638386163
--Data:	Nil
--Magic:	0
--LockTime:	0
Signature:	0x32306164663863626132386465323462383835393730613865333236376532363437383431333063336362633638396437663531633935323535653735663238353531626536346136663930366664386365323361326135626663373064343436303039343865373761653432363061363635653738323338323464313964313635
IrreversibleInfo:	Nil
Height:	134

```
```
HTTP

//request use block_hash
http post http://localhost:19190/v1/ctl/getblock block_hash=2f0ec14488bb6c134ae0708f7fbb78a5f999f312e4de26e975f7a8879a925fc8

//response

{
    "block": {
        "header": {
            "bloom": "AwAAAAAAAACAAgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "book_keeper": "zoYFZ4bjQVUw+Mxzn7QUqHQ1tLY=",
            "dynasty_hash": "fHd/tzOu2+fbDi7Z+EChiTxTT3J3zXpax4+oAtlyxlM=",
            "gas_used": "21003",
            "height": 6255,
            "internal_txs_root": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "magic": 0,
            "prev_block_hash": "K7wEWHn7lmLr7liQSCnh4vX6MpD8IlWWL5638cQDjKI=",
            "receipt_hash": "9tX788xkikKrTFj5M5iG0mZN96r66phhWLUfbI2H5Qs=",
            "root_hash": "nRRx+TOpKi9cJflYkJTJvIS9RtluX16ys5ZRzX6V3LU=",
            "time_stamp": "1567060624",
            "txs_root": "VBYF1LVQPw4wb2B+u7kRMOMsLZV7ao+6Pmo0ONfEJI4=",
            "utxo_root": "+8lYzgg0nLPVCtyvwBEBlCICfA84a/GRHTmcVz2gk90=",
            "version": 0
        },
        "internal_txs": [],
        "irreversible_info": null,
        "signature": "IHudxpBtDV//mC7CwPhMjAxkGTqzVFkDdcsr1+A9yrAHZC/33Czcw5H0UXFFS5jyOnvOL6uF+FTXZVIw70I1MS4=",
        "txs": [
            {
                "data": {
                    "content": "umECHw==",
                    "type": 1
                },
                "lock_time": "0",
                "magic": 0,
                "version": 1,
                "vin": [
                    {
                        "prev_out_point": {
                            "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                            "index": 4294967295
                        },
                        "script_sig": "AhhvAA==",
                        "sequence": 4294967295
                    }
                ],
                "vout": [
                    {
                        "script_pub_key": "sRTOhgVnhuNBVTD4zHOftBSodDW0thR5XWjrymD85yoe2PtSAz7zl7vIrwhwGAAAAAAAAAgAAAAAAAAAAAgAypo7AAAAAAQAAAAA",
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

##getBlockByHeight

Return block information by the block height

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl   | 
|HTTP | POST | /v1/ctl/getBlockByHeight |

###### Parameters
`height`
###### returns
`blocking`
###### Example

```
HTTP

//request use height

http post http://localhost:19190/v1/ctl/getBlockByHeight height=6255

//response

{
    "block": {
        "header": {
            "bloom": "AwAAAAAAAACAAgAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "book_keeper": "zoYFZ4bjQVUw+Mxzn7QUqHQ1tLY=",
            "dynasty_hash": "fHd/tzOu2+fbDi7Z+EChiTxTT3J3zXpax4+oAtlyxlM=",
            "gas_used": "21003",
            "height": 6255,
            "internal_txs_root": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "magic": 0,
            "prev_block_hash": "K7wEWHn7lmLr7liQSCnh4vX6MpD8IlWWL5638cQDjKI=",
            "receipt_hash": "9tX788xkikKrTFj5M5iG0mZN96r66phhWLUfbI2H5Qs=",
            "root_hash": "nRRx+TOpKi9cJflYkJTJvIS9RtluX16ys5ZRzX6V3LU=",
            "time_stamp": "1567060624",
            "txs_root": "VBYF1LVQPw4wb2B+u7kRMOMsLZV7ao+6Pmo0ONfEJI4=",
            "utxo_root": "+8lYzgg0nLPVCtyvwBEBlCICfA84a/GRHTmcVz2gk90=",
            "version": 0
        },
        "internal_txs": [],
        "irreversible_info": null,
        "signature": "IHudxpBtDV//mC7CwPhMjAxkGTqzVFkDdcsr1+A9yrAHZC/33Czcw5H0UXFFS5jyOnvOL6uF+FTXZVIw70I1MS4=",
        "txs": [
            {
                "data": {
                    "content": "umECHw==",
                    "type": 1
                },
                "lock_time": "0",
                "magic": 0,
                "version": 1,
                "vin": [
                    {
                        "prev_out_point": {
                            "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                            "index": 4294967295
                        },
                        "script_sig": "AhhvAA==",
                        "sequence": 4294967295
                    }
                ],
                "vout": [
                    {
                        "script_pub_key": "sRTOhgVnhuNBVTD4zHOftBSodDW0thR5XWjrymD85yoe2PtSAz7zl7vIrwhwGAAAAAAAAAgAAAAAAAAAAAgAypo7AAAAAAQAAAAA",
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
## getTxCountByHash

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl   | 
| HTTP  | POST | /v1/ctl/block/txCountByHash|

###### Parameters
`block_hash`  
###### returns
`txCountInfo`
###### Example

```
HTTP

//request
http post http://localhost:19190/v1/ctl/block/txCountByHash  block_hash=2f0ec14488bb6c134ae0708f7fbb78a5f999f312e4de26e975f7a8879a925fc8

//response

{
    "code": 0,
    "count": 1,
    "message": "ok"
}

```

## getTxCountByHeight

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | ctl   | 
| HTTP  | POST | /v1/ctl/block/txCountByHeight|

###### Parameters
`height` of the block  
###### returns
`txCountInfo`
###### Example

```
HTTP
 //request

http post http://localhost:19190/v1/ctl/block/txCountByHeight height=6255

//response

{
    "code": 0,
    "count": 1,
    "message": "ok"
}

```

## getTxByHash
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |    |   |
| HTTP | POST |  /v1/ctl/getTxByHash |
###### Parameters
`block_hash`  `index` of the tx
###### returns
`transaction info`
###### Example

```
HTTP

//request 

echo '{"block_hash":"2f0ec14488bb6c134ae0708f7fbb78a5f999f312e4de26e975f7a8879a925fc8","index":0}' | http post http://127.0.0.1:19190/v1/ctl/getTxByHash

//response

{
    "Tx": {
        "data": {
            "content": "umECHw==",
            "type": 1
        },
        "lock_time": "0",
        "magic": 0,
        "version": 1,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                    "index": 4294967295
                },
                "script_sig": "AhhvAA==",
                "sequence": 4294967295
            }
        ],
        "vout": [
            {
                "script_pub_key": "sRTOhgVnhuNBVTD4zHOftBSodDW0thR5XWjrymD85yoe2PtSAz7zl7vIrwhwGAAAAAAAAAgAAAAAAAAAAAgAypo7AAAAAAQAAAAA",
                "value": "5000000000"
            }
        ]
    },
    "code": 0,
    "message": "ok"
}

```

## getTxByHeight
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |    |   |
| HTTP | POST | /v1/ctl/getTxByHeiht |
###### Parameters
`height` of the block  `index` of the tx 
###### returns
`transaction info`
###### Example

```
HTTP

//request

echo '{"height":6255 ,"index":0}' | http post http://127.0.0.1:19190/v1/ctl/getTxByHeight

//response

{
    "Tx": {
        "data": {
            "content": "umECHw==",
            "type": 1
        },
        "lock_time": "0",
        "magic": 0,
        "version": 1,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                    "index": 4294967295
                },
                "script_sig": "AhhvAA==",
                "sequence": 4294967295
            }
        ],
        "vout": [
            {
                "script_pub_key": "sRTOhgVnhuNBVTD4zHOftBSodDW0thR5XWjrymD85yoe2PtSAz7zl7vIrwhwGAAAAAAAAAgAAAAAAAAAAAgAypo7AAAAAAQAAAAA",
                "value": "5000000000"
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

//response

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

//response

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
SHELL
./box ctl getbalance b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

//response
b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz: 99999800

```



```
HTTP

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
http post http://localhost:19190/v1/ctl/getnetwork 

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
## getwalletinfo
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
## dumpwallet
Dump wallet to a file，The file is stored in the root directory of boxd.
 
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | wallet dumpwallet|
###### Parameters
`file name` The format of the file must be .txt
###### returns
`info` Return the exported information
###### Example
```
./box wallet dumpwallet a.txt

//response
All wallets are dumped. 1 successful 10 failed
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
SHELL
./box splitaddr create b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye 1 b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ 2

//response

splitaddr create called
Please Input Your Passphrase
SplitAddr generated: b2TTE1EDPMBZP5NzPJQosij8uzZ9Vxt5EGm
Tx Hash:  b756aa1441a5d2e9678febcdccf14710c8308d12ea7ff320c0c7a2ffb90404aa
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	00a4b19348dc580b2cffd6bdf0a3adb8e9b3fb46e9db7f9d7711d7321ff76a3b
----Index:	1
--ScriptSig:	0x3437333034353032323130306161373630666463336139373562333631393262303566313730323136653331633131653066383666353162363331346566313331313731333161333139303030323230316234613862343738636238313433383366316535353434353761303338326630326331623965613139663231623538373838633236663661626539356361373231303266333261613166666561326633313739343934393734376238363535373934613666616331663235313763316531643934626364376465386135656230333466
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	0
--ScriptPubKey:	0x36613134373835326531396538363831386165393262386361626238303734326663303837656638343836333134653633376132396638343830643039313436346465303033663965306161326463326534643765613031303131343161383137663364363638633339633530393636616564353464653333303230336531653530303030313032
--1	:TxOut
--Value:	99999790
--ScriptPubKey:	0x3736613931343331616434643536353165323830643030626134623265633364393538386539653738323735393838386163
Data:	Nil
Magic:	0
LockTime:	0


```


```
HTTP

echo '{"from":"b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz","addrs":["b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1","b1eS3j8bVa4epiBjvfvw8jnzsN167fjhP8a"],"weights":[1,2],"fee":20}' | http --json localhost:19190/v1/tx/makeunsignedtx/splitaddr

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

## makeunsignedtx

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx created |
| HTTP |  |  /v1/tx/makeunsignedtx |
###### Parameters
`from addr`
`to addrs`
`amounts`
`fee`
###### returns
`txinfo`

###### Example


```
SHELL

./box tx createtx b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m b1dZ8aPQ2UPeYHfGV5hshyswbxRBZQjuz2L,b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1 10,20 10

//response

transaction:  Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	0x32303630323935313333373765343566656435636638343836623736363634383634613831333864316363353234386338343230326561623263383033623534
----Index:	0
--ScriptSig:	Array
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	10
--ScriptPubKey:	0x3736613931343661656163656533333031396333343162313730306465376130343835636531336633643032623938386163
--1	:TxOut
--Value:	20
--ScriptPubKey:	0x3736613931343838366436383732343938393531373439316539326334323061383230613965396435623431643638386163
--2	:TxOut
--Value:	32999999999789970
--ScriptPubKey:	0x3736613931343831363636366233313833343934363866383134366537366534653337353164393337633134636238386163
Data:	Nil
Magic:	0
LockTime:	0
raw transaction:  12240a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b541a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac
rawMsgs:  Array
0	:123f0a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54121976a914816666b318349468f8146e76e4e3751d937c14cb88ac1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac
```
```
HTTP

echo '{"from":"b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz","to":["b1dZ8aPQ2UPeYHfGV5hshyswbxRBZQjuz2L","b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1"],"amounts":[10,20],"fee":10}' | http post http://127.0.0.1:19190/v1/tx/makeunsignedtx

//response

{
    "code": 0,
    "message": "",
    "rawMsgs": [
        "Ej8KIgogIGApUTN35F/tXPhIa3ZmSGSoE40cxSSMhCAuqyyAO1QSGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKwaHQgKEhl2qRRq6s7jMBnDQbFwDeegSFzhPz0CuYisGh0IFBIZdqkUiG1ockmJUXSR6SxCCoIKnp1bQdaIrBokCOL/2eyzqs86Ehl2qRSBZmazGDSUaPgUbnbk43Udk3wUy4is"
    ],
    "tx": {
        "data": null,
        "lock_time": "0",
        "magic": 0,
        "version": 0,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "IGApUTN35F/tXPhIa3ZmSGSoE40cxSSMhCAuqyyAO1Q=",
                    "index": 0
                },
                "script_sig": null,
                "sequence": 0
            }
        ],
        "vout": [
            {
                "script_pub_key": "dqkUaurO4zAZw0GxcA3noEhc4T89ArmIrA==",
                "value": "10"
            },
            {
                "script_pub_key": "dqkUiG1ockmJUXSR6SxCCoIKnp1bQdaIrA==",
                "value": "20"
            },
            {
                "script_pub_key": "dqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
                "value": "32999999999999970"
            }
        ]
    }
}
```
## signtx

You must use the command line " --wallet_dir  keyfile " to configure the file before signing.And the parameter rawtx comes from the result of using the command line input with function makeunsignedtx. 

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx signrawtx |

###### Parameters
`rawtx`
`from address`
`rawMsgs`
###### returns
`txinfo`

###### Example

```
SHELL

./box --wallet_dir keyfile  tx signrawtx 12240a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b541a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac  b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m 123f0a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54121976a914816666b318349468f8146e76e4e3751d937c14cb88ac1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

//response

signrawtx called
Please Input Your Passphrase
Please enter rawmsg for this transaction:
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	543b802cab2e20848c24c51c8d13a8644866766b48f85ced5fe4773351296020
----Index:	0
--ScriptSig:	0x3437333034353032323130306463343263666238333438626231306439313237383036393931323335316537323731633465343734346664306639316465363435316336633232376136663630323230306562663163336663666434376536303961353339653539373639623737653833363930646336323862663234366239636665343963613231353436343862623231303361633539303666333462366631323135306434393934326463643364663462333037313663623738616263396533663665343838653263316632386162386264
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	10
--ScriptPubKey:	0x3736613931343661656163656533333031396333343162313730306465376130343835636531336633643032623938386163
--1	:TxOut
--Value:	20
--ScriptPubKey:	0x3736613931343838366436383732343938393531373439316539326334323061383230613965396435623431643638386163
--2	:TxOut
--Value:	32999999999789970
--ScriptPubKey:	0x3736613931343831363636366233313833343934363866383134366537366534653337353164393337633134636238386163
Data:	Nil
Magic:	0
LockTime:	0
rawtx:  1290010a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54126a473045022100dc42cfb8348bb10d91278069912351e7271c4e4744fd0f91de6451c6c227a6f602200ebf1c3fcfd47e609a539e59769b77e83690dc628bf246b9cfe49ca2154648bb2103ac5906f34b6f12150d49942dcd3df4b30716cb78abc9e3f6e488e2c1f28ab8bd1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

```



## getrawtx

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx getrawtx |

###### Parameters
`txhash`
###### returns
`txinfo`
###### Example

```

SHELL

./box tx getrawtx 65df3e8008ff2280e5207e7d8a2f06e400a242cdd7263e589e6de9c3d597ac28

//response

getrawtx called
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	00273c0ea5c46499fba864befc622030059b6f9d38753e4f8067a3e946146e6d
----Index:	0
--ScriptSig:	0x343633303434303232303661636462343438356239386365366566326435373532333539643934333865646639323764376162623632323032323862303933303965366336336638376330323230346265326636363961653462373834623464356364343466346431373330353161626632353533356634343065363836353735306430373035393038326635383231303337666663636333663261623061613436393066353037643130353535326165346533333834303636313563616463376437643938616264373133666437313061
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	100000000
--ScriptPubKey:	0x3736613931343331616434643536353165323830643030626134623265633364393538386539653738323735393838386163
--1	:TxOut
--Value:	4899999000
--ScriptPubKey:	0x3736613931346365383630353637383665333431353533306638636337333966623431346138373433356234623638386163
Data:	Nil
Magic:	0
LockTime:	0

```

## createrawtx
 Create a raw transaction
 
| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx createrawtx |

###### Parameters
`from` Original sending address

`txid` The hash of the transaction, separated by a comma

`vout` Transaction corresponding index, same amount as txid

`to`  Send address

`amount` The amount of each address corresponding to the amount sent
###### returns
`txstring` Serialized string of unsigned transactions
###### Example
```
./box tx createrawtx b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz 65df3e8008ff2280e5207e7d8a2f06e400a242cdd7263e589e6de9c3d597ac28 1 b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ,b1nYPEQWC34ca2XBBD9moV4FFMJz95inY24 90,30

RESPONSE
createRawTx called
12260a240a2028ac97d5c3e96d9e583e26d7cd42a200e4062f8a7d7e20e58022ff08803edf6510011a1d085a121976a9141a817f3d668c39c50966aed54de330203e1e500088ac1a1d081e121976a914cd7fc20f160f110845359caed7a986ab4bbe266c88ac

```

## sendrawtx
 Send a raw transaction with a hex data string

| Protocol | Method | API |
|----------|--------|-----|
|   SHELL|       |     tx sendrawtx      |
| HTTP | POST |  /v1/tx/sendrawtransaction |

###### Parameters
`tx` a string containing the transaction information in hexadecimal description
###### returns
`txhash` The hash of the transaction
###### Example

```

SHELL

./box tx sendrawtx 1290010a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54126a473045022100dc42cfb8348bb10d91278069912351e7271c4e4744fd0f91de6451c6c227a6f602200ebf1c3fcfd47e609a539e59769b77e83690dc628bf246b9cfe49ca2154648bb2103ac5906f34b6f12150d49942dcd3df4b30716cb78abc9e3f6e488e2c1f28ab8bd1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

//response

sendrawtx called
ffb400570d9d68e043f7c88f640d18ba1e89c608459f684a733edb638adad28e
```
```
HTTP

echo '{"tx":"1291010a240a20fb0905a592bc10702eae7045b2fff1b7bedd9283006575c423e94c41fb0690a710011269463044022001bc88943d5fabfc2e70a241a82c345d04983e4c0802090c5b6432f62e901e74022026467e02d17fd7cef5117ca0d9755eb6b87ee578eed4bcf41cfd62119e83a1042102f32aa1ffea2f31794949747b8655794a6fac1f2517c1e1d94bcd7de8a5eb034f1a1d0855121976a9140569f8bbea56d19ec38aa4fdfecba1cfc6db4c9288ac1a1f08e8ac15121976a91431ad4d5651e280d00ba4b2ec3d9588e9e782759888ac"}' | http post localhost:19190/v1/tx/sendrawtransaction

RESPONSE

{
    "code": 0,
    "hash": "e3ae5d03582f6c92ab209f6e8ef796a20607b2e0b8d737b049a66c3769d9dd69",
    "message": "success"
}


```


## decoderawtx
Convert the bytecode of the transaction to the transaction details

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  | tx decoderawtx |

###### Parameters
`txstring` Serialized string of unsigned transactions
###### returns
`txdetail` Deserialized transaction details
###### Example
```
./box tx decoderawtx 12260a240a2028ac97d5c3e96d9e583e26d7cd42a200e4062f8a7d7e20e58022ff08803edf6510011a1d085a121976a9141a817f3d668c39c50966aed54de330203e1e500088ac1a1d081e121976a914cd7fc20f160f110845359caed7a986ab4bbe266c88ac

RESPONSE

decoderawtx called
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	65df3e8008ff2280e5207e7d8a2f06e400a242cdd7263e589e6de9c3d597ac28
----Index:	1
--ScriptSig:	Array
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	90
--ScriptPubKey:	0x3736613931343161383137663364363638633339633530393636616564353464653333303230336531653530303038386163
--1	:TxOut
--Value:	30
--ScriptPubKey:	0x3736613931346364376663323066313630663131303834353335396361656437613938366162346262653236366338386163
Data:	Nil
Magic:	0
LockTime:	0

```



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
SHELL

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

## fetchutxos


| Protocol | Method | API |
|----------|--------|-----|
| HTTP | v1/tx/fetchutxos |

###### Parameters
`adddr`
`amount`
`token_hash`
`token_index`
###### returns
`utxos`
###### Example
```
HTTP

echo '{"addr":"b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz","amount":10,"token_hash":"","token_index":1}'| http post localhost:19190/v1/tx/fetchutxos


RESPONSE

{
    "code": 0,
    "message": "ok",
    "utxos": [
        {
            "block_height": 9097,
            "is_coinbase": false,
            "is_spent": false,
            "out_point": {
                "hash": "4JOA0prUaV7A1ji5vHCEaWF73wOYYXBaWMHrvC2h9o0=",
                "index": 1
            },
            "tx_out": {
                "script_pub_key": "dqkUMa1NVlHigNALpLLsPZWI6eeCdZiIrA==",
                "value": "449895"
            }
        }
    ]
}

```



## viewtxdetail

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |    |  tx viewtxdetail |
| HTTP | POST |  /v1/tx/detail |
###### Parameters
`transaction hash` 
###### returns
`transaction info`
###### Example


```
SHELL

./box tx viewtxdetail 7a13a3fcfc74f2cc92339f68ed3d71b93c15dff3e0faf39bcb78918dca49d9c2

//response
getrawtx called
Transaction
Version:	1
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	0000000000000000000000000000000000000000000000000000000000000000
----Index:	4294967295
--ScriptSig:	0x303136343030
--Sequence:	4294967295
Vout:	Array
--0	:TxOut
--Value:	5000000000
--ScriptPubKey:	0x623131346365383630353637383665333431353533306638636337333966623431346138373433356234623631343739356436386562636136306663653732613165643866623532303333656633393762626338616630383635303030303030303030303030303030383030303030303030303030303030303030383030636139613362303030303030303030343030303030303030
Data:	Data
--Type:	1
--Content:	0x6261363130323166
Magic:	0
LockTime:	0
```

```
HTTP

echo '{"hash":"7a13a3fcfc74f2cc92339f68ed3d71b93c15dff3e0faf39bcb78918dca49d9c2"}' | http POST http://127.0.0.1:19190/v1/tx/detail

//response
{
    "block_height": 100,
    "block_time": "1566961321",
    "code": 0,
    "detail": {
        "hash": "7a13a3fcfc74f2cc92339f68ed3d71b93c15dff3e0faf39bcb78918dca49d9c2",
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
                "addr": "b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk",
                "contract_info": {
                    "data": "ba61021f",
                    "failed": false,
                    "fee": 0,
                    "gas_limit": "1000000000",
                    "gas_price": "0",
                    "gas_used": "21003",
                    "logs": [
                        {
                            "address": "b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk",
                            "block_hash": "f359abcfaecedf6e0e348c0d3d0d4774f3e693f6211166a3cdae4a9b08dfe7b2",
                            "block_number": "100",
                            "data": "000000000000000000000000ce86056786e3415530f8cc739fb414a87435b4b6000000000000000000000000000000000000000000000000000000012a05f200",
                            "index": 0,
                            "removed": false,
                            "topics": [
                                "7aaa74e406a2cb9e060fd22ca236d3bd8f7eb405be960c42d6bf498581c10722"
                            ],
                            "tx_hash": "c2d949ca8d9178cb9bf3fae0f3df153cb9713ded689f3392ccf274fcfca3137a",
                            "tx_index": 0
                        }
                    ],
                    "nonce": "101"
                },
                "script_disasm": "OP_CONTRACT ce86056786e3415530f8cc739fb414a87435b4b6 795d68ebca60fce72a1ed8fb52033ef397bbc8af 6500000000000000 0000000000000000 00ca9a3b00000000 00000000",
                "script_pub_key": "b114ce86056786e3415530f8cc739fb414a87435b4b614795d68ebca60fce72a1ed8fb52033ef397bbc8af0865000000000000000800000000000000000800ca9a3b000000000400000000",
                "type": "contract_call",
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
| SHELL |    |  tx viewblockdetail |
| HTTP | POST |  /v1/block/detail |
###### Parameters
`block hash` 
###### returns
`block info`
###### Example


```
SHELL

./box tx  viewblockdetail  cdf0f9edc9f71480ef88b5031127d8344d160da45016a85adaad9210ff27cd14

//response
getBlockDetail called
Block
Hash:	cdf0f9edc9f71480ef88b5031127d8344d160da45016a85adaad9210ff27cd14
Header:	BlockHeader
--Version:	0
--PrevBlockHash:	61fec09b2b03a87345a836b5fa60feaaad047e7b8b5009deed8345b3b897a8d9
--TxsRoot:	8fac9ab883d4f90979603e43f102b48291ae37d12b63524ee1233bdaa4771753
--InternalTxsRoot:	0000000000000000000000000000000000000000000000000000000000000000
--UtxoRoot:	1936582307c8ba032ff90f90cf766e89fddec3923f3b49202de14c3ea5ed5443
--ReceiptHash:	ee3103b210294c89e5bc4c0aace4e11605b95d13a4ef8ad490756b8f3ffb2d65
--TimeStamp:	1566991503
--Magic:	0
--RootHash:	b4d6593165ad717e379f129d6c54d360cb95432617c001026a19acc81faed61e
--DynastyHash:	53c672d902a88fc75a7acd77724f533c89a140f8d92e0edbe7dbae33b77f777c
--Height:	3558
--GasUsed:	21003
--BookKeeper:	b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o
--Bloom:	filter
Txs:	Array
--0	:Transaction
--Version:	1
--Vin:	Array
----0	:TxIn
----PrevOutPoint:	OutPoint
------Hash:	0000000000000000000000000000000000000000000000000000000000000000
------Index:	4294967295
----ScriptSig:	0x3032306465363030
----Sequence:	4294967295
--Vout:	Array
----0	:TxOut
----Value:	5000000000
----ScriptPubKey:	0x623131346365383630353637383665333431353533306638636337333966623431346138373433356234623631343739356436386562636136306663653732613165643866623532303333656633393762626338616630386537306430303030303030303030303030383030303030303030303030303030303030383030636139613362303030303030303030343030303030303030
--Data:	Data
----Type:	1
----Content:	0x6261363130323166
--Magic:	0
--LockTime:	0
InternalTxs:	Array
Signature:	0x32303739613761326632313339333762353635636232363737396163643130393233313563373036623131383735613062663732636262656530653434333436373033313434663265306165313637626137623765343733646563313138663565386162303333366633376263653537613933383238303161623564323761323561
IrreversibleInfo:	Nil
```

```
HTTP

echo '{"hash":"cdf0f9edc9f71480ef88b5031127d8344d160da45016a85adaad9210ff27cd14"}' | http POST localhost:19190/v1/block/detail

//response
{
    "code": 0,
    "detail": {
        "coin_base": "b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o",
        "confirmed": false,
        "hash": "cdf0f9edc9f71480ef88b5031127d8344d160da45016a85adaad9210ff27cd14",
        "height": 3558,
        "internal_txs": [],
        "prev_block_hash": "61fec09b2b03a87345a836b5fa60feaaad047e7b8b5009deed8345b3b897a8d9",
        "signature": "2079a7a2f213937b565cb26779acd1092315c706b11875a0bf72cbbee0e44346703144f2e0ae167ba7b7e473dec118f5e8ab0336f37bce57a9382801ab5d27a25a",
        "size": 768,
        "time_stamp": "1566991503",
        "txs": [
            {
                "hash": "8fac9ab883d4f90979603e43f102b48291ae37d12b63524ee1233bdaa4771753",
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
                        "addr": "b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk",
                        "contract_info": {
                            "data": "ba61021f",
                            "failed": false,
                            "fee": 0,
                            "gas_limit": "1000000000",
                            "gas_price": "0",
                            "gas_used": "21003",
                            "logs": [
                                {
                                    "address": "b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk",
                                    "block_hash": "14cd27ff1092adda5aa81650a40d164d34d8271103b588ef8014f7c9edf9f0cd",
                                    "block_number": "3558",
                                    "data": "000000000000000000000000ce86056786e3415530f8cc739fb414a87435b4b6000000000000000000000000000000000000000000000000000000012a05f200",
                                    "index": 0,
                                    "removed": false,
                                    "topics": [
                                        "7aaa74e406a2cb9e060fd22ca236d3bd8f7eb405be960c42d6bf498581c10722"
                                    ],
                                    "tx_hash": "531777a4da3b23e14e52632bd137ae9182b402f1433e607909f9d483b89aac8f",
                                    "tx_index": 0
                                }
                            ],
                            "nonce": "3559"
                        },
                        "script_disasm": "OP_CONTRACT ce86056786e3415530f8cc739fb414a87435b4b6 795d68ebca60fce72a1ed8fb52033ef397bbc8af e70d000000000000 0000000000000000 00ca9a3b00000000 00000000",
                        "script_pub_key": "b114ce86056786e3415530f8cc739fb414a87435b4b614795d68ebca60fce72a1ed8fb52033ef397bbc8af08e70d0000000000000800000000000000000800ca9a3b000000000400000000",
                        "type": "contract_call",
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

## makeunsignedcontracttx

This interface can be used to deploy and call contracts

| Protocol | Method | API |
|----------|--------|-----|
| HTTP |  | /v1/tx/makeunsignedtx/contract  |
###### Parameters
`from` The address used to send the transaction

`to`  This item is empty when the contract is being deployed. This is the contract address when the contract is being called.

`amount` 

`gas_price` 

`gas_limit`

`nonce` The order in which the contract is executed must be from the beginning and in order

`is_deployed`If the contract is being deployed this item is true, the calling contract is false

`data` Encoded contract source code

###### returns
`txinfo`
`rawMsgs`
`contract address` 
###### Example
`Deploy:` 
```
echo '{"from":"","to":"","amount": ,"gas_price": ,"gas_limit": ,"nonce": ,"is_deploy": ,"data":"" }'|  http post http://localhost:19110/v1/tx/makeunsignedtx/contract
```
```
echo '{"from":"b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m","to":"","amount":10000,"gas_price":2,"gas_limit":100000,"nonce":1,"is_deploy":true,"data":"608060405260f7806100126000396000f3fe6080604052600436106039576000357c0100000000000000000000000000000000000000000000000000000000900480632e1a7d4d14603b575b005b348015604657600080fd5b50607060048036036020811015605b57600080fd5b81019080803590602001909291905050506072565b005b6127108111151515608257600080fd5b3373ffffffffffffffffffffffffffffffffffffffff166108fc829081150290604051600060405180830381858888f1935050505015801560c7573d6000803e3d6000fd5b505056fea165627a7a7230582041951f9857bb67cda6bccbb59f6fdbf38eeddc244530e577d8cad6194941d38c0029" }'|  http post http://localhost:19110/v1/tx/makeunsignedtx/contract

//response
{
    "code": 0,
    "contract_addr": "b5nknz56bVCFshSvP16TZdTE32oE6oTDL5Q",
    "message": "success",
    "rawMsgs": [
        "Ej8KIgogIGApUTN35F/tXPhIa3ZmSGSoE40cxSSMhCAuqyyAO1QSGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKwatgIIkE4SsAKxFAAAAAAAAAAAAAAAAAAAAAAAAAAAAQEBAgMBhqAATQkBYIBgQFJg94BhABJgADlgAPP+YIBgQFJgBDYQYDlXYAA1fAEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAkASAYy4afU0UYDtXWwBbNIAVYEZXYACA/VtQYHBgBIA2A2AggRAVYFtXYACA/VuBAZCAgDWQYCABkJKRkFBQUGByVlsAW2EnEIERFRUVYIJXYACA/Vszc///////////////////////////FmEI/IKQgRUCkGBAUWAAYEBRgIMDgYWIiPGTUFBQUBWAFWDHVz1gAIA+PWAA/VtQUFb+oWVienpyMFggQZUfmFe7Z82mvMu1n2/b847t3CRFMOV32MrWGUlB04wAKQToSyg8GiQIsJfN7LOqzzoSGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKw="
    ],
    "tx": {
        "data": null,
        "lock_time": "0",
        "magic": 0,
        "version": 0,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "IGApUTN35F/tXPhIa3ZmSGSoE40cxSSMhCAuqyyAO1Q=",
                    "index": 0
                },
                "script_sig": null,
                "sequence": 0
            }
        ],
        "vout": [
            {
                "script_pub_key": "sRQAAAAAAAAAAAAAAAAAAAAAAAAAAAEBAQIDAYagAE0JAWCAYEBSYPeAYQASYAA5YADz/mCAYEBSYAQ2EGA5V2AANXwBAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAJAEgGMuGn1NFGA7V1sAWzSAFWBGV2AAgP1bUGBwYASANgNgIIEQFWBbV2AAgP1bgQGQgIA1kGAgAZCSkZBQUFBgclZbAFthJxCBERUVFWCCV2AAgP1bM3P//////////////////////////xZhCPyCkIEVApBgQFFgAGBAUYCDA4GFiIjxk1BQUFAVgBVgx1c9YACAPj1gAP1bUFBW/qFlYnp6cjBYIEGVH5hXu2fNprzLtZ9v2/OO7dwkRTDld9jK1hlJQdOMACkE6EsoPA==",
                "value": "10000"
            },
            {
                "script_pub_key": "dqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
                "value": "32999999999790000"
            }
        ]
    }
}


```
`Call: `
```
echo '{"from":"b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m","to":"b5nknz56bVCFshSvP16TZdTE32oE6oTDL5Q","amount":10000,"gas_price":2,"gas_limit":100000,"nonce":3,"is_deploy":false,"data":"2e1a7d4d00000000000000000000000000000000000000000000000000000000000007d0" }'|  http post http://localhost:19110/v1/tx/makeunsignedtx/contract

//response

{
    "code": 0,
    "contract_addr": "",
    "message": "success",
    "rawMsgs": [
        "Ej8KIgogoEpT8xE2A4H1SE+SRHLnAdvTNCpFvtlj+GMEbD4scsASGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKwSJAoiCiCBzEumHxhsjTs/1wPsD/glRVltBFoQCUI88eYdYrOOgBImCiQKIFw8TPRcDaF0CQ4gQUtum1cJ3sVz+YLCH3H3qn38C6e+EAESJgokCiCnTS4ilMWIcC7hd7/ow9pfd/Ssmm27dX5x2jnjd62okhABGk4IkE4SSbEUwLXCYajOXRvRBNqLgNmU8R+9m3UBAwECAwGGoAAkLhp9TQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAfQBMZGiu4aJAiYh8Xss6rPOhIZdqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
        "EiQKIgogoEpT8xE2A4H1SE+SRHLnAdvTNCpFvtlj+GMEbD4scsASPwoiCiCBzEumHxhsjTs/1wPsD/glRVltBFoQCUI88eYdYrOOgBIZdqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrBImCiQKIFw8TPRcDaF0CQ4gQUtum1cJ3sVz+YLCH3H3qn38C6e+EAESJgokCiCnTS4ilMWIcC7hd7/ow9pfd/Ssmm27dX5x2jnjd62okhABGk4IkE4SSbEUwLXCYajOXRvRBNqLgNmU8R+9m3UBAwECAwGGoAAkLhp9TQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAfQBMZGiu4aJAiYh8Xss6rPOhIZdqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
        "EiQKIgogoEpT8xE2A4H1SE+SRHLnAdvTNCpFvtlj+GMEbD4scsASJAoiCiCBzEumHxhsjTs/1wPsD/glRVltBFoQCUI88eYdYrOOgBJBCiQKIFw8TPRcDaF0CQ4gQUtum1cJ3sVz+YLCH3H3qn38C6e+EAESGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKwSJgokCiCnTS4ilMWIcC7hd7/ow9pfd/Ssmm27dX5x2jnjd62okhABGk4IkE4SSbEUwLXCYajOXRvRBNqLgNmU8R+9m3UBAwECAwGGoAAkLhp9TQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAfQBMZGiu4aJAiYh8Xss6rPOhIZdqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
        "EiQKIgogoEpT8xE2A4H1SE+SRHLnAdvTNCpFvtlj+GMEbD4scsASJAoiCiCBzEumHxhsjTs/1wPsD/glRVltBFoQCUI88eYdYrOOgBImCiQKIFw8TPRcDaF0CQ4gQUtum1cJ3sVz+YLCH3H3qn38C6e+EAESQQokCiCnTS4ilMWIcC7hd7/ow9pfd/Ssmm27dX5x2jnjd62okhABEhl2qRSBZmazGDSUaPgUbnbk43Udk3wUy4isGk4IkE4SSbEUwLXCYajOXRvRBNqLgNmU8R+9m3UBAwECAwGGoAAkLhp9TQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAfQBMZGiu4aJAiYh8Xss6rPOhIZdqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA=="
    ],
    "tx": {
        "data": null,
        "lock_time": "0",
        "magic": 0,
        "version": 0,
        "vin": [
            {
                "prev_out_point": {
                    "hash": "oEpT8xE2A4H1SE+SRHLnAdvTNCpFvtlj+GMEbD4scsA=",
                    "index": 0
                },
                "script_sig": null,
                "sequence": 0
            },
            {
                "prev_out_point": {
                    "hash": "gcxLph8YbI07P9cD7A/4JUVZbQRaEAlCPPHmHWKzjoA=",
                    "index": 0
                },
                "script_sig": null,
                "sequence": 0
            },
            {
                "prev_out_point": {
                    "hash": "XDxM9FwNoXQJDiBBS26bVwnexXP5gsIfcfeqffwLp74=",
                    "index": 1
                },
                "script_sig": null,
                "sequence": 0
            },
            {
                "prev_out_point": {
                    "hash": "p00uIpTFiHAu4Xe/6MPaX3f0rJptu3V+cdo543etqJI=",
                    "index": 1
                },
                "script_sig": null,
                "sequence": 0
            }
        ],
        "vout": [
            {
                "script_pub_key": "sRTAtcJhqM5dG9EE2ouA2ZTxH72bdQEDAQIDAYagACQuGn1NAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB9AExkaK7g==",
                "value": "10000"
            },
            {
                "script_pub_key": "dqkUgWZmsxg0lGj4FG525ON1HZN8FMuIrA==",
                "value": "32999999999656856"
            }
        ]
    }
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

`decimals`decimals of token amount，decimals must be less than 8

###### returns
`token address`
###### Example




```
SHELL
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
SHELL

./box --wallet_dir keyfile token transfer b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu  b1TxsicFLcgZ1HKp22z9QsyBCpqDq5ejP6v  400
```


## get token balance
Get the token balance of an account

| Protocol | Method | API |
|----------|--------|-----|
| HTTP |  POST |  /v1/tx/gettokenbalance |
###### Parameters
`token address`
`token hash`
`token index`

###### returns
`balance`
###### Example
```
HTTP

echo '{"addr":["6YKdG2aRZdpHBktxTE2ka37CH29P5CKy5XTBY3PYWknLUczpK7M"],"token_hash":"b365f282520a53717665fcfb32fc8db549961447b90e40f919107a1b6d8aa48f","token_index":1}'| http post localhost:19190/v1/tx/gettokenbalance

```

 
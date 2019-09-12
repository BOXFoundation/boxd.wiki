ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Node Info](#getNodeInfo)
  * [Get Peer ID](#getPeerID)
  * [Get NetworkId](#getnetworkid)
  * [Get Block Information](#GetBlockInformation)
    * [Get Block Height](#getblockheight)
    * [Get Block Hash](#getblockhash)
    * [Get Block Header](#getblockheader)
    * [Get Block BY Hash](#getBlockByHash)
    * [Get Block BY Height](#getBlockByHeight)
    * [View Block Detail](#viewblockdetail)
* [Wallet Command](#wallet-commands)
  * [New Account](#newaccount)
  * [List Accounts](#listaccounts)
  * [Get Wallet Info](#getwalletinfo)
  * [Validate Address](#validateaddress)
  * [Sign Message](#signmessage)
  * [Get Balance](#getbalance)
  * [Dump Wallet](#dumpwallet)
  * [Dump Private Key](#dumpprivkey)
  * [Import Private Key](#importprivkey)
* [Transaction Command](#transaction-commands)
  * [Make Unsigned Transaction](#makeunsignedtx-process)
    * [Make Unsigned Transaction](#makeunsignedtx)
    * [Sign Transaction](#signtx)
    * [Send Raw Transaction](#sendrawtx)
    * [Get Raw Transaction](#getrawtx)
    * [Decode Raw Transaction](#decoderawtx)
    * [Send From](#sendfrom)
  * [Make Unsigned Contract Transaction](#makeunsignedcontracttx-process)
    * [Deploy Contract](#deployContract)
    * [Import ABI](#importAbi)
    * [Encode Method](#encodeMethod)
    * [Call Contract](#callContract)
    * [Get Logs](#getlogs)
    * [Get Storage At](#getStorageAt)
    * [Get Code](#getCode)
    * [Get Estimate Gas](#getEstimateGas)
  * [Make Unsigned SplitAddr Transaction](#makeUnsignedSplitAddrTx)
    * [create](#create)
  * [Make Unsigned Token Transaction](#makeUnsignedTokenTx)
    * [Issue Token](#issue-token)
    * [Transfer Token](#transfer-token)
    * [Get Token Balance](#get-token-balance)
  * [Make Unsigned Token Transfer Transaction](#makeUnsignedTokenTransfer)
  * [Make Unsigned Combine Transaction](#makeUnsignedCombineTx)
  * [Get Transaction Information](#getTransactionInformation)
    * [Get Transaction Count BY Hash](#getTxCountByHash)
    * [Get Transaction Count BY Height](#getTxCountByHeight)    
    * [Get Transaction BY Hash](#getTxByHash)
    * [Get Transaction BY Height](#getTxByHeight)
    * [View Transaction Detail](#viewtxdetail)
    * [Fetch Utxo](#fetchutxos) 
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

###### API
`ctl debuglevel`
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
## getNodeInfo

 Return nodes informations

| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST |  /v1/ctl/getnodeinfo |

###### Parameters

###### returns
`nodes`
###### Examples
```
HTTP

//request

http POST http://127.0.0.1:19110/v1/ctl/getnodeinfo

//response

{
    "nodes": [
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19119",
                "/ip4/127.0.0.1/tcp/19119",
                "/p2p-circuit"
            ],
            "id": "12D3KooWGgHsb5HdJUUhaSC5BSSHmuE1esTXT1W1XX5hibtraoGb",
            "ttl": "2562047h45m8.873645806s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19189",
                "/ip4/127.0.0.1/tcp/19189",
                "/p2p-circuit"
            ],
            "id": "12D3KooWKPRAK7vBBrVv9szEin55kBnJEEuHG4gDTQEM72ByZDpA",
            "ttl": "2562047h45m21.051601807s"
        },
        {
            "addrs": [
                "/p2p-circuit",
                "/ip4/127.0.0.1/tcp/19159",
                "/ip4/192.168.21.76/tcp/19159"
            ],
            "id": "12D3KooWQSaxCgbWakLcU69f4gmNFMszwhyHbwx4xPAhV7erDC2P",
            "ttl": "2562047h45m12.437320807s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19179",
                "/ip4/127.0.0.1/tcp/19179",
                "/p2p-circuit"
            ],
            "id": "12D3KooWSdXLNeoRQQ2a7yiS6xLpTn3LdCr8B8fqPz94Bbi7itsi",
            "ttl": "2562047h45m20.766078807s"
        },
        {
            "addrs": [
                "/ip4/127.0.0.1/tcp/19169",
                "/ip4/192.168.21.76/tcp/19169",
                "/p2p-circuit"
            ],
            "id": "12D3KooWRHVAwymCVcA8jqyjpP3r3HBkCW2q5AZRTBvtaungzFSJ",
            "ttl": "2562047h45m12.286544807s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19139",
                "/ip4/127.0.0.1/tcp/19139",
                "/p2p-circuit"
            ],
            "id": "12D3KooW9zwdCPaaHarsJ9H2boX6KbnTDGsx3WN6G1onHB8zjvqQ",
            "ttl": "2562047h45m7.549583806s"
        },
        {
            "addrs": [
                "/ip4/127.0.0.1/tcp/19089",
                "/p2p-circuit",
                "/ip4/192.168.21.76/tcp/19089"
            ],
            "id": "12D3KooWBmHH8CfTfJ969aN6DxU1MQWBFGU7KxxRB3TYSrbz85oe",
            "ttl": "2562047h45m9.039597806s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19109",
                "/p2p-circuit",
                "/ip4/127.0.0.1/tcp/19109"
            ],
            "id": "12D3KooWLb1mAnZZ6Fu9fu4moLxF6jyaAGmktWQqik8Ue2cELzt6",
            "ttl": "2562047h45m8.760585806s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19149",
                "/ip4/127.0.0.1/tcp/19149",
                "/p2p-circuit"
            ],
            "id": "12D3KooWNcJQzHaNpW5vZDQbTcoLXVCyGS755hTpendGzb5Hqtcu",
            "ttl": "2562047h45m20.966277807s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19099",
                "/ip4/127.0.0.1/tcp/19099",
                "/p2p-circuit"
            ],
            "id": "12D3KooWPZNzuty367uyowvqcYkCoRQwyHwKo5Fp5BR32qvGHZQj",
            "ttl": "2562047h45m8.921170806s"
        },
        {
            "addrs": [
                "/ip4/192.168.21.76/tcp/19129",
                "/ip4/127.0.0.1/tcp/19129",
                "/p2p-circuit"
            ],
            "id": "12D3KooWQiFFfDt8mBvgPdZgfJ8oktMhvx6PmB2z5ovG3Dm4xRMq",
            "ttl": "2562047h45m8.798049806s"
        }
    ]
}

```

## getPeerID

 Return peer ID informations

| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST |  /v1/p2p/id |

###### Parameters

###### returns
`peerID`
###### Examples

```
HTTP

//request

 http POST http://127.0.0.1:19190/v1/ctl/getnodeinfo

//response

{
    "code": 0,
    "message": "",
    "peerid": "12D3KooWFQ2naj8XZUVyGhFzBTEMrMc6emiCEDKLjaJMsK7p8Cza"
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


## makeunsignedtx

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx created |
| HTTP |  |  /v1/tx/makeunsignedtx |
###### Parameters
`from addr`
`to addrs`
`amounts`
###### returns
`txinfo`

###### Example


```
SHELL

./box tx createtx b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m b1dZ8aPQ2UPeYHfGV5hshyswbxRBZQjuz2L,b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1 10,20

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
--Value:	32999999998949970
--ScriptPubKey:	0x3736613931343831363636366233313833343934363866383134366537366534653337353164393337633134636238386163
Data:	Nil
Magic:	0
LockTime:	0
raw transaction:  12240a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b541a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a2408d2f499ecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac
rawMsgs:  Array
0	:123f0a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54121976a914816666b318349468f8146e76e4e3751d937c14cb88ac1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a2408d2f499ecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac
```
```
HTTP

echo '{"from":"b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m","to":["b1dZ8aPQ2UPeYHfGV5hshyswbxRBZQjuz2L","b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1"],"amounts":[10,20]}' | http post http://127.0.0.1:19190/v1/tx/makeunsignedtx

//response

{
    "code": 0,
    "message": "",
    "rawMsgs": [
        "Ej8KIgogIGApUTN35F/tXPhIa3ZmSGSoE40cxSSMhCAuqyyAO1QSGXapFIFmZrMYNJRo+BRuduTjdR2TfBTLiKwaHQgKEhl2qRRq6s7jMBnDQbFwDeegSFzhPz0CuYisGh0IFBIZdqkUiG1ockmJUXSR6SxCCoIKnp1bQdaIrBokCNL0meyzqs86Ehl2qRSBZmazGDSUaPgUbnbk43Udk3wUy4is"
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
                "value": "32999999998949970"
            }
        ]
    }
}
```
## signtx

You must use the command line " --wallet_dir  keyfile " to configure the file before signing. If you don't configure this ,it will report an error .Error :"account for b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m not initialled"
And the parameter rawtx comes from the result of using the command line input with function makeunsignedtx. 

| Protocol | Method | API |
|----------|--------|-----|
| SHELL |  |  tx signrawtx |

###### Parameters
`addr` : from address
`rawtx`:raw transaction is given by serializing a transaction 
###### returns
`txinfo`

###### Example

```
SHELL

./box --wallet_dir keyfile tx signrawtx b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m 12240a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b541a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a2408d2f499ecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

//response

signrawtx called
Please Input Your Passphrase
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	543b802cab2e20848c24c51c8d13a8644866766b48f85ced5fe4773351296020
----Index:	0
--ScriptSig:	0x3437333034353032323130306432626433653738373961316430613864393833663531333533656134316663616437653434383531643762653864343833666236663966303164666561323730323230313439316333333361623633643065633039613366376630343533623865666432363039333032313835643630373630393362366330373639396462333338313231303361633539303666333462366631323135306434393934326463643364663462333037313663623738616263396533663665343838653263316632386162386264
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	10
--ScriptPubKey:	0x3736613931343661656163656533333031396333343162313730306465376130343835636531336633643032623938386163
--1	:TxOut
--Value:	20
--ScriptPubKey:	0x3736613931343838366436383732343938393531373439316539326334323061383230613965396435623431643638386163
--2	:TxOut
--Value:	32999999998949970
--ScriptPubKey:	0x3736613931343831363636366233313833343934363866383134366537366534653337353164393337633134636238386163
Data:	Nil
Magic:	0
LockTime:	0
rawtx:  1290010a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54126a473045022100d2bd3e7879a1d0a8d983f51353ea41fcad7e44851d7be8d483fb6f9f01dfea2702201491c333ab63d0ec09a3f7f0453b8efd2609302185d6076093b6c07699db33812103ac5906f34b6f12150d49942dcd3df4b30716cb78abc9e3f6e488e2c1f28ab8bd1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a2408d2f499ecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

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
echo '{"from":"","to":"","amount": ,"gas_limit": ,"nonce": ,"is_deploy": ,"data":"" }'|  http post http://localhost:19110/v1/tx/makeunsignedtx/contract
```
```
echo '{"from":"b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m","to":"","amount":10000,"gas_limit":100000,"nonce":1,"is_deploy":true,"data":"608060405260f7806100126000396000f3fe6080604052600436106039576000357c0100000000000000000000000000000000000000000000000000000000900480632e1a7d4d14603b575b005b348015604657600080fd5b50607060048036036020811015605b57600080fd5b81019080803590602001909291905050506072565b005b6127108111151515608257600080fd5b3373ffffffffffffffffffffffffffffffffffffffff166108fc829081150290604051600060405180830381858888f1935050505015801560c7573d6000803e3d6000fd5b505056fea165627a7a7230582041951f9857bb67cda6bccbb59f6fdbf38eeddc244530e577d8cad6194941d38c0029" }'|  http post http://localhost:19110/v1/tx/makeunsignedtx/contract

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

###### Example
`deploy`
```

//request

./box --wallet_dir keyfile  contract deploy b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m 0 1000000 4 608060405234801561001057600080fd5b50336000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555061042d806100606000396000f3fe608060405234801561001057600080fd5b506004361061004c5760003560e01c8063075461721461005157806327e235e31461009b57806340c10f19146100f3578063d0679d3414610141575b600080fd5b61005961018f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b6100dd600480360360208110156100b157600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff1690602001909291905050506101b4565b6040518082815260200191505060405180910390f35b61013f6004803603604081101561010957600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803590602001909291905050506101cc565b005b61018d6004803603604081101561015757600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190505050610277565b005b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60016020528060005260406000206000915090505481565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161461022557610273565b80600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055505b5050565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205410156102c3576103fd565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000828254039250508190555080600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055507f3990db2d31862302a685e8086b5755072a6e2b5b780af1ee81ece35ee3cd3345338383604051808473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001828152602001935050505060405180910390a15b505056fea165627a7a72305820d4ff0436c11bf91157f3e014c548d6882bebfa6238aa6cbb2806c2abc271f4470029
Please Input Your Passphrase

//response

successful deployment,transaction hash:  729bf4dcfcf002afb77ff43e8910ffd3c759e85efcfe7682e4328f5f85352612
contract address:  b5YQtbybZWcwq89ZLv7wJHCfi9R2rqva8QQ
```

`call`
need threes steps

`No1.importabi`
```

//request

./box contract importabi b5YQtbybZWcwq89ZLv7wJHCfi9R2rqva8QQ vm/test/coin_sol_Coin.abi

//response
```
`No.2 encode`

```

//request

./box contract encode b5YQtbybZWcwq89ZLv7wJHCfi9R2rqva8QQ minter

//response

07546172
```
`No.3 call contract`
```

//request

./box --wallet_dir keyfile  contract send b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m b5kcrqGMZZ8yrxYs8TcGuv9wqvBFYHBmDTd 0 1000000 2 07546172

//response

transaction hash:  1a92a762cfb67e7371fb56440b4cb922c624852b1a936230259d3ee1a9221d8f
```

## getlogs

This interface can be used to view estimate gas

|  Protocol | Method | API |
|-----------|--------|-----|
| SHELL  |   |  contract getlogs |
| HTTP   | POST | /v1/contract/estimateGas|


###### Parameters
`hash` The hash of block ,which you want to learn 

`from`  the height of block 

`to` the height of block

`address` 
 
`topics` the log

###### returns

`logs`

###### Example

```
//request

./box contract getlogs 1a92a762cfb67e7371fb56440b4cb922c624852b1a936230259d3ee1a9221d8f  200 210 b5kcrqGMZZ8yrxYs8TcGuv9wqvBFYHBmDTd  07546172

//response

getLogs called
Successful, log information: []
```



## getEstimateGas

This interface can be used to view estimate gas

|  Protocol | Method | API |
|-----------|--------|-----|
| SHELL  |   |   |
| HTTP   | POST | /v1/contract/estimateGas|


###### Parameters
`from` The address used to send the transaction
`to`  to address
`data` Encoded contract source code
`height` the height of the block obtained the tx 
`timeout` timeout is 0 by default

###### returns

`estimate gas`

###### Example

```
HTTP

//requese

echo '{"from":"b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o","to":"b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk","data":"ba61021f","height":25,"timeout":0}'

//response

{
    "code": 0,
    "gas": 21003,
    "message": ""
}

```
## getStorageAt

Returns the value from a storage position at a given address.

| Protocol | Method | API |
|----------|--------|-----|
| HTTP| POST  | /v1/contract/getStorage |

###### Parameters

`address` : the address of contract transaction
`position` : storage position at 0
`height`: the height of the block obtained contract transaction

###### returns
`data`: the value at the storage portion

###### Example
```
HTTP

//request

 echo '{"address":"b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk","position":"o" ,"height":25}' | http POST http://127.0.0.1:19190/v1/contract/getStorageAt

//response

{
    "code": 0,
    "data": "b6b43574a814b49f73ccf8305541e386670586ce000000000000000000000000",
    "message": ""
}

```

## getCode

Returns code at a given address.

| Protocol | Method | API |
|----------|--------|-----|
| HTTP | POST  | /v1/contract/code  |

###### Parameters

`address` : the given address

###### returns
`data` : DATA - the code from the given address. 
###### Example

```
HTTP

//request

echo '{"address":"b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk"}' | http POST http://127.0.0.1:19190/v1/contract/code

//response

{
    "code": 0,
    "data": "608060405260043610610128576000357c0100000000000000000000000000000000000000000000000000000000900463ffffffff16806308c4934d1461012d5780630e18b681146101565780633ea263841461016d5780634676469b1461019857806349cab9e8146101d55780634d1673bf146101ec5780634f3e144914610203578063507b616b1461022f5780636dd7d8ea146102585780637214293a1461027457806375829def14610290578063807896d5146102b957806388ffe867146102e2578063a0eedb73146102ec578063b9e2bea014610303578063ba61021f1461032e578063c838ccb614610338578063dba9de6b14610363578063e6842f281461038e578063e8281d33146103b7578063f6e48ea4146103e0578063f851a440146103f7575b600080fd5b34801561013957600080fd5b50610154600480360361014f9190810190614907565b610422565b005b34801561016257600080fd5b5061016b6104aa565b005b34801561017957600080fd5b5061018261067f565b60405161018f919061523a565b60405180910390f35b3480156101a457600080fd5b506101bf60048036036101ba9190810190614907565b6106a5565b6040516101cc91906155e2565b60405180910390f35b3480156101e157600080fd5b506101ea61072b565b005b3480156101f857600080fd5b50610201610d49565b005b34801561020f57600080fd5b50610218610fe0565b6040516102269291906155fd565b60405180910390f35b34801561023b57600080fd5b506102566004803603610251919081019061496c565b611015565b005b610272600480360361026d9190810190614907565b6110b0565b005b61028e60048036036102899190810190614995565b611795565b005b34801561029c57600080fd5b506102b760048036036102b29190810190614907565b611a3d565b005b3480156102c557600080fd5b506102e060048036036102db919081019061496c565b611b12565b005b6102ea611df1565b005b3480156102f857600080fd5b5061030161217d565b005b34801561030f57600080fd5b506103186124b2565b60405161032591906152a0565b60405180910390f35b6103366125d9565b005b34801561034457600080fd5b5061034d612ad4565b60405161035a919061527e565b60405180910390f35b34801561036f57600080fd5b50610378612c65565b604051610385919061527e565b60405180910390f35b34801561039a57600080fd5b506103b560048036036103b09190810190614907565b612df6565b005b3480156103c357600080fd5b506103de60048036036103d99190810190614930565b612fe8565b005b3480156103ec57600080fd5b506103f56136d6565b005b34801561040357600080fd5b5061040c613838565b604051610419919061523a565b60405180910390f35b600043141515610467576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161045e90615502565b60405180910390fd5b806000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555050565b600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff1614151561053c576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401610533906155c2565b60405180910390fd5b600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff166000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff167ff8ccb027dfcd135e000e9d45e6cc2d662578a8825d4c45b5e32e0adf67e79ec660405160405180910390a3600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff166000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055506000600160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550565b600160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b6000600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020549050919050565b600080600c60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600101541115156107b3576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016107aa90615402565b60405180910390fd5b600f600060028152602001908152602001600020546001600f60006002815260200190815260200160002054600c60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206001015481151561082b57fe5b040102431115610d4657600c60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600080820160006101000a81549073ffffffffffffffffffffffffffffffffffffffff0219169055600182016000905550503373ffffffffffffffffffffffffffffffffffffffff166108fc600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600301549081150290604051600060405180830381858888f1935050505015801561092e573d6000803e3d6000fd5b50600090505b600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002080549050811015610d45576000600760003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002084815481101515610a0d57fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020541115610d3857600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000610ac491906144d9565b610c7e600760003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002084815481101515610b5457fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054600a6000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002085815481101515610c0a57fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461385d90919063ffffffff16565b600a6000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002084815481101515610cce57fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020819055505b8080600101915050610934565b5b50565b610d516144fa565b6000600f60006007815260200190815260200160002054600f6000600281526020019081526020016000205443811515610d8757fe5b06111515610dca576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401610dc1906152c2565b60405180910390fd5b60011515600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060050160009054906101000a900460ff161515141515610e62576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401610e59906154a2565b60405180910390fd5b60408051908101604052803373ffffffffffffffffffffffffffffffffffffffff16815260200143815250915081600c60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008201518160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555060208201518160010155905050600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600080820160006101000a81549073ffffffffffffffffffffffffffffffffffffffff0219169055600182016000610f9a919061452a565b6002820160009055600382016000905560048201600090556005820160006101000a81549060ff02191690555050610fd1336138af565b9050610fdc8161394d565b5050565b600080600f60006002815260200190815260200160002054600f60006009815260200190815260200160002054915091509091565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161415156110a6576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161109d90615322565b60405180910390fd5b8060158190555050565b6000600f600060038152602001908152602001600020543411151561110a576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161110190615462565b60405180910390fd5b6000600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205411156112a35761121e34600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461385d90919063ffffffff16565b600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081905550611325565b34600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020819055505b600560008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020905061137d34826002015461385d90919063ffffffff16565b81600201819055506114cb8160c060405190810160405290816000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001600182018054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156114845780601f1061145957610100808354040283529160200191611484565b820191906000526020600020905b81548152906001019060200180831161146757829003601f168201915b505050505081526020016002820154815260200160038201548152602001600482015481526020016005820160009054906101000a900460ff161515151581525050613a71565b81600401819055506000600760008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054111561166c576115e734600760008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461385d90919063ffffffff16565b600760008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081905550611791565b34600760008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081905550600860008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000203390806001815401808255809150509060018203906000526020600020016000909192909190916101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550505b5050565b61179d614572565b6117a633613a7f565b15156117e7576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016117de906153a2565b60405180910390fd5b600f60006006815260200190815260200160002054341015801561180b5750600083115b151561184c576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161184390615562565b60405180910390fd5b6000600d600085815260200190815260200160002060000154148061189c5750600f60006008815260200190815260200160002054600d6000858152602001908152602001600020600201544203115b15156118dd576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016118d490615362565b60405180910390fd5b60a060405190810160405280848152602001838152602001428152602001600060405190808252806020026020018201604052801561192b5781602001602082028038833980820191505090505b50815260200160001515815250905080600d600085815260200190815260200160002060008201518160000155602082015181600101556040820151816002015560608201518160030190805190602001906119889291906145a4565b5060808201518160040160006101000a81548160ff021916908315150217905550905050600e81908060018154018082558091505090600182039060005260206000209060050201600090919290919091506000820151816000015560208201518160010155604082015181600201556060820151816003019080519060200190611a149291906145a4565b5060808201518160040160006101000a81548160ff021916908315150217905550505050505050565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16141515611ace576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611ac590615322565b60405180910390fd5b80600160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555050565b6000611b1d33613a7f565b1515611b5e576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611b55906153a2565b60405180910390fd5b600082111515611ba3576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611b9a90615422565b60405180910390fd5b600d60008381526020019081526020016000209050818160000154148015611be55750600f600060088152602001908152602001600020548160020154420311155b1515611c26576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611c1d906154e2565b60405180910390fd5b60001515611cbc3383600301805480602002602001604051908101604052809291908181526020018280548015611cb257602002820191906000526020600020905b8160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019060010190808311611c68575b5050505050613b29565b1515141515611d00576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611cf7906154c2565b60405180910390fd5b806003013390806001815401808255809150509060018203906000526020600020016000909192909190916101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550506003600f600202811515611d7857fe5b0481600301805490501115611ded5760018160040160006101000a81548160ff0219169083151502179055508060010154601160008481526020019081526020016000208190555060108290806001815401808255809150509060018203906000526020600020016000909192909190915055505b5050565b611df961462e565b60155443111515611e3f576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611e36906152e2565b60405180910390fd5b600f60006007815260200190815260200160002054600f6000600281526020019081526020016000205443811515611e7357fe5b0611151515611eb7576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611eae90615382565b60405180910390fd5b600f6000600181526020019081526020016000205434111515611f0f576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611f0690615582565b60405180910390fd5b60001515600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060050160009054906101000a900460ff161515141515611fa7576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401611f9e906153e2565b60405180910390fd5b60c0604051908101604052803373ffffffffffffffffffffffffffffffffffffffff16815260200160206040519081016040528060008152508152602001600081526020013481526020016000815260200160011515815250905061200b81613a71565b81608001818152505080600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008201518160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555060208201518160010190805190602001906120b792919061467d565b5060408201518160020155606082015181600301556080820151816004015560a08201518160050160006101000a81548160ff02191690831515021790555090505061210e3460125461385d90919063ffffffff16565b60128190555060043390806001815401808255809150509060018203906000526020600020016000909192909190916101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055505050565b60004173ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16148061220557506000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff16145b1515612246576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161223d90615342565b60405180910390fd5b4173ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff1614156122e2576000600f600060028152602001908152602001600020546001430181151561229e57fe5b061415156122e1576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016122d890615482565b60405180910390fd5b5b600090505b600280549050811015612490576000600b600060028481548110151561230957fe5b906000526020600020906006020160000160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205411156124835760028181548110151561238b57fe5b906000526020600020906006020160000160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff166108fc600b60006002858154811015156123e957fe5b906000526020600020906006020160000160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020549081150290604051600060405180830381858888f19350505050158015612481573d6000803e3d6000fd5b505b80806001019150506122e7565b600f60048054905011156124af576124a6613ba7565b6124ae613f8c565b5b50565b6060600e805480602002602001604051908101604052809291908181526020016000905b828210156125d0578382906000526020600020906005020160a060405190810160405290816000820154815260200160018201548152602001600282015481526020016003820180548060200260200160405190810160405280929190818152602001828054801561259d57602002820191906000526020600020905b8160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019060010190808311612553575b505050505081526020016004820160009054906101000a900460ff161515151581525050815260200190600101906124d6565b50505050905090565b6000804173ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff1614151561264c576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161264390615442565b60405180910390fd5b61266d60023481151561265b57fe5b0460135461385d90919063ffffffff16565b60138190555061269460023481151561268257fe5b0460145461385d90919063ffffffff16565b6014819055506127116064600f6000600a81526020019081526020016000205460640334028115156126c257fe5b04600b60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461385d90919063ffffffff16565b600b60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081905550600091505b600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002080549050821015612a9757600760003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000208481548110151561283057fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205490506129d1600560003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060020154826064600f6000600a815260200190815260200160002054340281151561290157fe5b040281151561290c57fe5b04600a6000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000208681548110151561295d57fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461385d90919063ffffffff16565b600a6000600860003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002085815481101515612a2157fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020819055508180600101925050612759565b7f7aaa74e406a2cb9e060fd22ca236d3bd8f7eb405be960c42d6bf498581c107223334604051612ac8929190615255565b60405180910390a15050565b60606003805480602002602001604051908101604052809291908181526020016000905b82821015612c5c578382906000526020600020906006020160c060405190810160405290816000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001600182018054600181600116156101000203166002900480601f016020809104026020016040519081016040528092919081815260200182805460018160011615610100020316600290048015612c0b5780601f10612be057610100808354040283529160200191612c0b565b820191906000526020600020905b815481529060010190602001808311612bee57829003601f168201915b505050505081526020016002820154815260200160038201548152602001600482015481526020016005820160009054906101000a900460ff16151515158152505081526020019060010190612af8565b50505050905090565b60606002805480602002602001604051908101604052809291908181526020016000905b82821015612ded578382906000526020600020906006020160c060405190810160405290816000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001600182018054600181600116156101000203166002900480601f016020809104026020016040519081016040528092919081815260200182805460018160011615610100020316600290048015612d9c5780601f10612d7157610100808354040283529160200191612d9c565b820191906000526020600020905b815481529060010190602001808311612d7f57829003601f168201915b505050505081526020016002820154815260200160038201548152602001600482015481526020016005820160009054906101000a900460ff16151515158152505081526020019060010190612c89565b50505050905090565b6000600960008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060000154118015612f195750600f60006004815260200190815260200160002054600960008373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600101540142115b15612fe5573373ffffffffffffffffffffffffffffffffffffffff166108fc600960008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600001549081150290604051600060405180830381858888f19350505050158015612fe3573d6000803e3d6000fd5b505b50565b6000600760008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205482111515156130ab576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016130a2906153c2565b60405180910390fd5b600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002054821115151561316c576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401613163906153c2565b60405180910390fd5b6131fe82600960008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000015461385d90919063ffffffff16565b600960008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000018190555042600960008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206001018190555061339482600760008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461404a90919063ffffffff16565b600760008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020819055506134a382600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205461404a90919063ffffffff16565b600660003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060008573ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002081905550600560008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020905061357b82826002015461404a90919063ffffffff16565b81600201819055506136c98160c060405190810160405290816000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001600182018054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156136825780601f1061365757610100808354040283529160200191613682565b820191906000526020600020905b81548152906001019060200180831161366557829003601f168201915b505050505081526020016002820154815260200160038201548152602001600482015481526020016005820160009054906101000a900460ff161515151581525050613a71565b8160040181905550505050565b600f60006003815260200190815260200160002054600a60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205411151561376d576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161376490615302565b60405180910390fd5b600a60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600090553373ffffffffffffffffffffffffffffffffffffffff166108fc600a60003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020549081150290604051600060405180830381858888f19350505050158015613835573d6000803e3d6000fd5b50565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b600081830190508281101515156138a9576040517f08c379a00000000000000000000000000000000000000000000000000000000081526004016138a0906155a2565b60405180910390fd5b92915050565b600080600090505b600480549050811015613946576004818154811015156138d357fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168373ffffffffffffffffffffffffffffffffffffffff16141561393957809150613947565b80806001019150506138b7565b5b50919050565b6000806004805490509150818310151561396657613a6c565b8290505b60018203811015613a165760046001820181548110151561398757fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff166004828154811015156139c157fe5b9060005260206000200160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550808060010191505061396a565b600460018303815481101515613a2857fe5b9060005260206000200160006101000a81549073ffffffffffffffffffffffffffffffffffffffff02191690556004805480919060019003613a6a91906146fd565b505b505050565b600081604001519050919050565b600080600090505b600280549050811015613b1e57600281815481101515613aa357fe5b906000526020600020906006020160000160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168373ffffffffffffffffffffffffffffffffffffffff161415613b115760019150613b23565b8080600101915050613a87565b600091505b50919050565b600080600090505b8251811015613b9b578281815181101515613b4857fe5b9060200190602002015173ffffffffffffffffffffffffffffffffffffffff168473ffffffffffffffffffffffffffffffffffffffff161415613b8e5760019150613ba0565b8080600101915050613b31565b600091505b5092915050565b600080600f600480549050111515613bf4576040517f08c379a0000000000000000000000000000000000000000000000000000000008152600401613beb90615542565b60405180910390fd5b60036000613c029190614729565b60026000613c109190614729565b600091505b600480549050821015613e405760056000600484815481101515613c3557fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200190815260200160002060050160009054906101000a900460ff1615613e3357600360056000600485815481101515613cc557fe5b9060005260206000200160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020908060018154018082558091505090600182039060005260206000209060060201600090919290919091506000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff168160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555060018201816001019080546001816001161561010002031660029004613de392919061474d565b506002820154816002015560038201548160030155600482015481600401556005820160009054906101000a900460ff168160050160006101000a81548160ff0219169083151502179055505050505b8180600101925050613c15565b613e526003600060038054905061409c565b600090505b600280549050811015613f8857600381815481101515613e7357fe5b9060005260206000209060060201600282815481101515613e9057fe5b90600052602060002090600602016000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff168160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555060018201816001019080546001816001161561010002031660029004613f2c92919061474d565b506002820154816002015560038201548160030155600482015481600401556005820160009054906101000a900460ff168160050160006101000a81548160ff0219169083151502179055509050508080600101915050613e57565b5050565b60008090505b6010805490508110156140395760116000601083815481101515613fb257fe5b9060005260206000200154815260200190815260200160002054600f6000601084815481101515613fdf57fe5b90600052602060002001548152602001908152602001600020819055506011600060108381548110151561400f57fe5b90600052602060002001548152602001908152602001600020600090558080600101915050613f92565b6010600061404791906147d4565b50565b6000828211151515614091576040517f08c379a000000000000000000000000000000000000000000000000000000000815260040161408890615522565b60405180910390fd5b818303905092915050565b60008060006140a961462e565b8593508492508660028787038115156140be57fe5b0487018154811015156140cd57fe5b90600052602060002090600602016004015491505b82841115156144a8575b8187858154811015156140fb57fe5b90600052602060002090600602016004015410156141205783806001019450506140ec565b5b868381548110151561412f57fe5b90600052602060002090600602016004015482101561415657828060019003935050614121565b82841115156144a357868481548110151561416d57fe5b906000526020600020906006020160c060405190810160405290816000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001600182018054600181600116156101000203166002900480601f0160208091040260200160405190810160405280929190818152602001828054600181600116156101000203166002900480156142765780601f1061424b57610100808354040283529160200191614276565b820191906000526020600020905b81548152906001019060200180831161425957829003601f168201915b505050505081526020016002820154815260200160038201548152602001600482015481526020016005820160009054906101000a900460ff161515151581525050905086838154811015156142c857fe5b906000526020600020906006020187858154811015156142e457fe5b90600052602060002090600602016000820160009054906101000a900473ffffffffffffffffffffffffffffffffffffffff168160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff1602179055506001820181600101908054600181600116156101000203166002900461438092919061474d565b506002820154816002015560038201548160030155600482015481600401556005820160009054906101000a900460ff168160050160006101000a81548160ff0219169083151502179055509050508087848154811015156143de57fe5b906000526020600020906006020160008201518160000160006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550602082015181600101908051906020019061444f92919061467d565b5060408201518160020155606082015181600301556080820151816004015560a08201518160050160006101000a81548160ff02191690831515021790555090505083806001019450508280600190039350505b6140e2565b828610156144bc576144bb87878561409c565b5b848410156144d0576144cf87858761409c565b5b50505050505050565b50805460008255906000526020600020908101906144f791906147f5565b50565b6040805190810160405280600073ffffffffffffffffffffffffffffffffffffffff168152602001600081525090565b50805460018160011615610100020316600290046000825580601f10614550575061456f565b601f01602090049060005260206000209081019061456e91906147f5565b5b50565b60a060405190810160405280600081526020016000815260200160008152602001606081526020016000151581525090565b82805482825590600052602060002090810192821561461d579160200282015b8281111561461c5782518260006101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff160217905550916020019190600101906145c4565b5b50905061462a919061481a565b5090565b60c060405190810160405280600073ffffffffffffffffffffffffffffffffffffffff168152602001606081526020016000815260200160008152602001600081526020016000151581525090565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f106146be57805160ff19168380011785556146ec565b828001600101855582156146ec579182015b828111156146eb5782518255916020019190600101906146d0565b5b5090506146f991906147f5565b5090565b8154818355818111156147245781836000526020600020918201910161472391906147f5565b5b505050565b508054600082556006029060005260206000209081019061474a919061485d565b50565b828054600181600116156101000203166002900490600052602060002090601f016020900481019282601f1061478657805485556147c3565b828001600101855582156147c357600052602060002091601f016020900482015b828111156147c25782548255916001019190600101906147a7565b5b5090506147d091906147f5565b5090565b50805460008255906000526020600020908101906147f291906147f5565b50565b61481791905b808211156148135760008160009055506001016147fb565b5090565b90565b61485a91905b8082111561485657600081816101000a81549073ffffffffffffffffffffffffffffffffffffffff021916905550600101614820565b5090565b90565b6148dc91905b808211156148d857600080820160006101000a81549073ffffffffffffffffffffffffffffffffffffffff02191690556001820160006148a3919061452a565b6002820160009055600382016000905560048201600090556005820160006101000a81549060ff021916905550600601614863565b5090565b90565b60006148eb82356156d6565b905092915050565b60006148ff82356156f6565b905092915050565b60006020828403121561491957600080fd5b6000614927848285016148df565b91505092915050565b6000806040838503121561494357600080fd5b6000614951858286016148df565b9250506020614962858286016148f3565b9150509250929050565b60006020828403121561497e57600080fd5b600061498c848285016148f3565b91505092915050565b600080604083850312156149a857600080fd5b60006149b6858286016148f3565b92505060206149c7858286016148f3565b9150509250929050565b6149da816156a0565b82525050565b60006149eb8261564d565b8084526020840193506149fd83615626565b60005b82811015614a2f57614a138683516149d1565b614a1c82615679565b9150602086019550600181019050614a00565b50849250505092915050565b6000614a4682615658565b80845260208401935083602082028501614a5f85615633565b60005b84811015614a98578383038852614a7a83835161512c565b9250614a8582615686565b9150602088019750600181019050614a62565b508196508694505050505092915050565b6000614ab482615663565b80845260208401935083602082028501614acd85615640565b60005b84811015614b06578383038852614ae88383516151b5565b9250614af382615693565b9150602088019750600181019050614ad0565b508196508694505050505092915050565b614b20816156c0565b82525050565b6000614b318261566e565b808452614b45816020860160208601615700565b614b4e81615733565b602085010191505092915050565b6000602382527f72656465656d20706c65646765206170706c79206973206e6f7420616c6c6f7760208301527f65642e00000000000000000000000000000000000000000000000000000000006040830152606082019050919050565b6000602a82527f796f752063616e206e6f7420646f206974207574696c2074686520706c65646760208301527f65206973206f70656e2e000000000000000000000000000000000000000000006040830152606082019050919050565b6000602182527f796f7520646f6e6074206861766520656e6f75676820766f746520626f6e757360208301527f2e000000000000000000000000000000000000000000000000000000000000006040830152606082019050919050565b6000601582527f6f6e6c792061646d696e2063616e20646f2069742e00000000000000000000006020830152604082019050919050565b6000601782527f4e6f7420656e6f756768207065726d697373696f6e732e0000000000000000006020830152604082019050919050565b6000601682527f7468652070726f706f73616c2069732065786973742e000000000000000000006020830152604082019050919050565b6000601382527f706c65646765206973206e6f74206f70656e2e000000000000000000000000006020830152604082019050919050565b6000601782527f6f6e6c792064796e617374792063616e20646f2069742e0000000000000000006020830152604082019050919050565b6000601d82527f74686520766f746520636f756e74206973206e6f7420656e6f7567682e0000006020830152604082019050919050565b6000601b82527f63616e206e6f742072657065617420746865206d6f72746761676500000000006020830152604082019050919050565b6000601982527f6e6f742066726f7a656e2064656c6567617465206e6f64652e000000000000006020830152604082019050919050565b6000601882527f70726f706f73616c4944206973206e6f74206c6567616c2e00000000000000006020830152604082019050919050565b6000601882527f6f6e6c7920636f696e626173652063616e20646f2069742e00000000000000006020830152604082019050919050565b6000601b82527f766f746520616d6f756e74206973206e6f7420636f72726563742e00000000006020830152604082019050919050565b6000602082527f4e6f74207468652074696d6520746f207377697463682064796e6173746965736020830152604082019050919050565b6000601282527f6e6f742064656c6567617465206e6f64652e00000000000000000000000000006020830152604082019050919050565b6000601d82527f526570656174656420766f74696e6720697320666f7262696464656e2e0000006020830152604082019050919050565b6000601a82527f7468652070726f706f73616c206973206e6f742065786973742e0000000000006020830152604082019050919050565b6000601f82527f696e69742061646d696e206f7574206f662067656e6573697320626c6f636b006020830152604082019050919050565b6000601682527f756e657870656374206572726f7220696e207375622e000000000000000000006020830152604082019050919050565b6000808252602082019050919050565b6000602b82527f496e73756666696369656e74206d696e696d756d2066656520666f722067697660208301527f652070726f706f73616c2e0000000000000000000000000000000000000000006040830152606082019050919050565b6000601d82527f706c6564676520616d6f756e74206973206e6f7420636f72726563742e0000006020830152604082019050919050565b6000601682527f756e657870656374206572726f7220696e206164642e000000000000000000006020830152604082019050919050565b6000601982527f6f6e6c79206e65772061646d696e2063616e20646f2069742e000000000000006020830152604082019050919050565b600060c08301600083015161514460008601826149d1565b506020830151848203602086015261515c8282614b26565b9150506040830151615171604086018261522b565b506060830151615184606086018261522b565b506080830151615197608086018261522b565b5060a08301516151aa60a0860182614b17565b508091505092915050565b600060a0830160008301516151cd600086018261522b565b5060208301516151e0602086018261522b565b5060408301516151f3604086018261522b565b506060830151848203606086015261520b82826149e0565b91505060808301516152206080860182614b17565b508091505092915050565b615234816156cc565b82525050565b600060208201905061524f60008301846149d1565b92915050565b600060408201905061526a60008301856149d1565b615277602083018461522b565b9392505050565b600060208201905081810360008301526152988184614a3b565b905092915050565b600060208201905081810360008301526152ba8184614aa9565b905092915050565b600060208201905081810360008301526152db81614b5c565b9050919050565b600060208201905081810360008301526152fb81614bb9565b9050919050565b6000602082019050818103600083015261531b81614c16565b9050919050565b6000602082019050818103600083015261533b81614c73565b9050919050565b6000602082019050818103600083015261535b81614caa565b9050919050565b6000602082019050818103600083015261537b81614ce1565b9050919050565b6000602082019050818103600083015261539b81614d18565b9050919050565b600060208201905081810360008301526153bb81614d4f565b9050919050565b600060208201905081810360008301526153db81614d86565b9050919050565b600060208201905081810360008301526153fb81614dbd565b9050919050565b6000602082019050818103600083015261541b81614df4565b9050919050565b6000602082019050818103600083015261543b81614e2b565b9050919050565b6000602082019050818103600083015261545b81614e62565b9050919050565b6000602082019050818103600083015261547b81614e99565b9050919050565b6000602082019050818103600083015261549b81614ed0565b9050919050565b600060208201905081810360008301526154bb81614f07565b9050919050565b600060208201905081810360008301526154db81614f3e565b9050919050565b600060208201905081810360008301526154fb81614f75565b9050919050565b6000602082019050818103600083015261551b81614fac565b9050919050565b6000602082019050818103600083015261553b81614fe3565b9050919050565b6000602082019050818103600083015261555b8161501a565b9050919050565b6000602082019050818103600083015261557b8161502a565b9050919050565b6000602082019050818103600083015261559b81615087565b9050919050565b600060208201905081810360008301526155bb816150be565b9050919050565b600060208201905081810360008301526155db816150f5565b9050919050565b60006020820190506155f7600083018461522b565b92915050565b6000604082019050615612600083018561522b565b61561f602083018461522b565b9392505050565b6000602082019050919050565b6000602082019050919050565b6000602082019050919050565b600081519050919050565b600081519050919050565b600081519050919050565b600081519050919050565b6000602082019050919050565b6000602082019050919050565b6000602082019050919050565b600073ffffffffffffffffffffffffffffffffffffffff82169050919050565b60008115159050919050565b6000819050919050565b600073ffffffffffffffffffffffffffffffffffffffff82169050919050565b6000819050919050565b60005b8381101561571e578082015181840152602081019050615703565b8381111561572d576000848401525b50505050565b6000601f19601f83011690509190505600a265627a7a72305820187ce4b539cb487d908ff2aa5239cba48bbdcd9387753e61215b094c0fcfbc656c6578706572696d656e74616cf50037",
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

 
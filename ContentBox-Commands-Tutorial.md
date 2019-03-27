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
  * [Create Raw Trasaction](#createrowtx)
  * [Get Network](#getnetwork)
  * [View Transaction Detail](#viewtxdetail)
  * [View Block Detail](#viewblockdetail)
* [Wallet Command](#wallet-commands)
  * [New Account](#newaccount)
  * [List Accounts](#listaccounts)
  * [Dump Private Key](#dumpprivkey)
  * [Import Private Key](#importprivkey)
* [Transaction Command](#transaction-commands)
  * [Send From](#sendfrom)

* [splitaddr](#splitaddr)
  * [create](#create)

* [Token Command](#token-commands)
  * [Issue Token](#issue-token)
  * [Transfer Token](#transfer-token)
  * [Get Token Balance](#get-token-balance)

# control commands

## debug level
Sets the debug level of blockchain server, the value of parameter level must be one of the following:  debug|info|warning|error|fatal.
```
SHELL
./box ctl debuglevel info

HTTP
http --json localhost:19190/v1/ctl/debuglevel level=info

Response
{
    "code": 0,
    "message": "Set debug level: info"
}

```

## getblockheight
Getblockheight returns height of current tail block
```
SHELL
./box ctl getblockcount

HTTP
http post localhost:19190/v1/ctl/getblockheight

Response
{
    "code": 0,
    "height": 2227,
    "message": "ok"
}
```

## getblockhash
Getblockhash returns block hash of given height
```
SHELL
./box ctl getblockhash [aleardy existing blockheight]

eg: ./box ctl getblockhash 1234

HTTP
http --json localhost:19190/v1/ctl/getblockhash height=[blockheight]

eg: http --json localhost:19190/v1/ctl/getblockhash height=1234

Response
{
    "code": 0,
    "hash": "347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9",
    "message": "ok"
}
```

## getblockheader
GetBlockHeader returns header info of a block given the block hash
```
SHELL
./box ctl getblockheader [aleardy existing blockhash]

eg: ./box ctl getblockheader 347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

Response
BlockHeader
Version:	0
PrevBlockHash:	a087a08f934d1626641c6e17fda55bb6e84cd882c8473d5b60364dad4360016c
TxsRoot:	5050e6dfd4af4c8edecb0b3780e5ae0f301854fdaec405e8da4b2784446bbf81
TimeStamp:	1540009215716062000
Magic:	0
ConsensusRoot:	0000000000000000000000000000000000000000000000000000000000000000

HTTP
http POST http://localhost:19190/v1/ctl/getblockheader block_hash=[aleardy exsiting blockhash]

eg: http POST http://localhost:19190/v1/ctl/getblockheader block_hash=347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9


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
GetBlock returns block info given a block hash
```
SHELL
./box ctl getblock [aleardy existing block hash]

eg: ./box ctl getblock  347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

Response
Block
Hash:	347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9
Header:	BlockHeader
--Version:	0
--PrevBlockHash:	a087a08f934d1626641c6e17fda55bb6e84cd882c8473d5b60364dad4360016c
--TxsRoot:	5050e6dfd4af4c8edecb0b3780e5ae0f301854fdaec405e8da4b2784446bbf81
--TimeStamp:	1540009215716062000
--Magic:	0
--ConsensusRoot:	0000000000000000000000000000000000000000000000000000000000000000
Txs:	Array
--0	:Transaction
--Hash:	5050e6dfd4af4c8edecb0b3780e5ae0f301854fdaec405e8da4b2784446bbf81
--Version:	1
--Vin:	Array
----0	:TxIn
----PrevOutPoint:	OutPoint
------Hash:	0000000000000000000000000000000000000000000000000000000000000000
------Index:	4294967295
----ScriptSig:	0x3032643230343030
----Sequence:	4294967295
--Vout:	Array
----0	:TxOut
----Value:	5000000000
----ScriptPubKey:	0x3531
--Magic:	0
--LockTime:	0
Height:	1234
```
```
HTTP
http POST http://localhost:19190/v1/ctl/getblock block_hash=[aleardy existing block hash]

eg: http POST http://localhost:19190/v1/ctl/getblock block_hash=5d43c0296bcab99250388ed54e5bc55b8b3296efaecf7355764a6c0484d80cc5
  
Response
{
    "code": 0,
    "message": "ok",
    "block": {
        "header": {
            "version": 0,
            "prev_block_hash": "zfmbIvzstry8AqStT5bJlw/vWuc/9MsO2W9dk2iftjE=",
            "txs_root": "CAxiuWQkka2Wnbj1DTP8hXRvwYWRRJ//dSfKH6CwWfo=",
            "time_stamp": "1542611660",
            "magic": 0,
            "period_hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
            "candidates_hash": "Xfbg4nYTWdMKgnUFjimfzAOBU0VF9Vz0PkGYP11MlFY="
        },
        "txs": [
            {
                "version": 1,
                "vin": [
                    {
                        "prev_out_point": {
                            "hash": "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=",
                            "index": 4294967295
                        },
                        "script_sig": "AQcA",
                        "sequence": 4294967295
                    }
                ],
                "vout": [
                    {
                        "value": "5000000000",
                        "script_pub_key": "dqkUPogh+hsPn+9arz4btYeb82dywliIrA=="
                    }
                ],
                "data": null,
                "magic": 0,
                "lock_time": "0"
            }
        ],
        "height": 7,
        "signature": "IFbhFK0ZrA2n3ouhPa6UvPJyQ5OoIOvfU6oDgP/ZYJbTRBOOXBVxRpcUVvvGjYvN1UsHyRCKttXVERNNK6dX3u4="
    }
}
```


## validateaddress
Validate address checks if the given address is valid
```

SHELL
./box ctl validateaddress [unknown address]

eg: ./box ctl validateaddress b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm

Response
b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm  is a valid address
```

## signmessage
Sign a message digest of 32 bytes using managed accounts

```
SHELL
./box ctl signmessage [ Signature string ] [wallet address]

eg: ./box ctl signmessage 01b7215f1d73ed85bf031fa15d44aa75abaa0a37112233445566778899001122 b1Z83fMhGd7dVGkBw5yXA9jj3yrwRRmehUf

Response
Signature:  304502210096ed85e89890ac6f636b84340981f69681ddb8f9f7c09d99e09d24dd1346aeaa0220063f3614d1a77c9ac8be26075b2d6ba72f7bb8a376d46676eb8a2ef2768c0630

```

## getbalance
Get the balance of an address
```
SHELL
./box ctl getbalance [already existing wallet address]

eg: ./box ctl getbalance b1YWCWFBegTKdZWwxm8eJERLPMotfaRczhS

HTTP

echo '{
        "addrs": [" [already existing wallet address] "]
}' |  \
  http POST http://localhost:19190/v1/tx/getbalance


eg: echo '{
        "addrs": ["b1fRtRnKF4qhQG7bSwqbgR2BMw9VfM2XpT4"]
}' |  \
  http POST http://localhost:19190/v1/tx/getbalance

Response
{
    "balances": {
        "b1fRtRnKF4qhQG7bSwqbgR2BMw9VfM2XpT4": "320000000000"
    },
    "code": 0,
    "message": "ok"
}

```
## getnetwork
```
HTTP

http post http://localhost:19190/v1/ctl/getnetwork id=[ id ] literal=[ literal string]

eg:http post http://localhost:19190/v1/ctl/getnetwork id=1234 literal=sadasc

RESPONSE

{
    "id": 299792458,
    "literal": "Mainnet"
}

```

## viewtxdetail
```
HTTP

echo '{"hash":" [transaction hash] "}' | http POST http://127.0.0.1:19190/v1/tx/detail

echo '{"hash":"4b71b2066ba8fc53b2f3685ab990d3f96f94609061d10eb107bcdc74c8f51923"}' | http POST http://127.0.0.1:19190/v1/tx/detail

RESPONSE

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
```
HTTP

echo '{"hash": " [block hash] "}' | http POST http://127.0.0.1:19190/v1/block/detail

eg:  echo '{"hash":"e6ed34a5e335360b09cff34571ceba03fa364bc172601000e93d050a1e29f617"}' | http POST localhost:19190/v1/block/detail

RESPONSE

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






# Wallet Commands

## newaccount
New account command creates a new pair of secp256k1 key and store it in a new keystore file. The keystore file is in the wallet folder which is specified by tag "wallet_dir", and the default path of the folder is $USER_HOME/.box_keystore. 

```
SHELL
./box wallet newaccount

Response
Please Input Your Passphrase
Created new account: fd4b3ab8da1e735c759896a2beed54fbbd0de48d
Address:b1ru6jrkmK1K7yk8AUrfTYoPGv1Nwnj4KNQ
```

## listaccounts
List accounts command prints all the valid accounts in the keystore folder.
```
SHELL
./box wallet listaccounts

Response
Managed Accounts:
01b7215f1d73ed85bf031fa15d44aa75abaa0a37
338435f54a5d3854750f5a9dbadfdd3f12f419ec
```

## dumpprivkey
Dumpprivkey command dumps the private key of an account in hex string format

```
SHELL
./box wallet dumpprivkey 01b7215f1d73ed85bf031fa15d44aa75abaa0a37

Response
Please Input Your Passphrase
Address: 01b7215f1d73ed85bf031fa15d44aa75abaa0a37
Private Key: 997b4c62e8a876b80xxx6efadb8c8e5fxxxc9a2d0b75a49f1ce791a8ac9de22f
```




## importprivkey
Import a private key from other wallets
```
SHELL

./box wallet importprivkey [ private key ]

eg: ./box wallet importprivkey bb8e90f95d7f96b6e8a03c5d8be4de100af5f52e2228e8defbe12dbbf9be828f


```
# Split Address Commands
Split address subcommand
## create 

```
SHELL
./box splitaddr create [addr1] [weight1] [addr2] [weight2] ...

eg: ./box splitaddr create b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye 1 b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ 2

RESPONSE

splitaddr create called
Please Input Your Passphrase
SplitAddr generated: b2TTE1EDPMBZP5NzPJQosij8uzZ9Vxt5EGm
Tx Hash:  8ee8d45ef0205ad9456dba198edd60305271fb44de4e0e3abaa7ec54064e7ff3
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	9ba27cf52f602922b7e1069b02e488b6bf1b84febe7cfb0a65c778f2bbb99183
----Index:	1
--ScriptSig:	0x3437333034353032323130306263613163353537346164616564613165313636363733663163376163613139393364386136663162333234626163366232306665333964336366633663323830323230333738616632366131393632373463613663383739373939393039373735333765366638333261613862636139393836363339633935336265663161363633343231303266333261613166666561326633313739343934393734376238363535373934613666616331663235313763316531643934626364376465386135656230333466
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	0
--ScriptPubKey:	0x36613134373835326531396538363831386165393262386361626238303734326663303837656638343836333134653633376132396638343830643039313436346465303033663965306161326463326534643765613031303131343161383137663364363638633339633530393636616564353464653333303230336531653530303030313032
--1	:TxOut
--Value:	999949885
--ScriptPubKey:	0x3736613931343331616434643536353165323830643030626134623265633364393538386539653738323735393838386163
Data:	Nil
Magic:	0
LockTime:	0
```

```
HTTP

http --json localhost:19190/v1/tx/makeunsignedtx/splitaddr [fromAddr] [addr1] [weight1] [addr2] [weight] ... [fee]

eg: http --json localhost:19190/v1/tx/makeunsignedtx/splitaddr from=b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye addrs[0]=b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN weights[0]=1 addrs[1]=b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ weights[1]=2 fee=2

RESPONSE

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

```
SHELL

./box tx sendfrom [fromaccount] [toaddress] [amount]

eg: ./box tx sendfrom b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1UJRzHvXoHA8DGGGGZaCSQBkVyoPEqmQUN 50000

RESPONSE

Please Input Your Passphrase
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

## Faucet Claim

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

# Token Commands

## issue token
"Issue" command creates a new token with a certain name and total amount.

Params:
- issuer: the address to create the token, and to pay for the mining fee
- owner: initial owner of the token
- name: token name
- symbol: token symbol
- amount: total supply of the token
- decimals: decimals of token amount

```
SHELL

./box token issue [issuer] [issue] [name] [symbol] [supply] [decimal]

eg: ./box token issue b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz box box-symbol 10000 10

createToken called
Please Input Your Passphrase
Created Token Address:  6DXwtJyfvK5eeo2UrnvuUXm6bvv2k1fc75aBRojFhucdTQ8KgLP
```

## transfer token
Transfer command transfer token from a managed account to another account.

Params:
- fromAddr: address of the token owner
- tokenAddr: address of the token
- toAddr: transfer target account address
- amount: number of tokens to transfer

```

./box token transfer [fromAddr] [tokenAddr] [toAddr1] [amount1] [toAddr2] [amount2] ...

eg: ./box --wallet_dir keyfile token transfer b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu  b1TxsicFLcgZ1HKp22z9QsyBCpqDq5ejP6v  400
```


## get token balance
Get the token balance of an account

Params:
- address: the address to query about
- tokenAddr: address of the token

```
./box token getbalance [address] [token addr]

./box token getbalance b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu
```

 
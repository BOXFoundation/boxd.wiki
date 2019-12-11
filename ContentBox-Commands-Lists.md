ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source.

# Contents
* [Root Command](#root-commands)
  * [Set Conn](#set-conn)
  * [Reset Conn](#reset-conn)
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Node Info](#get-node-info)
  * [Get Peer ID](#get-peer-ID)
  * [Get NetworkId](#get-netWork-ID)
  * [Get Block Information](#get-block-Information)
    * [Get Block Height](#get-block-height)
    * [Get Block Hash](#get-block-hash)
    * [Get Block Header](#get-block-header)
    * [View Block Detail](#view-block-detail)
* [Wallet Command](#wallet-commands)
  * [New Account](#new-account)
  * [List Accounts](#list-accounts)
  * [Get Wallet Info](#get-wallet-info)
  * [Validate Address](#validate-address)
  * [Sign Message](#sign-message)
  * [Get Balance](#get-balance)
  * [Dump Wallet](#dump-wallet)
  * [Dump Private Key](#dump-privkey)
  * [Import Private Key](#import-privkey)
* [Transaction Command](#transaction-commands)
  * [Transfer Transaction](#transfer-transaction)
    * [Make Unsigned Transaction](#make-unsigned-tx)
    * [Sign Transaction](#sign-tx)
    * [Send Raw Transaction](#send-raw-tx)
    * [Get Raw Transaction](#get-raw-tx)
    * [Decode Raw Transaction](#decode-rawtx)
    * [Send From](#send-from)
  * [Contract Transaction](#contract-transaction)
    * [Import ABI](#import-abi)
    * [List Contract](#list-contract)
    * [Set Sender](#set-sender)
    * [Deploy Contract](#deploy-contract)
    * [Attach Index](#attach-index)
    * [Send Contract](#send-contract)
    * [Call Contract](#call-contract)
    * [Decode](#decode)
    * [Get Nonce](#get-nonce)
    * [Get Code](#get-code)
    * [Get Logs](#get-logs)
    * [Get Storage At](#get-storage-at) 
    * [Get Estimate Gas](#get-estimate-gas)
  * [SplitAddr Transaction](#splitAddr-transaction)
    * [create](#create)
  * [Token Transaction](#token-transaction)
    * [Issue Token](#issue-token)
    * [Transfer Token](#transfer-token)
    * [Get Token Balance](#get-token-balance)
  * [Transaction Information](#transaction-information)
    * [Get Transaction Count](#get-tx-count)
    * [View Transaction Detail](#view-tx-detail)
* [Util Command](#util-commands)
  * [Encode](#encode)
  * [Decode](#decode)
  * [Convert Address](#convert-address)
  * [Make Split Address](#make-split-address)
  * [Make P2PKH Addresss](#make-p2pkh-address)
  * [Show Peer ID](#show-peer-ID)
  * [Create Peer ID](#create-peer-ID)
## Config
You can insert configuration files from the command line

>--config="./integration_tests/.devconfig/.box-1.yaml"

###### Usage
```
./box wallet --config="./integration_tests/.devconfig/.box-1.yaml" getbalance b1n4ffVkctWmXptM6ojVkrA3vsrtyf9nm1e 

```
You can also modify config by using flag from the command line

###### Usage

```
./box wallet getbalance b1n4ffVkctWmXptM6ojVkrA3vsrtyf9nm1e --rpc-addr=127.0.0.1 --rpc-port=19191

```

# root commands

## set conn
You can set a default RPC address. But it won't affect you to set RPC conn address by using "Config", when you work in different nodes.
###### Parameters
one parameter

`port` or `IP`

two parameters

`IP`

`port`
###### returns
none
###### Usage

```
SHELL

//Request

./box setconn 127.0.0.1 19191

//Response

```
## reset conn
reset default RPC conn

###### Parameters
nil
###### returns
nil
###### Usage
```
SHELL

//Request

./box resetconn

//Response

```

# control commands

## debug level
Sets the debug level of blockchain server.

###### Parameters
`level`  the value of parameter level must be one of the following:  debug|info|warning|error|fatal.
###### returns
none
###### Usage

```
SHELL

//Request

./box ctl debuglevel info

//response

success
```

## get node info
 Return nodes informations

###### Parameters
nil
###### returns
`nodes information`
###### Usage
```
SHELL

//request

./box ctl getinfo

//response

GetNodeInfoResponse
Nodes:	Array
--0	:Node
--Id:	12D3KooW9zwdCPaaHarsJ9H2boX6KbnTDGsx3WN6G1onHB8zjvqQ
--Addrs:	Array
----0	:/ip4/192.168.21.76/tcp/19139
----1	:/ip4/127.0.0.1/tcp/19139
----2	:/p2p-circuit
--Ttl:	9m46.999476s
--1	:Node
--Id:	12D3KooWFQ2naj8XZUVyGhFzBTEMrMc6emiCEDKLjaJMsK7p8Cza
--Addrs:	Array
----0	:/ip4/192.168.21.76/tcp/19199
----1	:/ip4/127.0.0.1/tcp/19199
----2	:/p2p-circuit
--Ttl:	9m47.006105s
--2	:Node
--Id:	12D3KooWKPRAK7vBBrVv9szEin55kBnJEEuHG4gDTQEM72ByZDpA
--Addrs:	Array
----0	:/ip4/192.168.21.76/tcp/19189
----1	:/ip4/127.0.0.1/tcp/19189
----2	:/p2p-circuit
--Ttl:	9m47.000171s

```

## get peer ID

 Return peer ID informations

###### Parameters
nil
###### returns
`peerID`
###### Usage

```
SHELL

//request

 ./box ctl peerid

//Response

Peer ID :  12D3KooWGgHsb5HdJUUhaSC5BSSHmuE1esTXT1W1XX5hibtraoGb

```

## get network ID

###### Parameters
nil
###### returns
`networkid`
`Literal `
###### Usage
```
SHELL

//Resquest

 ./box ctl getnetworkid

//Response

GetNetworkIDResponse
Id:	299792458
Literal:	Mainnet

```
## get block information
You can get the block information through the following command lines.

### get block height

It returns the height of current  block

###### Parameters
nil
###### returns
`height` : the current height of the block
###### Usage

```
SHELL

//Request

./box ctl getblockcount

//Response

Current Block Height: 173

```

### get block hash
It returns the block hash of the given height

###### Parameters
`height` the height of block
###### returns
`hash` The hash value corresponding to the block height
###### Usage
```
SHELL

//Request

./box ctl getblockhash 134

//Response

badee32260bf0f2596734587449d1ac847acae5cbd4d8ab338d2b7b0b0bf4bf5

```

### get block header
Return information about the block header which you input the hash of block

###### Parameters
`block_hash`  : the hash of block
###### returns
`blockinfo`
###### Usage

```
SHELL

//Request

./box ctl getblockheader f3792683930e54375d49a34c640a0f635f6cd67f8de3701683ee5467af4fa2fe

//Response

BlockHeader
Version:	0
PrevBlockHash:	34c9601d49cef5fc5bf10f147d5e8489c1bcb69fe2b25cfae8624fecb2268ad1
TxsRoot:	623a2e0954afb4429b94ffb01e0c133d621e9f01466db529897e06e8056638d6
InternalTxsRoot:	0000000000000000000000000000000000000000000000000000000000000000
UtxoRoot:	15efa5774374769330ff1160bac87e93d460bada6557faaa0aee21b2376aa4df
ReceiptHash:	aa71e25eee14ad1452e841b977e361abed6df84a361805985e008e2842052fda
TimeStamp:	1573529221
Magic:	0
RootHash:	30c248b45c7ffce020eeebae4d9c5451fca93d82316ad0fa575d45473ca445bc
DynastyHash:	e5289a490a6d0ef039de1ca5aadc693ee418527fb2a49f40eb8e7b03234a9b55
Height:	2
GasUsed:	0
BookKeeper:	b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o
Bloom:	filter

```

### view block detail
You can view block details by using the hash and height.
###### Parameters
`block hash`

`block height` 
###### returns
`block info`
###### Usage

```
SHELL

//Requuest

./box ctl detailblock f3792683930e54375d49a34c640a0f635f6cd67f8de3701683ee5467af4fa2fe

//Response

{
  "height": 2,
  "time_stamp": 1573529221,
  "size": 753,
  "hash": "f3792683930e54375d49a34c640a0f635f6cd67f8de3701683ee5467af4fa2fe",
  "prev_block_hash": "34c9601d49cef5fc5bf10f147d5e8489c1bcb69fe2b25cfae8624fecb2268ad1",
  "coin_base": "b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o",
  "signature": "201533858d155952850c834d93f8cb7d3988ca47e258c8e764b14dd0c05ca81d6f32dfcc17d2f8ed256da6619aee64f9e7c69c870c4018b2ae27165a7959cc63b6",
  "txs": [
    {
      "hash": "623a2e0954afb4429b94ffb01e0c133d621e9f01466db529897e06e8056638d6",
      "vin": [
        {
          "script_sig": "010200",
          "sequence": 4294967295,
          "prev_out_point": "111111111111111111111111111111117f5MyRG"
        }
      ],
      "vout": [
        {
          "addr": "b5rEkkMtdp2LVNPyFem7w9sJthTuYvDFbiz",
          "value": 317000000,
          "script_disasm": "OP_CONTRACT cdd5762f0f6f1ff07656a76a52ba5286ba2d8416 e6e7eaaf9d3682ff241261b651598acdc2e148fe 0300000000000000 00ca9a3b00000000 00000000",
          "type": 8,
          "Appendix": {
            "ContractInfo": {
              "gas_limit": 1000000000,
              "gas_used": 27036,
              "nonce": 3,
              "data": "ba61021f",
              "logs": [
                {
                  "address": "b5rEkkMtdp2LVNPyFem7w9sJthTuYvDFbiz",
                  "topics": [
                    "4cc0853e3d49c89685d2226feee820583875d9eea8a88bad39070e0d90d37534"
                  ],
                  "data": "000000000000000000000000ce86056786e3415530f8cc739fb414a87435b4b60000000000000000000000000000000000000000000000000000000010ffce800000000000000000000000000000000000000000000000000000000010ffce80",
                  "block_number": 2,
                  "tx_hash": "d6386605e8067e8929b56d46019f1e623d130c1eb0ff949b42b4af54092e3a62",
                  "block_hash": "fea24faf6754ee831670e38d7fd66c5f630f0a644ca3495d37540e93832679f3"
                }
              ]
            }
          }
        }
      ]
    }
  ]
}

```


# Wallet Commands

## new account
New account command creates a new pair of secp256k1 key and store it in a new keystore file. The keystore file is in the wallet folder which is specified by tag "wallet_dir", and the default path of the folder is $USER_HOME/.box_keystore. 

###### Parameters
nil 
###### returns
nil
###### Usage

```
SHELL

//Request

./box wallet newaccount

//Response

Please Input Your Passphrase
Created new account: fd4b3ab8da1e735c759896a2beed54fbbd0de48d
Address:b1ru6jrkmK1K7yk8AUrfTYoPGv1Nwnj4KNQ
```

## list accounts
List accounts command prints all the valid accounts in the keystore folder.

###### Parameters
nil
###### returns
nil
###### Usage


```
SHELL

//request

./box wallet listaccounts

//Response
Managed Accounts:
01b7215f1d73ed85bf031fa15d44aa75abaa0a37
338435f54a5d3854750f5a9dbadfdd3f12f419ec
```
## get wallet info
List accounts command prints all the valid accounts in the keystore folder.

###### Parameters
nil
###### returns
nil
###### Usage


```
SHELL

//Request

./box wallet listaccounts

//Response
Managed Accounts:
01b7215f1d73ed85bf031fa15d44aa75abaa0a37
338435f54a5d3854750f5a9dbadfdd3f12f419ec
```


## validate address
Verify that the entered wallet address is valid

###### Parameters
`address`  : You want to confirm
###### returns
`true or false`
###### Usage

```
SHELL

//Request

./box wallet validateaddress  b1fBA6qDFe3oZKkuiVpdv77oSXNQocBJL3p

//Response

b1fBA6qDFe3oZKkuiVpdv77oSXNQocBJL3p  is a valid address
```

## sign message
Sign a message digest of 32 bytes using managed accounts

###### Parameters
`message` ： 

`address` ： 
###### returns
`signature`
###### Usage
```
SHELL

//Request

./box wallet signmessage 01b7215f1d73ed85bf031fa15d44aa75abaa0a37112233445566778899001122 b1Z83fMhGd7dVGkBw5yXA9jj3yrwRRmehUf

//Response

Signature:  304502210096ed85e89890ac6f636b84340981f69681ddb8f9f7c09d99e09d24dd1346aeaa0220063f3614d1a77c9ac8be26075b2d6ba72f7bb8a376d46676eb8a2ef2768c0630

```

## get balance
Get the balance of an address

###### Parameters
`wallet address`  
###### returns
`amount`
###### Usage
```
SHELL

//Request

./box wallet getbalance b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

//response
b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz: 99999800

```

### dump wallet
Dump wallet to a file，The file is stored in the root directory of boxd.
###### Parameters
`file name` The format of the file must be .txt
###### returns
`info` Return the exported information
###### Usage
```
./box wallet dumpwallet a.txt

//response
All wallets are dumped. 1 successful 10 failed
```

## dump privkey
Dumpprivkey command dumps the private key of an account in hex string format

###### Parameters
`wallet address`
###### returns
`private key`
###### Usage

```
./box wallet dumpprivkey 01b7215f1d73ed85bf031fa15d44aa75abaa0a37

//response
Please Input Your Passphrase
Address: 01b7215f1d73ed85bf031fa15d44aa75abaa0a37
Private Key: 997b4c62e8a876b80xxx6efadb8c8e5fxxxc9a2d0b75a49f1ce791a8ac9de22f
```

## import privkey
Import a private key from other wallets

###### Parameters
private key
###### returns
none
###### Usage
```
./box wallet importprivkey bb8e90f95d7f96b6e8a03c5d8be4de100af5f52e2228e8defbe12dbbf9be828f
```

# transaction commands

## transfer transaction
### make unsigned tx

If you want to make normal transaction , maybe you will need some of the commands below.
###### Parameters
`from` : Original sending address
 
`to` : send address

`amounts` : you want to send the amount of box
###### returns
`txinfo`

###### Usage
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

### sign tx

You must use the command line " --wallet_dir  keyfile " to configure the file before signing. If you don't configure this ,it will report an error .Error :"account for b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m not initialled"
And the parameter rawtx comes from the result of using the command line input with function makeunsignedtx. 

###### Parameters
`addr` : from address
`rawtx`:raw transaction is given by serializing a transaction 
###### returns
`txinfo`

###### Usage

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

### get raw tx

###### Parameters
`txhash` : the hash of the transaction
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

### send raw tx
 Send a raw transaction with a hex data string

###### Parameters
`tx` a string containing the transaction information in hexadecimal description
###### returns
`txhash` The hash of the transaction
###### Usage

```

SHELL

./box tx sendrawtx 1290010a220a20206029513377e45fed5cf8486b76664864a8138d1cc5248c84202eab2c803b54126a473045022100dc42cfb8348bb10d91278069912351e7271c4e4744fd0f91de6451c6c227a6f602200ebf1c3fcfd47e609a539e59769b77e83690dc628bf246b9cfe49ca2154648bb2103ac5906f34b6f12150d49942dcd3df4b30716cb78abc9e3f6e488e2c1f28ab8bd1a1d080a121976a9146aeacee33019c341b1700de7a0485ce13f3d02b988ac1a1d0814121976a914886d68724989517491e92c420a820a9e9d5b41d688ac1a24089297cdecb3aacf3a121976a914816666b318349468f8146e76e4e3751d937c14cb88ac

//response

sendrawtx called
ffb400570d9d68e043f7c88f640d18ba1e89c608459f684a733edb638adad28e
```

### decode raw tx
Convert the bytecode of the transaction to the transaction details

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

### send from
Sendfrom function sends an amount of box from a managed account to another account. There are 3 internal steps during excution:
1. Get valid utxos of the managed account
2. Generate a transaction using part of the utxos and input params
3. Unlock the managed account and sign the transaction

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
## contract transaction

If you want to make the transaction about  , you will need the commands below

### import abi

###### Parameters
`abi_file_name` :the position of abi_file

`description`:the information of abi_file 
###### Return
nil
###### Usage
```
SHELL

//Request

./box contract importabi vm/test/coin_sol_Coin.abi "coin"

//Response

```
### list contract

###### Parameters
nil
###### Return
`contract list`
###### Usage
```
//Request
./box contract list

//Response

abi list:
	1: simple abi Sep 26 14:34:36
	2: simple abi Sep 26 14:50:07
	3: simple abi Sep 26 15:16:49
```
### set sender
###### Parameters
`waller_dir`:unlocked account

`address`

###### Return
nil
###### Usage
```
//Request

./box contract setsender b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m
//Response

```
### deploy contract
###### Parameters
`contract`: contract encode

`amount`: value

`index(optional)`: one contract in your file was imported. If index is nil, it's the default index.

`args(optional)`
###### Return
`contract address`

`tx hash`
###### Usage
```
//Request
./box contract deploy vm/test/coin_sol_Coin.bin 0 --rpc-port=19191
//Resopnse
contract deployed successfully
contract address: b5dNZ4BmPHV6dnbWsMZVJ3q2ykepY2Hsu64
tx hash: ac3476a4a6246907aaf755b8cbe4b750bc500981de48ecff50391e0d203abeec
```
### attach index
###### Parameters
`contract address`
###### Return
`record`: a record in record file
###### Usage
```
//Request
./box contract attach 7 b5YQtbybZWcwq89ZLv7wJHCfi9R2rqva8QQ  --rpc-port=19191
//Response
{7 "bonus Oct 10 20:08:07" .cmd/contract/abi/7} > b5YQtbybZWcwq89ZLv7wJHCfi9R2rqva8QQ
```
### send contract
###### Parameters

`amount`

`method`: the method in your contract

`args`: the argument of the method
###### Return
`nil`
###### Usage
```
//Request
./box contract send 6 0 approve 5623d8b0dd0136197531fd86110d509ce0030d9e 20000 --rpc-port=19191
//Response

```
### call contract
###### Parameters
`block_height`: block height

`method`:the method in your contract

`args`: the argument of the method
###### Return

`output`: the return of the method
###### Usage
```
//Request
./box contract call 6 allowance 816666b318349468f8146e76e4e3751d937c14cb 5623d8b0dd0136197531fd86110d509ce0030d9e --rpc-port=19191
//Response
output: [20000]
```
### decode 
decode the encoding of the method and event
###### Parameters
`optional|index`: If it's nil, the index is the default index.

`topic/method`: the method or log 

`optional|data` : event decode
###### Return
`decode info`
###### Usage
```
SHELL

//Request
 1. ./box contract decode index method
./box contract decode 7 6dd7d8ea000000000000000000000000ce86056786e3415530f8cc739fb414a87435b4b6(data from method and args encode)

2. ./box contract decode index topic
./box contract decode 7 2207c1818549bfd6420c96be05b47e8fbdd336a22cd20f069ecba206e474aa7a

3. ./box contract decode index method return_value
./box contract decode 6 allowance 0000000000000000000000000000000000000000000000000000000000004e20

4. ./box contract decode index topics data
./box contract decode 2207c1818549bfd6420c96be05b47e8fbdd336a22cd20f069ecba206e474aa7a 000000000000000000000000ae3e96d008658db64dd4f8df2d736edbc6be1c31000000000000000000000000000000000000000000000000000000012a15f790

//Response
//one case

method name: "redeemVoteApply"
argument: "delegateAddr", type: "address", value: "5623d8b0dd0136197531fd86110d509ce0030d9e"
argument: "count", type: "uint256", value: "1000"

```
### get code

###### Parameters
`contract_address`
###### Returns
`code`
###### Usage
```
SHELL

//Request

./box contract getcode b5eMCFy3RWDp4WnqYb8MPocu3KsVbcaE9Qj

//Response

get code called
Code :  608060405234801561001057600080fd5b506004361061004c5760003560e01c8063075461721461005157806327e235e31461009b57806340c10f19146100f3578063d0679d3414610141575b600080fd5b61005961018f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b6100dd600480360360208110156100b157600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff1690602001909291905050506101b4565b6040518082815260200191505060405180910390f35b61013f6004803603604081101561010957600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803590602001909291905050506101cc565b005b61018d6004803603604081101561015757600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190505050610277565b005b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60016020528060005260406000206000915090505481565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161461022557610273565b80600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055505b5050565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205410156102c3576103fd565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000828254039250508190555080600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055507f3990db2d31862302a685e8086b5755072a6e2b5b780af1ee81ece35ee3cd3345338383604051808473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001828152602001935050505060405180910390a15b505056fea165627a7a72305820d4ff0436c11bf91157f3e014c548d6882bebfa6238aa6cbb2806c2abc271f4470029
```

### get logs

This interface can be used to view estimate gas

###### Parameters
`hash` The hash of block ,which you want to learn 

`from`  Minimum value of block height interval 

`to` Maximum block height interval

`address` contract address
 
`topics` data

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
### get storage at
This interface can be used to get the position of variables
###### Parameters
`address` ：contract address 

`position` ： the position of variable

`height` ： block height
###### Returns
`position`
###### Usage

```
SHELL

//Request

./box contract getstorage b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk 0 25

//Response

get code called
position :  b6b43574a814b49f73ccf8305541e386670586ce000000000000000000000000
```

### get estimate gas
This interface can be used to get estimate gas
###### Parameters
`from` :  The address used to send the transaction

`to` : contract address

`data` : data

`height` : In order to get an accurate result, you'd better set it to the height of the current block.

`timeout` : you'd better set it to 0 

###### Returns
`estimate gas`
###### Usage
```
SHELL

//Request

./box contract estimategas b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b5gFZApjM5oDMNFre49ZRkofSciTxwAnyJk ba61021f 88 0

//Response
get estimate gas called
Estimate Gas :  10335
```
## split addr transaction
Split address subcommand
### create 
create a transaction about split address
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

## token transaction

### issue token
"Issue" command creates a new token with a certain name and total amount.

###### Parameters
`issuer` the address to create the token, and to pay for the mining fee

`owner`initial owner of the token

`name`token name

`symbol`token symbol

`amount`total supply of the token

`decimals`decimals of token amount，decimals must be less than 8

###### returns
`token address`
###### Usage

```
SHELL
./box --wallet_dir keyfile  token issue b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz box box-symbol 10000 7
//response

createToken called
Please Input Your Passphrase
Created Token Address:  7qVHZtUXCZSFR2Ez5UGfPVysG5hWsP4PvzmrEWRbyLrkrH5iqSo
```

### transfer token
Transfer command transfer token from a managed account to another account.

###### Parameters
`fromAddr`address of the token owner
`tokenAddr`address of the token
`toAddr`transfer target account address
`amount`number of tokens to transfer
###### returns
`transaction hash`
###### Usage
```
SHELL

## ./box --wallet_dir keyfile token transfer b1ndoQmEd83y4Fza5PzbUQDYpT3mV772J5o b4W3xWaXJKJQcHKVrmS1vTFEdgqN7wBC5ShurrupGgEq4ewT6efXpGAwu  b1TxsicFLcgZ1HKp22z9QsyBCpqDq5ejP6v  400
```


### get token balance
Get the token balance of an account
###### Parameters
`token ID`
`addr`

###### returns
`balance`
###### Example
```
SHELL

//Request

../box --config .devconfig/.box-1.yaml token getbalance 2beGDq54u8YB3CGZ4TG8XGgCrUuPyTb5Jj7DfLaLVM53a8mhMRZ  b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m

//Response

getTokenBalance called
b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m: 100000000000

```

## transaction information

### get tx count
You can get the number of transactions in a block by the block hash and height.
###### Parameters
`block_hash` : the hash of block 

`block_height`: the height of block
###### returns
`txCount`
###### Usage
```
SHELL

//Request

./box tx gettxcountbyhash a49f9608b69b22c6ee2e3717364beb3d4848f236b7b51b0e3ba654f41649ab4c

//Response

1
```

### view tx detail
You can view the detail of the transaction by the hash of the transaction
###### Parameters
`transaction hash` 
###### returns
`transaction info`
###### Usage


```
SHELL

//Request

./box tx viewtxdetail 7a13a3fcfc74f2cc92339f68ed3d71b93c15dff3e0faf39bcb78918dca49d9c2

//response

{
  "hash": "623a2e0954afb4429b94ffb01e0c133d621e9f01466db529897e06e8056638d6",
  "vin": [
    {
      "script_sig": "010200",
      "sequence": 4294967295,
      "prev_out_point": "111111111111111111111111111111117f5MyRG"
    }
  ],
  "vout": [
    {
      "addr": "b5rEkkMtdp2LVNPyFem7w9sJthTuYvDFbiz",
      "value": 317000000,
      "script_disasm": "OP_CONTRACT cdd5762f0f6f1ff07656a76a52ba5286ba2d8416 e6e7eaaf9d3682ff241261b651598acdc2e148fe 0300000000000000 00ca9a3b00000000 00000000",
      "type": 8,
      "Appendix": {
        "ContractInfo": {
          "gas_limit": 1000000000,
          "gas_used": 27036,
          "nonce": 3,
          "data": "ba61021f",
          "logs": [
            {
              "address": "b5rEkkMtdp2LVNPyFem7w9sJthTuYvDFbiz",
              "topics": [
                "4cc0853e3d49c89685d2226feee820583875d9eea8a88bad39070e0d90d37534"
              ],
              "data": "000000000000000000000000ce86056786e3415530f8cc739fb414a87435b4b60000000000000000000000000000000000000000000000000000000010ffce800000000000000000000000000000000000000000000000000000000010ffce80",
              "block_number": 2,
              "tx_hash": "d6386605e8067e8929b56d46019f1e623d130c1eb0ff949b42b4af54092e3a62",
              "block_hash": "fea24faf6754ee831670e38d7fd66c5f630f0a644ca3495d37540e93832679f3"
            }
          ]
        }
      }
    }
  ]
}

```

# util command

## encode

###### Parameters
`base58/base64`: you can choose one  to encode data 

`data`: you can encode data
###### returns
`transaction info`
###### Usage
```
//Request
./box util encode base58 1b5f5eea

//Response
hahah
```

## decode

###### Parameters

`base58/base64`:you  can choose one to decode data

`data`: you can decode data
###### returns
`decode info`
###### Usage

```
//Request
./box util decode  base58 hahah

//Response
1b5f5eea
```


## convert address

###### Parameters
`address`: addresss hash

###### Return 

`the format of address`

###### Usage

```
//Request
./box util convertaddress b1b7aCHzVwpUenYgDUHNNf9rbobDpUirMHL

//Response
address hash: 502520979b60402e1a2f62f32d53295c2da2b10c
```

## make split address
###### Parameters
`tx_hash`: tx hash 

`preOutPoint_index`: you can know it by viewing the tx details

`[(addr1, weight1)...]`: weight of each address

###### Return
`split address`

###### Usage
```
//Request
./box util makesplitaddress 42bba81b3147fbda3563f7ed15d5bfd3c5b444aa04897a96647ad0fdcd2ec12c 1  b1po5j2EXGrMP8XuiYrFHqhK9ZYxyHN5Bye 1 b1WDxMttPGU2kTuAMCQfq6QUAursPSwvfpZ 2

//Response
address: b2M3pwMuK35Gwbfgx6vQhr1sGgJUByf2Thm, address hash: 32154ded960ae68a55c8ec5baeacf0dd0fdc4f2f
```

## make p2pkh address
###### Parameters
`pubkey` : public key
###### Reurn
`public address`
###### Usage
```
//Request
./box util makep2pkhaddr 023fa24a8e479455330621954f545a3259171471dd8647cb39258ea7117f4e337f

//Response
address: b1TxUf6m4M898YySm7sjkzevdbEvMHa6Gmn, address hash: 01a3e163dec3f1add664d37cf12f57d3415bd6e5
```

## make contract address
###### Parameters
`sender address`: sender address

`nonce`:nonce
###### Return
`contract address`
###### Usage
```
//Resquest
./box util makecontractaddress b1bzXD6nWBgTscG817NA7CaK7TcF6sRidXx 0

//Response
address: b5e7tiR4596DQaxiYDLpFRcvLFn1xNGszBJ, address hash: 61fa254a804a4854cf5e77f31982aa6dfb96a8f6
```

## show peer ID
###### Parameters 
-I = input : -I=the path of peer.key

you can only input the content of peer.key

###### Return 
`peer id` 
###### Usage
```
//Request
./box util showpeerid CAESQCMLGg7zgbur6MbmexT71teW9mfkzeHvwI4ECHDpoiOkcquqA4olSHfAk4NCw+XxyQmfngZak38ga2jnyz+aZeQ=

//Response
peer ID: 12D3KooWHXzU397FZE4rCq6jzZpXUSci658Rasz6MDFF7hziGdi3
```

## create peer ID
###### Parameters
-o = output : you can write the output path of peer.key
###### Return
`peerkey path`

`peer id`
###### Usgae 
```
//Request
./box util createpeerid

//Reponse
generate peer key: /Users/a0705/git/src/github.com/BOXFoundation/boxd/peer.key
peer ID: 12D3KooWHXzU397FZE4rCq6jzZpXUSci658Rasz6MDFF7hziGdi3
```
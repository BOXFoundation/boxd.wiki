ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Node Info](#getNodeInfo)
  * [Get Peer ID](#getPeerID)
  * [Get NetworkId](#getNetWorkid)
  * [Get Block Information](#getBlockInformation)
    * [Get Block Height](#getBlockHeight)
    * [Get Block Hash](#getBlockHash)
    * [Get Block Header](#getBlockHeader)
    * [Get Block BY Hash](#getBlockByHash)
    * [Get Block BY Height](#getBlockByHeight)
    * [View Block Detail](#viewBlockDetail)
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
  * [Transfer Transaction](#Transfer-Transaction)
    * [Make Unsigned Transaction](#makeunsignedtx)
    * [Sign Transaction](#signtx)
    * [Send Raw Transaction](#sendrawtx)
    * [Get Raw Transaction](#getrawtx)
    * [Decode Raw Transaction](#decoderawtx)
    * [Send From](#sendfrom)
  * [Contract Transaction](#Contract-Transaction)
    * [Get Nonce](#getNonce)
    * [Deploy Contract](#deployContract)
    * [Import ABI](#importAbi)
    * [Encode Method](#encodeMethod)
    * [Call Contract](#callContract)
    * [Get Code](#getCode)
    * [Get Logs](#getlogs)
    * [Get Storage At](#getStorageAt) 
    * [Get Estimate Gas](#getEstimateGas)
  * [SplitAddr Transaction](#SplitAddrTransaction)
    * [create](#create)
  * [Token Transaction](#TokenTransaction)
    * [Issue Token](#issue-token)
    * [Transfer Token](#transfer-token)
    * [Get Token Balance](#get-token-balance)
  * [Transaction Information](#Transaction-Information)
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

###### Usage
```
./box ctl --config="./integration_tests/.devconfig/.box-1.yaml" getbalance b1n4ffVkctWmXptM6ojVkrA3vsrtyf9nm1e 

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

./box ctl debuglevel info

//response
success
```

## getNodeInfo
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

## getPeerID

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

## getnetworkid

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
## getBlockInformation
You can get the block information through the following command lines.

### getBlockHeight

Getblockheight returns height of current  block

###### Parameters
nil
###### returns
`height` : current block height
###### Usage

```
SHELL

./box ctl getblockcount

//Response

getblockcount called
Current Height:  134

```

### getBlockHash
Getblockhash returns block hash of given height

###### Parameters
`height` the height of block
###### returns
`hash` The hash value corresponding to the block height
###### Usage
```
SHELL
./box ctl getblockhash 134

//Response

getblockhash called
Block hash of height 134 is 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

```

### getBlockHeader
Return information about the block header which you input the hash of block

###### Parameters
`block_hash`  : the hash of block
###### returns
`blockinfo`
###### Usage

```
SHELL

./box ctl getblockheader 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

//Response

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

### getBlockByHash
Returns a block information corresponding to the input hash value

###### Parameters
`block_hash` : the hash of block
###### returns
`blockinfo`
###### Usage
```
SHELL

./box ctl getblock 922a2f19046db2c30eeecaa0d88557f49238441337003e4462e268bb848bd22a

//Response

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

### getBlockByHeight

Return block information by the block height

###### Parameters
`height` : the height of block ,which you want to know 
###### returns
`block information`
###### Usage

```
SHELL

//Request

./box ctl getblockbyheight 5361

//Response

getblockbyheight called
Block Information
Block
Hash:	c80bacdd081f370e9b28ee5be8595b922ca682c886b8505c598a9263f1a7e0f5
Header:	BlockHeader
--Version:	0
--PrevBlockHash:	190af62fa57f4e4140e3411a94a94754d2f971f38f7549f18ace1456e5ce7dfb
--TxsRoot:	08f039b3260f3e89605a93381a8d03a9ffbf9ed7a2ea39d21062326ffe1c79a0
--InternalTxsRoot:	0000000000000000000000000000000000000000000000000000000000000000
--UtxoRoot:	9cc7286cd7358028a3fe3d4a7524109c9cec66bdfbf40339c95c7e1d7100af9d
--ReceiptHash:	70ebef7060109e62275a4883efbdabd245d473b05ef001e0def82b15373fb683
--TimeStamp:	1568118364
--Magic:	0
--RootHash:	67f3fd06342dae3cc83a6e262c983baf66593bcb9ba4f717311a9330ac00a9e4
--DynastyHash:	53c672d902a88fc75a7acd77724f533c89a140f8d92e0edbe7dbae33b77f777c
--Height:	5361
--GasUsed:	0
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
----ScriptSig:	0x3032313466313030
----Sequence:	4294967295
--Vout:	Array
----0	:TxOut
----Value:	5000000000
----ScriptPubKey:	0x623131346365383630353637383665333431353533306638636337333966623431346138373433356234623631343739356436386562636136306663653732613165643866623532303333656633393762626338616630386632313430303030303030303030303030383030303030303030303030303030303030383030636139613362303030303030303030343030303030303030
--Data:	Data
----Type:	1
----Content:	0x6261363130323166
--Magic:	0
--LockTime:	0
InternalTxs:	Array
Signature:	0x31663261343666323335346463313336353962663334643362376234393031383064336366633039323363373065343839623835353730643939333036633065306135616665323662613462646464326639323539333435396138366437363462383530366437626465653766623931343161393363373238663236666161646461
IrreversibleInfo:	Nil
```

### viewBlockDetail
You can view block details by using the hash of block.
###### Parameters
`block hash` 
###### returns
`block info`
###### Usage

```
SHELL

//Requuest

./box tx  viewblockdetail  cdf0f9edc9f71480ef88b5031127d8344d160da45016a85adaad9210ff27cd14

//Response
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


# Wallet Commands

## newaccount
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

## listaccounts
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
## getwalletinfo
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


## validateaddress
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

## signmessage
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

./box ctl signmessage 01b7215f1d73ed85bf031fa15d44aa75abaa0a37112233445566778899001122 b1Z83fMhGd7dVGkBw5yXA9jj3yrwRRmehUf

//Response

Signature:  304502210096ed85e89890ac6f636b84340981f69681ddb8f9f7c09d99e09d24dd1346aeaa0220063f3614d1a77c9ac8be26075b2d6ba72f7bb8a376d46676eb8a2ef2768c0630

```

## getbalance
Get the balance of an address

###### Parameters
`wallet address`  
###### returns
`amount`
###### Usage
```
SHELL

//Request

./box ctl getbalance b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

//response
b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz: 99999800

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

## Transfer Transaction
### makeunsignedtx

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

### signtx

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

### getrawtx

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

### sendrawtx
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

### decoderawtx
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

### sendfrom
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
## Contract Transaction

If you want to make the transaction about  , you will need the commands below

### getNonce
you better get nonce first

###### Parameters
`addr` : The address used to send the transaction
###### Returns
`nonce`
###### Usage

```
SHELL

//Request

./box contract nonce b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m

//Response

get nonce called
Nonce :  2
```

### deployContract

This interface can be used to deploy contracts
###### Parameters
`from` : The address used to send the transaction

`amount`  

`gas_limit`

`nonce` The order in which the contract is executed must be from the beginning and in order

`data` Encoded contract source code

###### Returns
`transaction hash`
`contract address`
###### Usage
```
SHELL

//Request

./box --wallet_dir keyfile contract deploy b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m 0 10000000 3 608060405234801561001057600080fd5b50336000806101000a81548173ffffffffffffffffffffffffffffffffffffffff021916908373ffffffffffffffffffffffffffffffffffffffff16021790555061042d806100606000396000f3fe608060405234801561001057600080fd5b506004361061004c5760003560e01c8063075461721461005157806327e235e31461009b57806340c10f19146100f3578063d0679d3414610141575b600080fd5b61005961018f565b604051808273ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff16815260200191505060405180910390f35b6100dd600480360360208110156100b157600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff1690602001909291905050506101b4565b6040518082815260200191505060405180910390f35b61013f6004803603604081101561010957600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff169060200190929190803590602001909291905050506101cc565b005b61018d6004803603604081101561015757600080fd5b81019080803573ffffffffffffffffffffffffffffffffffffffff16906020019092919080359060200190929190505050610277565b005b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1681565b60016020528060005260406000206000915090505481565b6000809054906101000a900473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff163373ffffffffffffffffffffffffffffffffffffffff161461022557610273565b80600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055505b5050565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000205410156102c3576103fd565b80600160003373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020019081526020016000206000828254039250508190555080600160008473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001908152602001600020600082825401925050819055507f3990db2d31862302a685e8086b5755072a6e2b5b780af1ee81ece35ee3cd3345338383604051808473ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff1681526020018373ffffffffffffffffffffffffffffffffffffffff1673ffffffffffffffffffffffffffffffffffffffff168152602001828152602001935050505060405180910390a15b505056fea165627a7a72305820d4ff0436c11bf91157f3e014c548d6882bebfa6238aa6cbb2806c2abc271f4470029

//Response

successful deployment,transaction hash:  299794883420ffacefefe6ab4ab806ed65dfab94a5b604e3003767bf3e2267df
contract address:  b5h5QdPdnZJrJGougGTaYK8QyKB5Gv5Pqg9
```

### importAbi

###### Parameters
`contract_address` : from address

`abi_file_name` 
###### Return
nil
###### Usage
```
SHELL

//Request

./box contract importabi b5h5QdPdnZJrJGougGTaYK8QyKB5Gv5Pqg9 vm/test/coin_sol_Coin.abi

//Response

```

### encodeMethod
encode the method , which you want to use

###### Parameters
`contract_address`
`methodname`
`args` 
###### Return
`encode info`
###### Usage
```
SHELL

//Request

./box contract encode b5h5QdPdnZJrJGougGTaYK8QyKB5Gv5Pqg9 minter

//Response

encode information :07546172
```

### callContract

This interface can be used to call contracts
###### Parameters
`from` : The address used to send the transaction

`contract_address`

`amount`  

`gas_limit`

`nonce` The order in which the contract is executed must be from the beginning and in order

`data` Encoded contract source code

###### Returns
`transaction hash`
`contract address`
###### Usage

```
SHELL

//request
./box --wallet_dir keyfile  contract send b1fc1Vzz73WvBtzNQNbBSrxNCUC1Zrbnq4m b5eMCFy3RWDp4WnqYb8MPocu3KsVbcaE9Qj 0 1000000 7 07546172

//Response

Successful call,transaction hash:  c201a10f0c4714ea64842941e4490f78aa5080531cebd2ee108931ea7c0a6ffc
```

### getCode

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

### getlogs

This interface can be used to view estimate gas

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

## Transaction Information

### getTxCountByHash
You can get the number of transactions in a block through the hash of the block.
###### Parameters
`block_hash` : the hash of block 
###### returns
`txCountInfo`
###### Usage
```
SHELL

//Request

./box tx gettxcountbyhash a49f9608b69b22c6ee2e3717364beb3d4848f236b7b51b0e3ba654f41649ab4c

//Response

getTxCountByHash called
transaction amount : 1
```

### getTxCountByHeight
You can get the number of transactions in a block through the hash of the block.

###### Parameters
`height` the height of block  
###### returns
`txCountInfo`
###### Usage

```
SHELL

//Request

./box tx gettxcountbyheight 6596

//Response

getTxCountByHeigh  called
transaction amount : 1
```

### getTxByHash

You can get the transactions in a block through the hash of the block and tx_index.
###### Parameters
`block_hash` : the hash of block

`index` of the tx : the index of tx in the block
###### returns
`transaction info`
###### Usage

```
SHELL

//Request 

./box tx gettxbyhash a49f9608b69b22c6ee2e3717364beb3d4848f236b7b51b0e3ba654f41649ab4c 0

//response

getTxByHash  called
Transaction : Transaction
Version:	1
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	0000000000000000000000000000000000000000000000000000000000000000
----Index:	4294967295
--ScriptSig:	0x3032313963343030
--Sequence:	4294967295
Vout:	Array
--0	:TxOut
--Value:	5000000000
--ScriptPubKey:	0x623131346365383630353637383665333431353533306638636337333966623431346138373433356234623631343739356436386562636136306663653732613165643866623532303333656633393762626338616630386335313930303030303030303030303030383030303030303030303030303030303030383030636139613362303030303030303030343030303030303030
Data:	Data
--Type:	1
--Content:	0x6261363130323166
Magic:	0
LockTime:	0

```

### getTxByHeight

###### Parameters
`height` : the height of the block

`index`  : the index of transaction in the block 
###### returns
`transaction info`
###### Usage

```
SHELL

//request

./box tx gettxbyheight 6596 0

//Response

getTxByHeight  called
Transaction : Transaction
Version:	1
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	0000000000000000000000000000000000000000000000000000000000000000
----Index:	4294967295
--ScriptSig:	0x3032313963343030
--Sequence:	4294967295
Vout:	Array
--0	:TxOut
--Value:	5000000000
--ScriptPubKey:	0x623131346365383630353637383665333431353533306638636337333966623431346138373433356234623631343739356436386562636136306663653732613165643866623532303333656633393762626338616630386335313930303030303030303030303030383030303030303030303030303030303030383030636139613362303030303030303030343030303030303030
Data:	Data
--Type:	1
--Content:	0x6261363130323166
Magic:	0
LockTime:	0

```

### viewtxdetail

you can view the detail of the transaction by the hash of the transaction
###### Parameters
`transaction hash` 
###### returns
`transaction info`
###### Usage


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

### fetchutxos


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


 
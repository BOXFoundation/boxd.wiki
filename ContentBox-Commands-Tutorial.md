ContentBox command line tools provide some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, instructions are given using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* [Control Command](#control-commands)
  * [Debug Level](#debug-level)
  * [Get Block Height](#getblockheight)
  * [Get Block Hash](#getblockhash)
  * [Get Block](#getblock)
  * [Validate Address](#validateaddress)
  * [Sign Message](#signmessage)
* [Wallet Command](#wallet-commands)
  * [New Account](#newaccount)
  * [List Accounts](#listaccounts)
  * [Dump Private Key](#dumpprivkey)
* [Transaction Command](#transaction-commands)
  * [Send From](#sendfrom)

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
./box ctl getblockhash 1234

HTTP
http --json localhost:19190/v1/ctl/getblockhash height=1234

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
./box ctl getblockheader 347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

Response
BlockHeader
Version:	0
PrevBlockHash:	a087a08f934d1626641c6e17fda55bb6e84cd882c8473d5b60364dad4360016c
TxsRoot:	5050e6dfd4af4c8edecb0b3780e5ae0f301854fdaec405e8da4b2784446bbf81
TimeStamp:	1540009215716062000
Magic:	0
ConsensusRoot:	0000000000000000000000000000000000000000000000000000000000000000

HTTP(Deprecated)
```

## getblock
GetBlock returns block info given a block hash
```
SHELL
./box ctl getblock  347e6f15ae6d495d77a1afe587cd7c35bba6da64d82adee5ada83a08508fbca9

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

## validateaddress
Validate address checks if the given address is valid
```
SHELL
./box ctl validateaddress b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm

Response
b1pXf4SkERk7FS1rbJ3SsuXLHA5zEzejFWm  is a valid address
```

## signmessage
Sign a message digest of 32 bytes using managed accounts
```
SHELL
./box ctl signmessage 01b7215f1d73ed85bf031fa15d44aa75abaa0a37112233445566778899001122 01b7215f1d73ed85bf031fa15d44aa75abaa0a37

Response
Signature:  304502210096ed85e89890ac6f636b84340981f69681ddb8f9f7c09d99e09d24dd1346aeaa0220063f3614d1a77c9ac8be26075b2d6ba72f7bb8a376d46676eb8a2ef2768c0630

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

# Transaction Commands

## sendfrom
Sendfrom function sends an amount of box from a managed account to another account. There are 3 internal steps during excution:
1. Get valid utxos of the managed account
2. Generate a transaction using part of the utxos and input params
3. Unlock the managed account and sign the transaction

```
SHELL
./box tx sendfrom 01b7215f1d73ed85bf031fa15d44aa75abaa0a37 338435f54a5d3854750f5a9dbadfdd3f12f419ec 50000
```
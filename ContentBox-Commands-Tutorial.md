ContentBox command line tools provides some commands to observe the blockchain status and control the server behavior. For some commands, http requests are also supported. In the following sections, usages are illustrated using both "./box" binary which can be compiled from boxd project source and "http" which is the command of [httpie tool](https://httpie.org/)

# Contents
* ControlCommand
  * [Debug Level](#debug-level)
  * [Get block height](#getblockheight)
  * [Get block hash](#getblockhash)
  * [Get block](#getblock)
  * [validate address](#validateaddress)
  * [sign message](#signmessage)

# control commands

## debug level
Sets the debug level of blockchain server, parameter new level must be one of debug|info|warning|error|fatal.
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
Get height of current tail block
```
SHELL
./box ctl getblockheight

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
./box ctl getblockhash 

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
Validate address checks if an address is valid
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


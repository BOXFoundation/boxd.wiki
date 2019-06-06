
以下是在ContentBox中发送事务并验证交易是否成功的简介。

## 准备账户

在ContentBox中，每个地址代表一个唯一的帐户。

准备两个帐户：发送令牌的地址（发送地址，称为“from”）和接收令牌的地址（接收地址，称为“to”）。
### 发送者

在本指南中，我们将把'b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz`作为发件人。 我们可以使用此地址与其他帐户生成交易。
当然，您可以在创建时使用自己的钱包地址。
#### 创建账户
```
./box wallet newaccount

//response
Please Input Your Passphrase
Created new account. Address:b1mi6ZCs3zpHfb72m141Be1jRQVf5LbMWuC
```
#### 获取测试币

```
echo '{"addr":"b1mi6ZCs3zpHfb72m141Be1jRQVf5LbMWuC","amount":200}' | http POST  http://localhost:19190/v1/faucet/claim
```

### 接收者

创建一个新帐户来接收币。


```
SHELL

$ ./box wallet newaccount

and you will input a Passphrase, Do not forget this passphrase.
 
RESPONSE
Created new account. Address:b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1
```

>新账户的Keystore文件位于../src/github.com/BOXFoundation/boxd/keyfile/

## 启动节点

```
./startnode 1
```
或者
```
./box start --config=./.devconfig/.box-1.yaml
```


## 与节点交互
ContentBox为开发人员提供HTTP API，gRPC API进行节点交互。我们将介绍如何发送交易。

### 检查地址
检查给定地址是否有效
```
SHELL
./box ctl validateaddress b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz

RESPONSE
validateing address b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz
b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz  is a valid address

```


### 检查账户余额

获取发件人的账户`b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz的余额


```
echo '{"addrs":["b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz"]}'| http post localhost:19190/v1/tx/getbalance

RESPONSE

{
    "balances": [
        "949895"
    ],
    "code": 0,
    "message": "ok"
}

```
检查接收者的帐户余额。
```
echo '{"addrs":["b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1"]}'| http post localhost:19190/v1/tx/getbalance

RESPONSE

{
    "balances": [
        "0"
    ],
    "code": 0,
    "message": "ok"
}

```

### 发送交易

#### 签名&发送
我们通过离线签署交易，然后将签名的交易字符串发送出去。
>此方法非常安全，因为您无需通过Internet传输私钥。

首先，创建一个未签名的交易

```
./box tx maketx b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1eS3j8bVa4epiBjvfvw8jnzsN167fjhP8a 5000 0
```
你会得到一些像这样的信息。请保存对应于`raw transaction`和`rawMsgs`的字符串
![avatar](picture/maketx.jpg)

然后，对交易进行签名，获取交易的序列化字符串。您需要输入交易的序列字符串和交易发起者的地址。签名过程在本地完成。
```
./box tx signrawtx 12260a240a2037f7c2ab1b566c82c6d440e9c0019abc763f74c169672f6381684bb85ba1fbdf10011a1e08d00f121976a914748bf96a02f1ef2f7d74c2874f8a8345a1d66de388ac1a2108c8f7eadc03121976a91431ad4d5651e280d00ba4b2ec3d9588e9e782759888ac b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz
```
你会得到这样的信息。请保存原始交易字符串。
![avator](picture/signrawtx.png)

最后，将事务发送出去！输入的数据是本地签名的事务序列。
```
./box tx sendrawtx 1291010a240a2037f7c2ab1b566c82c6d440e9c0019abc763f74c169672f6381684bb85ba1fbdf10011269463044022072491da68350af806bff6bd3a3449d9b4eceabee7dd6a6e98b48134dd1bf0128022009ec6eb184cab540edd124e9adc07f75e5fdd138e54cc57b6ae32302bfadb7852102f32aa1ffea2f31794949747b8655794a6fac1f2517c1e1d94bcd7de8a5eb034f1a1e08d00f121976a914748bf96a02f1ef2f7d74c2874f8a8345a1d66de388ac1a2108c8f7eadc03121976a91431ad4d5651e280d00ba4b2ec3d9588e9e782759888ac
```
```
//response
sendrawtx called
4d7f179d32fa80f64f9a7f893c7cdfa26e35dc8dcd19371120f863e605362da2
```
当返回一串交易哈希时，事务已成功发送！


#### 解锁 & 发送
Sendfrom函数从一个帐户向另一个帐户发送一定数量的币（这种方式不安全）：执行期间有3个内部步骤。

`1`.获取帐户的有效的utxos

`2`.使用部分utxos和输入参数生成一个事务

`3`.解锁托管帐户并签署交易

```
./box tx sendfrom b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1 50000

RESPONSE

Tx Hash: 8c7bbc9127b3efa900468a136053726b357bb3c7a8673075185f057ae6f47421
Transaction
Version:	0
Vin:	Array
--0	:TxIn
--PrevOutPoint:	OutPoint
----Hash:	e627d72307ab202a59cc12244b7a958dc7b54f5ec206721535e4429bab5bc0b3
----Index:	0
--ScriptSig:	0x343633303434303232303165333738393338373765666265656431636465633865336137323234383031663034653130346632633166383266363933306234383366386337613765636530323230356230326533353661386538316238363737323565663331633832633261326564356230353338386438623464383462366531356361633861323633643862373231303266333261613166666561326633313739343934393734376238363535373934613666616331663235313763316531643934626364376465386135656230333466
--Sequence:	0
Vout:	Array
--0	:TxOut
--Value:	50000
--ScriptPubKey:	0x3736613931343838366436383732343938393531373439316539326334323061383230613965396435623431643638386163
--1	:TxOut
--Value:	449995
--ScriptPubKey:	0x3736613931343331616434643536353165323830643030626134623265633364393538386539653738323735393838386163
Data:	Nil
Magic:	0
LockTime:	0
```

### 查看交易

125/5000
成功发送交易后我们会得到一个`txhash`。 txhash值可用于查询交易细节。
```
 echo '{"hash":"8c7bbc9127b3efa900468a136053726b357bb3c7a8673075185f057ae6f47421"}' | http POST http://127.0.0.1:19190/v1/tx/detail

RESPONSE

 {
    "block_height": 8154,
    "block_time": "1555404780",
    "code": 0,
    "detail": {
        "hash": "8c7bbc9127b3efa900468a136053726b357bb3c7a8673075185f057ae6f47421",
        "vin": [
            {
                "prev_out_detail": {
                    "addr": "b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz",
                    "script_disasm": "OP_DUP OP_HASH160 31ad4d5651e280d00ba4b2ec3d9588e9e7827598 OP_EQUALVERIFY OP_CHECKSIG",
                    "script_pub_key": "76a91431ad4d5651e280d00ba4b2ec3d9588e9e782759888ac",
                    "type": "pay_to_pubkey_hash",
                    "value": "500000"
                },
                "prev_out_point": "8iPmF8iah79B1b6QDZXasukF6ZQ7sEH1WrspeCYUd41XCn3ooFm",
                "script_sig": "46304402201e37893877efbeed1cdec8e3a7224801f04e104f2c1f82f6930b483f8c7a7ece02205b02e356a8e81b867725ef31c82c2a2ed5b05388d8b4d84b6e15cac8a263d8b72102f32aa1ffea2f31794949747b8655794a6fac1f2517c1e1d94bcd7de8a5eb034f",
                "sequence": 0
            }
        ],
        "vout": [
            {
                "addr": "b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1",
                "script_disasm": "OP_DUP OP_HASH160 886d68724989517491e92c420a820a9e9d5b41d6 OP_EQUALVERIFY OP_CHECKSIG",
                "script_pub_key": "76a914886d68724989517491e92c420a820a9e9d5b41d688ac",
                "type": "pay_to_pubkey_hash",
                "value": "50000"
            },
            {
                "addr": "b1YLUNwJD124sv9piRvkqcmfcujTZtHhHSz",
                "script_disasm": "OP_DUP OP_HASH160 31ad4d5651e280d00ba4b2ec3d9588e9e7827598 OP_EQUALVERIFY OP_CHECKSIG",
                "script_pub_key": "76a91431ad4d5651e280d00ba4b2ec3d9588e9e782759888ac",
                "type": "pay_to_pubkey_hash",
                "value": "449995"
            }
        ]
    },
    "message": "",
    "status": "onchain",
    "version": 0
}


```
`Code`字段可以是0，-1

`0`：**成功**。 这意味着它意味着事务已在链上提交并且其执行成功。

`-1`：**失败**。 这意味着事务已在链上提交但执行失败。




### 再次检查
我们重新查看一次接收者的账户，看看交易是否真正的完成
```


echo '{"addrs":["b1gFAdBjy8gu3vFRbg1qJEXtiV9xZTVTKx1"]}'| http post localhost:19190/v1/tx/getbalance

RESPONSE

{
    "balances": [
        "50000"
    ],
    "code": 0,
    "message": "ok"
}

```
在这里显示的一个余额，即已执行的所有成功转账的总和。




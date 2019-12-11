共识机制是区块链的核心技术，区块链的技术越来越多的应用于现实，共识机制也在不断的改进，boxd是基于dpos开发的区块链。Dops是基于投票选举出来的共识算法，持币人选出几个代表的结点来运营网络。Dpos机制中由持币者选出生产者，生产者不称职，就会被随时投票出局。Dpos算法会要求系统做三件事情：
1. 随机指定矿工结点的出场顺序；
2. 不按照顺序生产的区块是无效的；
3. 每过一个周期洗牌依稀，打乱原有的顺序；
相对于之前的共识机制，Dpos的有点主要有两个方面：
1. 相对于其他的机制，共识达成的周期要比短很多，确认速度加速了不少
2. Dpos也会将一部分的奖励给网络维护的结点和投票这，作为社区的维护的奖励
boxd是基于bpos共识机制实现的区块链，因此衍生出来了朝代、投票、质押、得分、分红的概念。
# 朝代
在bpos中把节点出块划分为多个周期，每个周期称之为一个朝代（dynasty）。每个朝代结束，需要重新由系统自动计算参与竞选节点的得分，然后基于得分选出当前朝代的出块节点。每个朝代会持续一段时间，同一个朝代出块节点会保持不变，当切换到下一个朝代的时候，会基于当前参选的所有节点重新计算得分，来决定下一个朝代的出块节点。

每个朝代的最后一个块的记账节点，称之为终结者（terminator）。终结者会结束当前朝代，分发记账节点收益，并过渡到下一个朝代，完成朝代更迭。如果当前终结者没有完成当前朝代的终结，这个块其他节点将不予接收，下一个记账人会成为新的终结者。

整个朝代更迭过程由系统预处理合约自动完成。为了防止朝代更迭过程中可能出现的分叉而导致朝代更迭回滚等比较复杂的情况，我们约定，新的朝代第一个记账人只有在上一个朝代最后一个区块完全确认以后，才可以继续出块。

关于区块的完全确认，是指区块的不可逆转，即使出现分叉，已经被完全确认的区块也不会被回滚。Contentbox使用拜占庭容错技术（Byzantine Fault Tolerance BFT）来实现高效的区块完全确认。

在boxd中一个朝代的周期目前是250个块。

# 投票

在一个朝代中第100个块和到第200个块之间是投票期，在投票期内可以进行赎回，但是赎回的box之后，会有50个快的冻结期，必须是在50个块之后，才能到账。

在第249个块的时候，进行分红，并且根据各个结点的得分确定下一个出块结点。

得分的计算：

# 质押

质押期是前100个块，质押需要1,800,000box，可以在下一个朝代的质押期可以赎回质押。

浏览器里面在质押box成为超级结点的时候，输入的peerid，是在你自己配置的挖矿结点起来的时候生成的peerkey文件，你可以通过命令行`./box util showpeerid -i=结点的配置文件peerkey的路径`获得你自己的peerid，通过质押，可以成为候选结点，在本轮投票结束后，计算得分，看是否可以成为下一个朝代的超级结点，竞争出块。

挖矿的配置

下面是你自己起一个超级结点的配置方式，并且连接到dev环境，同步dev现在的数据

```
network: testnet
workspace: .devconfig/ws1
database:
    name: rocksdb
log:
    out:
        name: stderr # stdout|stderr|null
    level: debug # debug|info|warning|error|fatal
    formatter:
        name: text # json|text
    hooks:
        - name: filewithformatter
          options:
              filename: box.log
              maxlines: 100000
              # daily: true
              # maxsize: 10240000
              rotate: true
              level:  4 # 0:panic, 1:fatal, 2:error, 3:warning, 4:info, 5:debug
p2p:
    key_path: peer.key
    port: 19199
    seeds:
        - "/ip4/超级结点的IP地址/tcp/端口/p2p/超级结点的peerID"(你所连接的超级结点的ip和它的端口和peerid)
    bucket_size: 16
    latency: 10
    conn_max_capacity: 200
    conn_load_factor: 0.8
    relay_size: 32
rpc:
    port: 19191
    http:
        port: 19190
    faucet:
        keyfile: ./integration_tests/.devconfig/keyfile/pre.keystore
        white_list:
            - 161.117.80.37
            - 127.0.0.1

    subscribe_blocks: true
    subscribe_logs: true
bpos:
    keypath: key.keystore
    enable_mint: false
    passphrase: 1
pprof: "0.0.0.0:8888"
metrics:
    enable: false
    host: http://localhost:8086
    db: box
    user: 
    password:
    tags: [region:us-west, host:box-1]
wallet:
    enable: true
    utxo_cache_time: 1
```


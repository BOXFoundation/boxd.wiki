## Golang环境搭建

|Components|Version|Description|
|--|--|--|
|[Golang](https://golang.org/)|>=1.11|Go程序设计语言|
|[RocksDB](https://rocksdb.org/)|>=5.0.1|用于键值数据的高性能嵌入式数据库|

我们将分别介绍Mac OSX和Linux下环境的构建。
### Mac OSX
在Mac中，我们建议使用 [homebrew](https://brew.sh/) 来安装程序。
```
# Go
brew install go

export GOPATH=/path/to/workspace

go get -u github.com/kardianos/govendor

# RocksDB
brew install rocksdb

```
> GOPATH定义了我们的工作区，所有源代码都应放在GOPATH下。

### Linux

```
# Go
wget https://dl.google.com/go/go1.9.3.linux-amd64.tar.gz

tar -C /usr/local -xzf go1.9.3.linux-amd64.tar.gz

export PATH=$PATH:/usr/local/go/bin

export GOPATH=/path/to/workspace

# RocksDB
apt-get -y install build-essential libgflags-dev libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev libzstd-dev
 
git clone https://github.com/facebook/rocksdb.git

cd rocksdb && make shared_lib && make install-shared
```
## 编译Contentbox
### 下载源代码
您可以使用以下说明直接下载最新版本的Contentbox源代码。
```
go get github.com/BOXFoundation/boxd

go mod vender
```
### 编译
```
make
```


## 运行Contentbox
现在你可以在本地启动私有链。我们需要在启动之前进行节点的设置。
节点配置文件的位置在`boxd / .devconfig / .box-1.yaml`中
```
network: mainnet
workspace: .devconfig/ws1
database:
    name: rocksdb
log:
    out:
        name: stderr 
        # 共有五种级别： debug|info|warning|error|fatal
    level: debug 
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
    bucket_size: 16
    latency: 10
    conn_max_capacity: 200
    conn_load_factor: 0.8
    relay_size: 32
rpc:
    # 设置rpc的端口号
    port: 19191
    http:
        port: 19190
    faucet_keyfile: ./keyfile/key1.keystore
dpos:
    keypath: key.keystore
    # 此选项用来设置是否是矿工节点
    enable_mint: true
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
    cache_size: 512
    utxo_cache_time: 10
```
配置完成后，启动此节点。
```
./box start --config=./.devconfig/.box-1.yaml
```
>此时私有链启动，它与Contentbox主网络和测试网络无关。


![avator](picture/startnode.png)

以下日志输出表明启动成功。
![avator](picture/blocklog.png)



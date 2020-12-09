
#### 1. 系统要求

Filecash 可以在 Linux 和 MacOS 上运行，不支持 Windows 系统。本篇教程将在 Ubuntu 18.04 系统上进行操作。

##### 1.1 硬件配置

Filecash 目前支持 4GiB 的扇区，其他尺寸扇区将会陆续开放。成为矿工的最小存储空间为 100GiB。教程使用的配置为 2TB 硬盘空间, 8核CPU, 128GB内存。

##### 1.2 系统依赖

运行需要系统安装如下依赖库：
- go (1.14)
- gcc (7.4.0 or higher)
- go (1.14)
- gcc (7.4.0 or higher)
- git (version 2 or higher)
- bzr (some go dependency needs this)
- jq
- pkg-config
- opencl-icd-loader
- opencl driver (like nvidia-opencl on arch) (for GPU acceleration)
- opencl-headers (build)
- rustup (proofs build)
- llvm (proofs build)
- clang (proofs build)

Ubuntu 安装依赖库命令为：

```bash
  sudo apt update
  sudo apt install mesa-opencl-icd ocl-icd-opencl-dev hwloc libhwloc-dev gcc git bzr jq pkg-config curl -y
  sudo apt upgrade -y
```

Go 环境安装命令为:

```bash
sudo apt-get install software-properties-common -y
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get update
sudo apt-get install golang-1.14-go -y
export PATH=$PATH:/usr/lib/go-1.14/bin
```

#### 2 安装

##### 2.1 直接安装 (目前只适配Ubuntu18.04系统)
从 [https://github.com/filecash/lotus/releases](https://github.com/filecash/lotus/releases) 下载编译好的二进制文件，解压导入系统 /usr/local/bin 目录即可。

##### 2.2 编译安装 (目前不可用，代码未全部开源，编译会失败)

###### 2.2.1 克隆代码
```bash
git clone https://github.com/filecash/lotus_builder
cd lotus_builder/
```

###### 2.2.2 编译安装

```bash
bash builder -a
cd lotus/
make install
```
#### 3 加入Filecash主网

##### 3.1启动节点

首先启动 Filecash 守护进程，建议让  Filecash 守护进程在后台保持运行，因此可以使用 screen，screen 是一个窗口管理工具，可以让 Linux 窗口保持在后台运行，通过以下命令安装和在后台保持运行 Filecash 守护进程：

```bash
apt install screen 
screen -S lotus
lotus daemon
```

守护进程启动后，按下 CTRL+A+D 来退出当前窗体。之后可以使用 screen -ls 来查看后台窗体列表，screen –r lotus 

###### 3.1.1 Snapshots
```
# 1.Backup private key:
  lotus wallet export f1xxxxxxxx > f1xxxxxxxx.key
or
  lotus wallet export f3xxxxxxxx > f3xxxxxxxx.key
# 2. Close all Lotus programs
# 3. Rename the Lotus directory:
  mv ~/.lotus  ~/.lotus-bak
# 4. The wget download snapshot file: (at 2 a.m. every day update snapshot file on the same day)
  wget https://snapshot.file.cash/fic-snapshot-20201209.car
# 5. Import snapshot file:
  lotus daemon --import-snapshot fic-snapshot-20201209.car
```

##### 3.2 创建钱包

创建钱包
```bash
lotus wallet new bls
```

从交易所购买FIC(Filecash)，提现到申请的钱包地址。
```bash
owner=`lotus wallet list`
```

##### 3.3 创建矿工

创建矿工：
```bash
lotus-miner init --owner=$owner --sector-size=4GiB
```

等待链上确认，创建完成日志会输出"Miner successfully created, you can now start it with 'lotus-miner run'"


#### 4 启动miner节点

##### 4.1 复制~/.lotus/api ~/.lotus/token 到lotus-miner机器~/.lotus目录

##### 4.2 运行下面命令启动挖矿节点（可以使用上述提到过的 screen 命令来在后台运行）：
```bash
screen -S miner
lotus-miner run
```

##### 4.3 下发一个密封任务
```bash
lotus-miner sectors pledge
```

##### 4.4 查看任务状态
```bash
lotus-miner sealing jobs
```

#### 5 新增最终落盘路径

##### 5.1 最终落盘路径 "/opt/miner_store"
```bash
lotus-miner storage attach --store --weight=10 --init /opt/miner_store
```

##### 5.2 修改 "~/.lotusminer/sectorstore.json"
```bash
  # modify "~/.lotusminer/sectorstore.json"
  num=`grep -i "\"CanStore\": false" ~/.lotusminer/sectorstore.json |awk '{print length($0)}'`
  if [ -z $num ]; then
    sed -i "s/\"CanStore\": true/\"CanStore\": false/g"  ~/.lotusminer/sectorstore.json
  fi
```

#### 6 搭建挖矿集群

##### 6.1 修改 "~/.lotus/config.toml" 里面ListenAddress的IP
```bash
[API]
  ListenAddress = "/ip4/<lotus IP>/tcp/1234/http"
```

##### 6.2 修改 "~/.lotusminer/config.toml" 里面ListenAddress的IP
```bash
[API]
  ListenAddress = "/ip4/<miner IP>/tcp/2345/http"
```

##### 6.3 复制文件
复制 ~/.lotus/api ~/.lotus/token 到lotus-miner机器 ~/.lotus 目录

复制 ~/.lotusminer/api ~/.lotusminer/token 到lotus-worker机器 ~/.lotusminer 目录

##### 6.4 根据实际需求启动不同功能的lotus-worker
```bash
#: lotus-worker run -h
   --addpiece                    enable addpiece (default: true)
   --precommit1                  enable precommit1 (32G sectors: 1 core, 128GiB Memory) (default: true)
   --precommit2                  enable precommit2 (32G sectors: all cores, 96GiB Memory) (default: true)
   --commit                      enable commit (32G sectors: all cores or GPUs, 128GiB Memory + 64GiB swap) (default: true)
   --precommit1max value         Allow the maximum number of simultaneous tasks for precommit1, default value: 0 (default: 0)
   --precommit2max value         Allow the maximum number of simultaneous tasks for precommit2, default value: 0 (default: 0)
   --commitmax value             Allow the maximum number of simultaneous tasks for commit1, default value: 0 (default: 0)
   --group value                 Allow the maximum number of simultaneous tasks for commit2, default value: 65535 (default: "all")
```


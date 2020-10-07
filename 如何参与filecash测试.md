
#### 1. 系统要求

Filecash 可以在 Linux 和 MacOS 上运行，不支持 Windows 系统。本篇教程将在 Ubuntu 18.04 系统上进行操作。

##### 1.1 硬件配置

Filecash 目前支持 4GiB 的扇区，其他尺寸扇区将会陆续开放。成为矿工的最小存储空间为 100GiB。教程使用的配置为 2TB 硬盘空间, 8核CPU, 16GB内存。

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
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev gcc git bzr jq pkg-config curl -y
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

*前期出于保护项目的考虑，测试阶段只会开放部分源代码，在主网上线前开源全部代码。如果想加入Filecash测试，请使用编译好的[二进制程序](https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1)，目前只适配Ubuntu18.04系统。*

从 [https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1](https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1) 下载编译好的二进制文件，解压导入系统 /usr/local/bin 目录即可。


##### 2.2 编译安装 (目前不可用，代码未全部开源，编译会失败)

###### 2.2.1 克隆代码
```bash
git clone https://github.com/filecash/lotus.git --branch filecash/testnet-v0.7.0
cd lotus/
```

###### 2.2.2 编译安装

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
make all 
sudo make install
```
#### 3 加入测试网

##### 3.1启动节点

首先启动 Filecash 守护进程，建议让  Filecash 守护进程在后台保持运行，因此可以使用 screen，screen 是一个窗口管理工具，可以让 Linux 窗口保持在后台运行，通过以下命令安装和在后台保持运行 Filecash 守护进程：

```bash
apt install screen 
screen -S lotus
lotus daemon
```

守护进程启动后，按下 CTRL+A+D 来退出当前窗体。之后可以使用 screen -ls 来查看后台窗体列表，screen –r lotus 

##### 3.2 创建钱包

创建钱包
```bash
lotus wallet new bls
```

获取钱包地址，并在 [水龙头](http://faucet.testnet.file.cash/) 领取测试币。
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

运行这个命令启动挖矿节点（可以使用上述提到过的 screen 命令来在后台运行）：

```bash
screen -S miner
lotus-miner run
```

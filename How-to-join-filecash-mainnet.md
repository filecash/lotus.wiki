
#### 1. System Requirements

Filecash supports Linux and MacOS now, does not support Windows. This article will describe how to join Filecash mainnet step by step on Ubuntu 18.04.

##### 1.1 Hardware

Filecash supports sector size with 4GB，other sector size will be used. An available miner should provide at least 100GB storage space. In this article, we use the device with 8 cores, 128GB RAM and 2TB storage space.

##### 1.2 Dependency

Filecash is dependent by:：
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

The Ubuntu installation dependent librarys command is:

```bash
sudo apt update
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev hwloc libhwloc-dev gcc git bzr jq pkg-config curl -y
sudo apt upgrade -y
```

The Go environment installation command is:

```bash
sudo apt-get install software-properties-common -y
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt-get update
sudo apt-get install golang-1.14-go -y
export PATH=$PATH:/usr/lib/go-1.14/bin
```

#### 2 Install

##### 2.1 Installation (Only Ubuntu18.04 system configurable at the moment.)

Please download the compiled binary program at [https://github.com/filecash/lotus/releases](https://github.com/filecash/lotus/releases), then extract and import the file to the /usr/local/bin directory.

##### 2.2 Compile and install (Currently unavailable, the code is not all open source, compilation will fail)

###### 2.2.1 Clone

```bash
git clone https://github.com/filecash/lotus_builder
cd lotus_builder/
```

###### 2.2.2 Compile & Install

```bash
bash builder -a
cd lotus/
make install
```

#### 3 Join Filecash network

##### 3.1 Launch Node

Launch lotus daemon firstly via screen.

```bash
apt install screen 
screen -S lotus
lotus daemon
```

After the daemon is started, press CTRL+A+D to exit the current window.After that, you can use screen -ls to view the list of background windows，screen –r lotus 

##### 3.2 Create Wallet

Create Wallet
```bash
lotus wallet new bls
```


```bash
owner=`lotus wallet list`
```

##### 3.3 Register Miner

Register Miner：
```bash
lotus-miner init --owner=$owner --sector-size=4GiB
```

Waiting for confirmation on the chain, the creation log will output"Miner successfully created, you can now start it with 'lotus-miner run'"


#### 4 Start Mining

Run this command to start the mining node (you can use the screen command mentioned above to run in the background):

```bash
screen -S miner
lotus-miner run
```

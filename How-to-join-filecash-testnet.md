
#### 1. System Requirements

Filecash supports Linux and MacOS now. At least 16GB RAM is required. This article will describe how to join EpiK Protocol Test step by step on Ubuntu 18.04.

##### 1.1 Hardware

Filecash supports sector size with 4GB，other sector size will be used. An available miner should provide at least 100GB storage space. In this article, we use the device with 8 cores, 16GB RAM and 2TB storage space.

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
sudo apt install mesa-opencl-icd ocl-icd-opencl-dev gcc git bzr jq pkg-config curl -y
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

*In the early stage, for the sake of protecting the project, only part of the source code will be opened in the testing stage, and all the code will be opened before the main network comes online. Please proceed with [the complied binary program](https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1) if you hope to join Filecash testnet. Only Ubuntu18.04 system configurable at the moment.*
 
Please download the compiled binary program at [https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1](https://github.com/filecash/lotus/releases/tag/filescash-incentive-testnet-v0.7.0-beta1), then extract and import the file to the /usr/local/bin directory.

##### 2.2 Compile and install (Currently unavailable, the code is not all open source, compilation will fail)

###### 2.2.1 Clone

```bash
git clone https://github.com/filecash/lotus.git --branch filecash/testnet-v0.7.0
cd lotus/
```

###### 2.2.2 Compile & Install

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env
make all 
sudo make install
```

#### 3 Trial test network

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

obtain the wallet address, and receive test coins at  [faucet](http://faucet.testnet.file.cash/).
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

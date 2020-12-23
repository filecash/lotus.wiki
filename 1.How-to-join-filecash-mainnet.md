
#### 1. System Requirements

Filecash supports Linux and MacOS now, does not support Windows. This article will describe how to join Filecash mainnet step by step on Ubuntu 18.04.

##### 1.1 Hardware

Filecash supports sector size with 4GB，other sector size will be used. An available miner should provide at least 100GB storage space. In this article, we use the device with 8 cores, 128GB RAM, Graphics Card memory is not less than 8196MB, 2TB storage space.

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

#### 3 Join Filecash Mainnet

##### 3.1 Launch Node

First start the Filecash daemon. It is recommended to keep the Filecash daemon running in the background, so you can use screen, a window management tool that can keep Linux windows running in the background. Install and keep the Filecash daemon running in the background through the following commands:

```bash
apt install screen 
screen -S lotus
lotus daemon
```

After the daemon is started, press CTRL+A+D to exit the current window.After that, you can use screen -ls to view the list of background windows，screen –r lotus 

###### 3.1.1 Snapshot to restore node data
```
# 1. Backup private key:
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

##### 3.2 Create Wallet

Create Wallet
```bash
lotus wallet new bls
```

Purchase FIC (Filecash) from exchanges and withdraw them to the applied wallet address: 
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

##### 4.1 Copy ~/.lotus/api ~/.lotus/token to the lotus-miner machine ~/.lotus

##### 4.2 Run this command to start the mining node (you can use the screen command mentioned above to run in the background):
```bash
screen -S miner
lotus-miner run
```

##### 4.3 Issue a sealing task
```bash
lotus-miner sectors pledge
```

##### 4.4 Check the task status
```bash
lotus-miner sealing jobs
```

#### 5 Add final storage path

##### 5.1 Final storage path "/opt/miner_store"
```bash
lotus-miner storage attach --store --weight=10 --init /opt/miner_store
```

##### 5.2 modify "~/.lotusminer/sectorstore.json"
```bash
  # modify "~/.lotusminer/sectorstore.json"
  num=`grep -i "\"CanStore\": false" ~/.lotusminer/sectorstore.json |awk '{print length($0)}'`
  if [ -z $num ]; then
    sed -i "s/\"CanStore\": true/\"CanStore\": false/g"  ~/.lotusminer/sectorstore.json
  fi
```

#### 6 Build a mining cluster

##### 6.1 Modify the IP of ListenAddress in "~/.lotus/config.toml"
```bash
[API]
  ListenAddress = "/ip4/<lotus IP>/tcp/1234/http"
```

##### 6.2 Modify the IP of ListenAddress in "~/.lotusminer/config.toml"
```bash
[API]
  ListenAddress = "/ip4/<miner IP>/tcp/2345/http"
```

##### 6.3 Copy files
Copy ~/.lotus/api ~/.lotus/token to the lotus-miner machine ~/.lotus

Copy ~/.lotusminer/api ~/.lotusminer/token to the lotus-worker machine ~/.lotusminer

##### 6.4 Start lotus-worker with different functions according to actual needs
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

Some notes to help getting started with mining... 

## My setup

* OS: Ubuntu 16.04
* GPU: Nvidia GTX 1080Ti

## Installing graphic card drivers

Update your system:

```
sudo apt-get update -y && sudo apt-get upgrade -y
sudo apt-get install -y linux-headers-$(uname -r)
```

Then install proprietary Nvidia drivers through a non-official repository:

```
sudo apt-add-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install -y \
    nvidia-387 \
    nvidia-cuda-toolkit \
    clinfo
```

Check your driver installation: 

```
nvidia-smi

clinfo
```
Both commands should return information about your card.

## Find a pool

To make efficient mining, it's better to mine with other people. It makes your rewards more predictable because you share the hash search. When someone find a hash the reward is shared with all the members of the pool. So, even if you don't find anything you can take advantage of the others rewards. 

To join others, you have to find a pool online. Every coins propose a pool list on their website, it's super easy to find one.

## Online wallet

The simplest way to have a wallet in any cruptocurrency is to open an account on Cryptopia.

http://cryptopia.co.nz/

In the balance section you can look for your coin type. Once you coin type found, you can click on the deposit button (green download icon) to claim an address. Then you will use this address when you will mine. The pool you are connected on will store your reward on this wallet.

## Mining Ethereum

First install required softwares:

```
sudo add-apt-repository ppa:ethereum/ethereum
sudo sed 's/jessie/vivid/' -i /etc/apt/sources.list.d/ethereum-ethereum-*.list
sudo apt-get update
sudo apt-get install ethereum
```

### Ethereum client (geth)

The ethereum client is needed to retriev the blockchain and to create your wallet.

You can create you wallet with a simple command:

```
geth account new
```



## Mining

Download the right ethminer binary (not the one from PPA). For this go to this URL:

https://github.com/ethereum-mining/ethminer/releases

If you want to benchmark your mining, you can type:

```
ethminer -M -G
```

Start the eth client to keep the blockchain synchronized:

```
geth --rpc
```

While the eth client is up, choose a pool and start mining:

```
./ethminer  --farm-recheck 200 -G -S eu1.ethermine.org:4444 -FS us1.ethermine.org:4444 -O 0xYourWalletAddress
```

### Reference

https://www.meebey.net/posts/ethereum_gpu_mining_on_linux_howto/

## Mining CREA coins

### Install miner (sgminer)

Grab dependencies:

```
sudo apt-get update
sudo apt-get install \
    libcurl4-openssl-dev \
    pkg-config \
    libtool \
    libncurses5-dev \
    git \
    ocl-icd-opencl-dev \
    dh-autoreconf
```

Then build SG Miner:

```
git clone https://projects.owldevelopers.tk/cryptocoin/sgminer-gm
cd sgminer-gm
git submodule init
git submodule update
./autogen.sh
CFLAGS=”-O2 -Wall” ./configure
make
sudo make install
```

### Run

```
sgminer -k keccakc -o stratum+tcp//stratum.rapidpools.com:3032 -u yourWalletAddress -p x
```

### Reference

https://www.creativechain.org/mining-crea-with-keccak/


## Mining Zencash

```
sudo apt-get update -y && sudo apt-get upgrade -y
```

### Install miner (sgminer)

```
mkdir zen_miner
cd zen_miner
wget https://github.com/nanopool/ewbf-miner/releases/download/v0.3.4b/Zec.miner.0.3.4b.Linux.Bin.tar.gz
tar xvzf Zec.miner.0.3.4b.Linux.Bin.tar.gz
```

### Run

```
./miner --server eu.zenmine.pro --user yourWalletAddress --port 9009
```

### Reference

https://steemit.com/zencash/@masterdubs/mining-zencash-with-ubuntu-linux-and-gtx-1070

### Running your own pool

https://github.com/sammy007/open-ethereum-pool

Some notes to help getting started with mining... 

## My setup

* OS: Ubuntu 16.04
* GPU: Nvidia GTX 1080Ti

## Installing drivers

## Online wallet

The simplest way to have a wallet in any cruptocurrency is to open an account on Cryptopia.

http://cryptopia.co.nz/

In the balance section you can look for your coin type. Once you coin type found, you can click on the deposit button (green download icon) to claim an address. Then you will use this address when you will mine. The pool you are connected on will store your reward on this wallet.

## Mining Ethereum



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

```
2 – Compiling:
git clone https://projects.owldevelopers.tk/cryptocoin/sgminer-gm
cd sgminer-gm
git submodule init
git submodule update
autoreconf -i //If not work use ./autogen.sh
CFLAGS=”-O2 -Wall” ./configure
make
```

### Run

```
sgminer -k keccakc -o stratum+tcp//stratum.rapidpools.com:3032 -u yourWalletAddress -p x
```

### Reference

https://www.creativechain.org/mining-crea-with-keccak/

## Mining Zencash


### Install miner (sgminer)

### Run

```
./miner --server eu.zenmine.pro --user yourWallitAddress --port 9009
```

### Reference

https://steemit.com/zencash/@masterdubs/mining-zencash-with-ubuntu-linux-and-gtx-1070



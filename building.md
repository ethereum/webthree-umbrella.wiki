# Building
you can build cpp-ethereum using umbrella project or by cloning modules separately

## Building using umbrella project

```bash
git clone --recursive https://github.com/ethereum/webthree-umbrella
cd webthree-umbrella
mkdir build
cd build
cmake ..
make -j 8
```

## Building modules separately

```bash
# build third party libraries
git clone https://github.com/ethereum/webthree-helpers
cd webthree-helpers/utils
mkdir build
cd build
cmake ..
make -j 8
cd ../../..

# build libweb3core
git clone https://github.com/ethereum/libweb3core
cd libweb3core
mkdir build
cd build
cmake ..
make -j 8
cd ../..

# build libethereum
git clone https://github.com/ethereum/libethereum
cd libethereum
mkdir build
cd build
cmake ..
make -j 8
cd ../..

# build solidity
git clone https://github.com/ethereum/solidity
cd solidity
mkdir build
cd build
cmake ..
make -j 8
cd ../..

# clone web3.js
git clone https://github.com/ethereum/web3.js

# build webthree
git clone https://github.com/ethereum/webthree
cd webthree
mkdir build
cd build
cmake ..
make -j 8
cd ../..

# build mix
git clone https://github.com/ethereum/mix
cd mix
mkdir build
cd build
cmake ..
make -j 8
cd ../..

# build alethzero && alethone
git clone https://github.com/ethereum/alethzero
cd alethzero
mkdir build
cd build
cmake ..
make -j 8
cd ../..

```








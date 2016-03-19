# Building
You can build cpp-ethereum using umbrella project or by cloning modules separately. Note the default branch when cloning modules is `develop`.   For the umbrella, you can also use the `release` branch, which corresponds to the most recent versioned release of the codebase.

## Building using umbrella project (64-bit only)

```bash
git clone --recursive https://github.com/ethereum/webthree-umbrella
cd webthree-umbrella
git checkout release
git submodule update
mkdir build
cd build
cmake ..
make
```
_Note: The umbrella project **will not work for 32-bit builds**._ 

## Building modules separately

### Using our helper scripts

Instead of using the umbrella project one can also build each module and its dependencies separately. 

####1. Clone the helper repo

```bash
git clone https://github.com/ethereum/webthree-helpers
cd webthree-helpers
```

####2. Clone/update the repos for the project you want to build

Then issue this command if you want to say, get solidity and its dependencies:

```bash
scripts/ethupdate.sh --no-push --simple-pull --project solidity
```

Valid project values are:
 - webthree-helpers
 - libweb3core
 - libethereum
 - solidity
 - webthree
 - alethzero
 - mix
 - all

####3. Build the repos for the project you want to build

Finally issue this command to build solidity and its dependencies.

```bash
scripts/ethbuild.sh --no-git --cores $(nproc) --project solidity
```

As with above you can replace solidity for any project.

The value of `--cores` is the number of cores the underlying builder program will try to utilize for parallel building.

You can append any extra arguments to the end of the `ethbuild.sh` script and they will be simply forwarded to the cmake configure phase.

_On a **32-bit system** you will need to build **without the JIT**._

```bash
scripts/ethbuild.sh --no-git --cores $(nproc) --project all -DEVMJIT=OFF
```

#### Miscellaneous info about the helper scripts

Both `ethupdate.sh` and `ethbuild.sh` have their own set of arguments. To learn more about them issue a call for `--help`.

If you plan to use those scripts often we would advise copying them into some kind of user local binary directory that you have added to the `PATH`, like say `~/.local/bin` so that you can work without relative directories.

### Manual way

_Note: The manual instructions **do not work for 32-bit systems.**_

```bash
# build third party libraries
git clone https://github.com/ethereum/webthree-helpers
cd webthree-helpers
cd utils
mkdir build
cd build
cmake ..
make
cd ../../..

# build libweb3core
git clone https://github.com/ethereum/libweb3core
cd libweb3core
mkdir build
cd build
cmake ..
make
cd ../..

# build libethereum
git clone https://github.com/ethereum/libethereum
cd libethereum
mkdir build
cd build
cmake ..
make
cd ../..

# build solidity
git clone https://github.com/ethereum/solidity
cd solidity
mkdir build
cd build
cmake ..
make
cd ../..

# clone web3.js
git clone https://github.com/ethereum/web3.js
cd web3.js
cd ..

# build webthree
git clone https://github.com/ethereum/webthree
cd webthree
mkdir build
cd build
cmake ..
make
cd ../..

# build mix
git clone https://github.com/ethereum/mix
cd mix
mkdir build
cd build
cmake ..
make
cd ../..

# build alethzero && alethone
git clone https://github.com/ethereum/alethzero
cd alethzero
mkdir build
cd build
cmake ..
make
cd ../..

```

## Optional - Tests
To enable support for the common Ethereum unit tests (CEUT), clone the tests repository into the same path as cpp-ethereum and checkout the develop branch:

```
git clone https://github.com/ethereum/tests
cd tests
cd ..
```

You will also need to set the Tests Path in your bashrc/zshrc:
```
# - set ethereum tests path -
export ETHEREUM_TEST_PATH=/path/to/tests/
```



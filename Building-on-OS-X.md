# HERE BE DRAGONS!

> The OS X builds **will** break periodically.

It is impossible for us to avoid breaks because [both Homebrew and MacPorts are fundamentally unstable](https://github.com/ethereum/webthree-umbrella/issues/118) (they do not support pinning a version).  If you hit build breaks for OS X please look through the [Github issues](https://github.com/ethereum/webthree-umbrella/issues), and comment on an existing issue if one exists, or create a new issue if you are experiencing something new.  Please alert [C++ gitter channel](https://gitter.im/ethereum/cpp-ethereum) and we can try to get these issues resolved together.

Earlier versions of these instructions included details for both [Homebrew](http://brew.sh/) and [MacPorts](https://www.macports.org/), but given the minimal level of resourcing available to the ETHDEV C++ team, most of the work on OS X build maintenance is already volunteer work, so supporting two different packaging systems makes no sense.  As a community, let's try to keep the Homebrew build working.   If you use MacPorts then you are on your own.

These instructions **might** work for older OS X versions, but for best results use [OS X El Capital (10.11)](https://en.wikipedia.org/wiki/OS_X_El_Capitan).

# Before doing anything else ...

All OS X builds require you to install the [Homebrew](http://brew.sh) package manager.  Aside - Here's how to [uninstall Homebrew](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/FAQ.md#how-do-i-uninstall-homebrew), if you ever want to start again from scratch.

### With GUI

If you are planning to build the GUI apps then you **will** need to use [this workaround](https://github.com/ethereum/webthree-umbrella/wiki/QTBUG-50155-workaround) **before** doing any anything else. Thanks to [@area](https://github.com/area) for finding this.

### CryptoPP 5.6.2

You will need to be using CryptoPP 5.6.2. To determine your current version run `brew info cryptopp`. If your version does not match 5.6.2 run : 

```
cd /usr/local/Library
brew unlink cryptopp
brew uninstall cryptopp
brew cleanup
git checkout 29509ca6 /usr/local/Library/Formula/cryptopp.rb
brew install cryptopp
```

# Installing with Homebrew

And then, to install the Ethereum C++ components ...

```
brew tap ethereum/ethereum
brew install cpp-ethereum
brew linkapps cpp-ethereum
```

Or do `brew install cpp-ethereum --with-gui` if you want to build [AlethZero](https://github.com/ethereum/alethzero) and the [Mix IDE](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE) too.

Then `open /Applications/AlethZero.app`, `eth` (CLI) or `neth` (ncurses interface)

Here is the [Homebrew Formula](https://github.com/ethereum/homebrew-ethereum/blob/master/cpp-ethereum.rb) which details all the supported command-line options.

# Building from Source

Homebrew just wraps up the manual build process for the latest version of **webthree-umbrella** into a simpler command-line process.   If you want to run the steps yourself, here's how to do it.

### Prerequisites

* Install [xcode](https://developer.apple.com/xcode/download/)
* Install [XQuartz](http://xquartz.macosforge.org/landing/) X11 Window system if you want to build the GUI apps

### Install dependencies

    brew install boost --c++11 # this takes a while
    brew install boost-python --c++11 # optional, for serpent support
    brew install cmake cryptopp miniupnpc leveldb gmp jsoncpp libmicrohttpd libjson-rpc-cpp
    brew install homebrew/versions/v8-315
    brew install llvm --HEAD --with-clang

### Clone source code repository, including sub-modules

    git clone --recursive https://github.com/ethereum/webthree-umbrella.git
    cd webthree-umbrella

### EITHER generate makefile and build on command-line

    mkdir build
    cd build
    LLVM_DIR=/usr/local/Cellar/llvm/HEAD/share/llvm/cmake cmake ..
    make -j6
    make install

This will also install the cli tool and libs into /usr/local.

### OR generate XCode project and build in the IDE

From the project root:

```
mkdir build_xc
cd build_xc
cmake -G Xcode ..
```

This will generate an xcode project file along with some configs for you: **ethereum.xcodeproj**. Open this file in XCode and you should be able to build the project

## Troubleshooting

* Build error "non-virtual thunk to CryptoPP::Rijndael::Dec::AdvancedProcessBlocks" - CryptoPP 5.6.3
* Build or runtime errors, complaining about missing [libmicrohttpd.10.dylib](https://github.com/ethereum/webthree-umbrella/wiki/homebrew-47806-workaround)
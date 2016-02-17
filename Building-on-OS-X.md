# HERE BE DRAGONS!

The OS X builds **will** break periodically.

It is impossible for us to avoid breaks because [Homebrew is a "rolling release" package manager](https://github.com/ethereum/webthree-umbrella/issues/118) (which means that the ground will forever be moving underneath us unless we add all external dependencies to our tap).

If you hit build breaks for OS X please look through the [Github issues](https://github.com/ethereum/webthree-umbrella/issues), and comment on an existing issue if one exists, or create a new issue if you are experiencing something new.  Please alert [C++ gitter channel](https://gitter.im/ethereum/cpp-ethereum) and we can try to get these issues resolved together.

These instructions **might** work for older OS X versions, but for best results use [OS X El Capitan (10.11)](https://en.wikipedia.org/wiki/OS_X_El_Capitan).

# Before doing anything else ...

All OS X builds require you to [install the Homebrew](http://brew.sh) package manager.

Before starting, it is **always wise** to ensure that your Homebrew setup is up-to-date:

    brew update
    brew upgrade

Here's how to [uninstall Homebrew](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/FAQ.md#how-do-i-uninstall-homebrew), if you ever want to start again from scratch.  

Install [XQuartz](http://xquartz.macosforge.org/landing/) X11 Window system if you want to build the GUI apps.

# Installing with Homebrew

To install the Ethereum C++ components, execute these commands:

```
brew tap ethereum/ethereum
brew install cpp-ethereum
brew linkapps cpp-ethereum
```

Or do `brew install cpp-ethereum --with-gui` if you want to build [AlethZero](https://github.com/ethereum/alethzero) and the [Mix IDE](https://github.com/ethereum/wiki/wiki/Mix:-The-DApp-IDE) too.

Then `open /Applications/AlethZero.app`, `open /Applications/AlethOne.app`, `open /Applications/Mix.app`, `eth` (CLI) or `neth` (ncurses interface)

Here is the [Homebrew Formula](https://github.com/ethereum/homebrew-ethereum/blob/master/cpp-ethereum.rb) which details all the supported command-line options.

# Building from Source

Homebrew wraps up the manual build process for the latest version of **webthree-umbrella** into a simpler command-line process (and also uses a prebuilt "bottle", for Yosemite at least).   If you want to just run the build steps yourself, here's how to do it.

### Prerequisites

* Install [xcode](https://developer.apple.com/xcode/download/)

### Install dependencies

    brew install boost --c++11
    brew install boost-python --c++11
    brew install cmake cryptopp miniupnpc leveldb gmp jsoncpp libmicrohttpd libjson-rpc-cpp
    brew install homebrew/versions/v8-315
    brew install llvm --HEAD --with-clang
    brew install qt5 --with-d-bus

NB:  Both the LLVM and Qt5 steps take many hours on most people's machines, because they are using non-default build settings which result in build-from-source on these two huge codebases.   The Qt5 build also appears to use around 20Gb of temporary disk space.   Beware!

### Clone source code repository, including sub-modules

    git clone --recursive https://github.com/ethereum/webthree-umbrella.git
    cd webthree-umbrella

### Make
You can either generate a makefile and build on command-line or generate an Xcode project and build Ethereum in the IDE.

#### Generate a makefile

From the project root:

    mkdir build
    cd build
    LLVM_DIR=/usr/local/Cellar/llvm/HEAD/lib/cmake cmake ..
    make -j6
    make install

This will also install the cli tool and libs into /usr/local.

#### Xcode

From the project root:

    mkdir build_xc
    cd build_xc
    LLVM_DIR=/usr/local/Cellar/llvm/HEAD/lib/cmake cmake -G Xcode ..

This will generate an Xcode project file along with some configs for you: **cpp-ethereum.xcodeproj**. Open this file in XCode and you should be able to build the project

## Troubleshooting

* error: verify_app failed - you will need to use the [QTBUG-50155-workaround](https://github.com/ethereum/webthree-umbrella/wiki/QTBUG-50155-workaround)
* Build error "non-virtual thunk to CryptoPP::Rijndael::Dec::AdvancedProcessBlocks" - this is due to a [bad bottle for CryptoPP 5.6.3](https://github.com/ethereum/webthree-umbrella/wiki/CryptoPP-5.6.3-workaround)
* Error renaming from "/tmp/cpp-ethereum___/libethereum/libethereum/Sentinel.h.tmp" to "/tmp/cpp-ethereum___/libethereum/libethereum/Sentinel.h": No such file or directory (or similar) - [libjson-rpc-cpp workaround](https://github.com/ethereum/webthree-umbrella/wiki/libjson-rpc-cpp-OS-X-workaround)
* Build or runtime errors, complaining about missing [libmicrohttpd.10.dylib](https://github.com/ethereum/webthree-umbrella/wiki/homebrew-47806-workaround)
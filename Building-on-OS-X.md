## Here be dragons!

The OS X build **will** break periodically.   It is impossible for us to avoid breaks because [both Homebrew and MacPorts are fundamentally unstable](https://github.com/ethereum/webthree-umbrella/issues/118).  If you hit build breaks for OS X please look through the [Github issues](https://github.com/ethereum/webthree-umbrella/issues) to see if that issue has already been raised.  Create a new issue if you need.   Alert [C++ gitter channel](https://gitter.im/ethereum/cpp-ethereum) and we can try to get it resolved together.

Bob Summerwill (http://github.com/bobsummerwill) is working through these build issues on his own time.  If you can help, please do.   We can coordinate on http://gitter.im/ethereum/cpp-ethereum.

Although Mavericks is required for compiling the app, the app has been tested to run on 10.8, 10.9 and 10.10. 

## Build with Homebrew

Even though it is correctly marked as a dependency, before we install `cpp-ethereum` we have to fix a bug in the qt5 build (see https://bugreports.qt.io/browse/QTBUG-50155). First, install `qt5` with

    brew install --with-d-bus --with-docs qt5

Add the `--verbose` tag if you don't like staring at terminals working away with no output. Then, to fix the bug:

```
cd /usr/local/Cellar/qt5/5.5.1_2/Frameworks/QtWebEngineCore.framework/Versions/5/Helpers
chmod 744 ./QtWebEngineProcess.app/Contents/MacOS/QtWebEngineProcess
/usr/local/Cellar/qt5/5.5.1_2/bin/macdeployqt QtWebEngineProcess.app -executable=./QtWebEngineProcess.app/Contents/MacOS/QtWebEngineProcess
```

After that, the tap can be used as normal. For the stable branch:
```
brew tap ethereum/ethereum
brew install cpp-ethereum
brew linkapps cpp-ethereum
```

For the development branch:
```
brew reinstall cpp-ethereum --devel
brew linkapps cpp-ethereum
```

Add the `--with-gui` option to also build AlethZero and the Mix IDE.

Then `open /Applications/AlethZero.app`, `eth` (CLI) or `neth` (ncurses interface)

Here is the [Homebrew Formula](https://github.com/ethereum/homebrew-ethereum/blob/master/cpp-ethereum.rb) which details all the supported command-line options.

## Manual Build

THE PROCESS DESCRIBED HERE MIGHT BE OUTDATED. PLEASE REMOVE THIS HEADER IF IT WORKS FOR YOU.

### Prerequisites
* Latest Xcode from App Store
* One of these package managers (your choice)
    * Homebrew package manager (http://brew.sh)
    * MacPorts package manager (http://macports.org)
* If you are building GUI applications
    * XQuartz X11 Window system (http://xquartz.macosforge.org/landing/)

### Install dependencies

Using homebrew:

    brew install boost --c++11 # this takes a while
    brew install boost-python --c++11 # optional, for serpent support
    brew install --with-d-bus --with-docs qt5
    brew install cmake cryptopp miniupnpc leveldb gmp jsoncpp libmicrohttpd libjson-rpc-cpp
    brew install homebrew/versions/v8-315
    brew install llvm --HEAD --with-clang

Or, using MacPorts:

    port install boost +universal # this takes a while
    port install cmake qt5 libcryptopp miniupnpc leveldb gmp rocksdb v8
    (probably missing libmicrohttpd and libjson-rpc-cpp)

### Clone source repo and create build folder
    git clone --recursive https://github.com/ethereum/webthree-umbrella.git
    cd webthree-umbrella
    mkdir -p build # create build folder ('build' ignored by git)

### EITHER generate makefile and build on command-line
    cd build
    LLVM_DIR=/usr/local/Cellar/llvm/HEAD/share/llvm/cmake cmake ..
    # or, if using MacPorts, just cmake ..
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
This will generate an xcode project file along with some configs for you: ethereum.xcodeproj . Open this file in XCode and you should be able to build the project

## Troubleshooting

Linking errors can usually be resolved by ensuring correct paths:

    export LIBRARY_PATH=/opt/local/lib # this is MacPorts's default

Make sure your `macdeployqt` can be found. Ethereum expects it to be in `/usr/local/opt/qt5/bin/macdeployqt` so symlink it if it's not:

    ln -s `which macdeployqt` /usr/local/opt/qt5/bin/macdeployqt

If you get something like this ...

    "non-virtual thunk to CryptoPP::Rijndael::Dec::AdvancedProcessBlocks

... then you'll need to [use this workaround](https://github.com/ethereum/webthree-helpers/pull/81#issuecomment-169644175).

If you're not planning to develop, make sure you are building from the master branch, not from develop or any others.  These branches can often be broken or have other requirements.
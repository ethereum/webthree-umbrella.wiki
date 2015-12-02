
It's a tentative guide to build Solidity on Fedora systems. The following guide has been tested on a Fedora 23, 64bit system. You will to execute the following:

```bash
sudo dnf install llvm llvm-devel cmake boost boost-devel jsoncpp jsoncpp-devel leveldb leveldb-devel cryptopp cryptopp-devel miniupnpc miniupnpc-devel curl curl-devel argtable argtable-devel doxygen 
```

##Building jsonrcp-cpp
Unfortunately, the required library jsonrcp-cpp has to be build from source. Firstly, we need to download [Catch](https://github.com/philsquared/Catch), a framework for unit testing. Fedora has a package in its repository that should do that, called catch-devel, but the library jsonrcp-cpp expects it as a single header file catch.hpp in /usr/include. To avoid modification to jsonrcp-cpp source code, we can just get it with the following commands:

```bash
wget https://raw.githubusercontent.com/philsquared/Catch/master/single_include/catch.hpp
sudo cp catch.hpp /usr/include/
``` 
We can now build jsonrcp-cpp
```bash
 git clone git://github.com/cinemast/libjson-rpc-cpp.git
 cd libjson-rpc-cpp/
 mkdir build
 cd build/
 cmake .. && make
 sudo make install
 sudo ldconfig
```
##Building Solidity 
To build the Solidity compiler, [follow this guide](https://github.com/ethereum/webthree-umbrella/wiki/Linux--Generic-Building#3-build-the-repos-for-the-project-you-want-to-build)

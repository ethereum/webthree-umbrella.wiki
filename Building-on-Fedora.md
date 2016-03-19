The following guide has been tested on a Fedora 23, 64bit system. First, we need to install some dependencies: 

```bash
sudo dnf install llvm llvm-devel cmake boost boost-devel jsoncpp jsoncpp-devel leveldb leveldb-devel cryptopp cryptopp-devel miniupnpc miniupnpc-devel curl curl-devel argtable argtable-devel doxygen libmicrohttpd libmicrohttpd-devel gmp gmp-devel
```
If you find errors with opencl, install it... `sudo dnf install -y mesa-libOpenCL-devel`. 

We also need the library jsonrcp-cp which unfortunately on Fedora has to be build from source. We need to download [Catch](https://github.com/philsquared/Catch), a framework for unit testing. Fedora has a package in its repository that should do that, called catch-devel, but the library jsonrcp-cpp expects it as a single header file catch.hpp in /usr/include. Luckily, we can just get it with the following commands:

```bash
wget https://raw.githubusercontent.com/philsquared/Catch/master/single_include/catch.hpp
sudo cp catch.hpp /usr/include/
``` 
We can now build jsonrcp-cpp:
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
Your system is now ready to build Solidity. You can continue [by following this guide](https://github.com/ethereum/webthree-umbrella/wiki/Linux--Generic-Building#3-build-the-repos-for-the-project-you-want-to-build)

Here is how to get the dependencies needed to build the latest webthree-umbrella on OpenSUSE. This was done on Leap 42.1, but there should be equivalent packages available for Tumbleweed and 13.x.

First install dependencies provided by the main repos:

```
zypper in git automake autoconf libtool cmake gcc gcc-c++ xkeyboard-config leveldb-devel boost-devel gmp-devel cryptopp-devel libminiupnpc-devel libqt5-qtbase-common-devel libqt5-qtdeclarative-devel libQTWebKit-devel libqt5-qtwebengine-devel libQt5Concurrent-devel Mesa ncurses-devel readline-devel libcurl-devel llvm llvm-clang llvm-clang-devel llvm-devel libLLVM binutils libmicrohttp-devel jsoncpp-devel opencl-headers-1.2 zlib-devel fglrx64_opencl_SUSE421

```

It may be possible to use the generic `libOpenCL1`, but I have only tested with the AMD proprietary package from the AMD drivers repo `fglrx64_opencl_SUSE421`

These packages are not in the standard repos but can be found using the OpenSUSE build service package search and YaST 1-Click Install:
`libargtable2-devel`
`libv8-3`
`v8-devel` -> If you also have v8 form the chromium repo installed the devel package will default to the 4.x branch which will not work. Use YaST or zypper to downgrade this package to 3.x

You should then be able to follow the generic building on Linux instructions [https://github.com/ethereum/webthree-umbrella/wiki/Building-on-Linux](https://github.com/ethereum/webthree-umbrella/wiki/Building-on-Linux)



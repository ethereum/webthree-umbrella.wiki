This page assumes you want to build the bleeding-edge version of Ethereum on Fedora 20 x86_64 but should also work on i686.

First install the required packages and dependencies:

```
yum install git automake autoconf libtool cmake gcc gcc-c++ xkeyboard-config \
            leveldb-devel boost-devel gmp-devel cryptopp-devel miniupnpc-devel \
            qt5-qtbase-devel qt5-qtdeclarative-devel qt5-qtquick1-devel qt5-qtwebkit-devel \
            mesa-dri-drivers snappy-devel ncurses-devel readline-devel curl-devel \
            python-devel
```

Then you can follow the [[Linux  Generic Building]] guide to build.


It's a tentative guide to build on Fedora 23

# Building for Fedora 23, 64 bit

Before you can build the source, you need several tools and dependencies for the application to get started.

```bash
sudo dnf install llvm llvm-devel cmake boost boost-devel jsoncpp jsoncpp-devel leveldb leveldb-devel cryptopp cryptopp-devel miniupnpc miniupnpc-devel curl curl-devel argtable argtable-devel doxygen 
```


'''

We need to install catch. Fedora 23 has a package in its repository called catch-devel, but the library jsonrcp-cpp expects the library catch as a single file catch.hpp in /usr/include. We can get it using the following commands:

'''
wget https://raw.githubusercontent.com/philsquared/Catch/master/single_include/catch.hpp
sudo cp catch.hpp /usr/include/
'''
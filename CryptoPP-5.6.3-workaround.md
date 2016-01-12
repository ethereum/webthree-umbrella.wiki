It appears that we have a "bad bottle" for CryptoPP 5.6.3.

As diagnosed by [@mistydemoeo on 11th January 2016](https://github.com/ethereum/webthree-umbrella/issues/117#issuecomment-170744295), Homebrew bottles are built using `-march=core2` for maximum CPU support, but in this case that has the unfortunate side-effect of removing a function which we use.   So, we need to build this package locally ourselves, not use the bottled version.

On a clean machine:

    brew install -s cryptopp

On a machine which already has CryptoPP installed:

    brew reinstall -s cryptopp

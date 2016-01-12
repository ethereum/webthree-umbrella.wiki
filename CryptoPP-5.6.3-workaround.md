It appears that we have a "bad bottle" for CryptoPP 5.6.3.

This means that the cached .A file for this package which you get from doing a `brew install cryptopp` gives us build errors, while building our own binary locally does not.

On a clean machine:

    brew install -s cryptopp

On a machine which already has CryptoPP installed:

    brew reinstall -s cryptopp

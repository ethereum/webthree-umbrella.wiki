
There used to be a Homebrew issue ["libjson-rpc-cpp bottle looking for wrong libmicrohttpd"](https://github.com/Homebrew/homebrew/issues/47806), which resulted in one of the bottles needing refreshing.

If you installed libjsonrpc before this fix was made then you will have a stale binary, which needs clearing from the Homebrew cache, at which point a reinstall will solve the issue.

Clear the download from your download cache like so (run `brew --cache` to check where your cache is):

    rm /Library/Caches/Homebrew/libjson-rpc-cpp-0.5.0.el_capitan.bottle.1.tar.gz

And then ...

    brew reinstall libjson-rpc-cpp

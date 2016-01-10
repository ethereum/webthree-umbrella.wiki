
There used to be a Homebrew issue ["libjson-rpc-cpp bottle looking for wrong libmicrohttpd"](https://github.com/Homebrew/homebrew/issues/47806), which resulted in one of the bottles needing refreshing.

If you installed libjsonrpc before this fix was made then you will have a stale binary, which needs clearing from the Homebrew cache, at which point a reinstall will solve the issue.
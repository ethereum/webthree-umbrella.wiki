The library code exists as several separate projects:

* (libweb3core) -- Web3 core libraries, namespace `dev`:
  - **libp2p**: ÐΞV Peer networking framework, namespace `dev::p2p`.
  - **libdevcore** Core components used by Peer library, Ethereum, Whisper and Swarm along with other related projects. Only depends on Boost.
  - **libdevcrypto** Core crypto components used by Peer library, Ethereum, Whisper and Swarm along with other related projects. Includes RLP and the Merkle Patricia tree. Depends on libsecp256k1 and libcrypto++.
  - **rlp** An RLP encoding tool

* **libswarm**: The Swarm software, namespace `dev::bzz`.

* (libethereum) -- Ethereum software, namespace `dev::eth`, depends on libdev* and libp2p.
  - **libethcore** Core interfaces and components.
  - **libevmasm** The Ethereum Virtual Machine assembly interface.
  - **liblll** The Low-level LISP-like Language compiler & assembler.
  - **libevmcore** Core part of the Ethereum Virtual machine Implementation.
  - **libevm** The Ethereum Virtual Machine implementation.
  - **libethereum** Class library that forms a complete implementation of an Ethereum node. Includes the State and BlockChain classes.
  - **libethash** The ethash mining POW algorithm implementation
  - **libethash-cl** The ethash mining code for GPU mining (OpenCL)
  - **libnatspec** Natspec related code
  - **libtestutils** Utilities for testing code


* (webthree): Amalgamation of webthree specific libraries and binaries.
  - **libwhisper**: The Whisper software, namespace `dev::shh`.
  - **libwebthree** Webthree libraries
  - **libweb3jsonrpc** library offering JSON-RPC interface
  - **libjsengine** Javascript core library
  - **libjsconsole** Helper library for the Javascript console functionality 
  - **eth** The Command Line Client


In addition to these libraries, a set of third-party libraries are also distributed alongside the core libraries including:

- **secp256k1** An implementation of the SECP 256k1 ECDSA signing algorithm.
- **json_spirit** A C++ JSON parser written for Boost's Spirit library.

The core executable projects we have are:

- **eth** A command-line Ethereum server and shell able to be a full-node on the Ethereum network.
- **alethzero** A Qt-based all-encompassing GUI for interacting with Ethereum.
- **mix** An IDE for contracts creation, testing anddeployment to the blockchain.


A number of additional executables also exist for testing and development:

- **solc**  The solidity command line compiler
- **lllc** The LLL command-line compiler.
- **sc** The Serpent command-line compiler.

There are additional support directories:
- **extdep** For managing library dependencies on Windows
- **docker** For building using docker.
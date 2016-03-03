Ethereum C++ client has been built and tested in ArchLinux. Below are the instructions for building the client in Arch.

# Building for ArchLinux

## Arch User Repository

There are ethereum packages in the Arch User Repository (AUR) available.

```
yaourt -Sy
yaourt -S ethereum
```

- https://aur.archlinux.org/packages/ethereum/
- https://aur.archlinux.org/packages/ethereum-git/

## Building from source

### Get the required packages

These are the required packages from the official repositories:
```
sudo pacman -Sy
sudo pacman -S base-devel cmake scons clang llvm boost leveldb crypto++ qt5-base qt5-webengine qt5-quick1 jsoncpp
```

These are packages that you can get from the [AUR (Arch User Repositories)](https://aur.archlinux.org/). I would suggest using [yaourt](https://wiki.archlinux.org/index.php/yaourt) or any other of the [AUR helpers](https://wiki.archlinux.org/index.php/AUR_helpers).

```
yaourt -S argtable libjson-rpc-cpp libtinfo libcpuid-git v8-3.15
```

For OpenCL and what you need to install please refer to the [ArchLinux GPGPU wiki](https://wiki.archlinux.org/index.php/GPGPU) since it should be more up to date than this wiki.

### Building the projects

Then build the various projects using the [[Linux  Generic Building]] guide.


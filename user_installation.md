# Installing SimVascular
The installers are on simtk.org.  You need to register (free) at simtk.org and then can download from the following link:

[Download Link](https://simtk.org/frs/index.php?group_id=188)

# Platform Specific Issues

## Windows

Only Windows 10 64-bit is supported.

## MacOS

### MacOS 10.11+
SimVascular is compiled on MacOS 10.11 and should be compatible with newer versions of MacOS.

## Linux
### Redhat 6/7
The installer currently does not support installation on Redhat/Centos.

### Ubuntu 14.04
SimVascular requires a newer version of GLIBCXX than shipped with Ubuntu 14. The easiest way to install the runtime is to install the gcc-4.9 compiler on your system:

`% sudo add-apt-repository ppa:ubuntu-toolchain-r/test`

`% sudo apt-get update`

`% sudo apt-get install gcc-4.9 g++-4.9`

### Ubuntu 16.04 & 18.04
No system updates should be required.



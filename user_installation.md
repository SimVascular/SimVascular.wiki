# Installing SimVascular
The installers are on simtk.org.  You need to register (free) at simtk.org and then can download from the following link:

[Download Link for SimVascular](https://simtk.org/frs/index.php?group_id=188)

# Platform Specific Issues

## Windows

Only Windows 10 64-bit is supported.

## MacOS

### MacOS 10.11+
SimVascular is compiled on MacOS 10.11 and should be compatible with newer versions of MacOS.  Only one SimVascular installation in the Applications directory can exist at one time, and it must be named "SimVascular" (i.e. the default) or the application will fail.

## Linux
### Ubuntu 14.04
SimVascular requires a newer version of GLIBCXX than shipped with Ubuntu 14. The easiest way to install the runtime is to install the gcc-4.9 compiler on your system:

`% sudo add-apt-repository ppa:ubuntu-toolchain-r/test`

`% sudo apt-get update`

`% sudo apt-get install gcc-4.9 g++-4.9`

### Ubuntu 16.04 & 18.04
No system updates should be required.

### Redhat 6 / CentOS 6
This version of linux is not supported.

### Redhat 7 / CentOS 7
Redhat 7 releases are considered alpha with very limited testing.  

Prerequisites for Centos 7 include an updated compiler.  Run the following script:

[centos-7-prep.sh](https://github.com/SimVascular/SimVascular/blob/master/Externals/Prep/2018.05/centos-7-prep.sh)

The following should probably be added to your ~/.bashrc:

`% scl enable devtoolset-6 bash`

`% scl enable rh-git29 bash`

Download the centos7 .tar.gz installer, and then:

`% su root`

`% cd /usr/local`

`% mkdir package`

`% tar xzvf SimVascular-centos7-x64.Nov.25-2018.tar.gz`

`% /usr/local/package/simvascular/2018-11-25/post-install.sh`

Then you can launch SimVascular from the command line in any directory by typing:

`% simvascular`



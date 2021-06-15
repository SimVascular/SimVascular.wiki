# OpenGL 3.2+ is required.

You must have a graphics card / system that supports OpenGL 3.2+.  Most modern graphics cards (e.g. NVidia) support OpenGL.  Many virtual machines do not!  See the "Running SimVascular on Virtual Machines" for more information.

# Memory Requirements

It is highly recommended that you have at least 8 GB of RAM.

# Windows System Requirements

Only Windows 10 64-bit is supported.

# MacOS System Requirements

Only MacOS 10.13+ is supported.

# Linux System Requirements

## Ubuntu 20.04


## Ubuntu 19.04

Note: Ubuntu 19.04 is missing libssl.so.1.0.0 and libcrypto.so.1.0.0 required by SimVascular.  You must manually copy these files from a Ubuntu 18.04 installation into the "lib" directory for SimVascular.  Users are strongly encouraged NOT to upgrade to 19.04 and use the stable release 18.04 from Ubuntu.

## Ubuntu 18.04

The official SimVascular release will run on 18.04.  It will also run under Ubuntu 16.04.  Older versions of Ubuntu (e.g. 14.04) are no longer supported.

Note: The SV MITK Segmentation plugin does not load on Ubuntu 19.04.

## CentOS 8 / RedHat 8

SimVascular can build and run on CentOS/Redhat 8.

## CentOS 7 / RedHat 7

SimVascular can build and run on CentOS/RedHat 7 with updated toolchains.

## CentOS 6 / RedHat 6

Not supported.


# Platform Specific Issues

## Windows

Only Windows 10 64-bit is supported.

## MacOS

### MacOS 10.13+
SimVascular is compiled on MacOS 10.13.  Only one SimVascular installation in the Applications directory can exist at one time, and it must be named "SimVascular" (i.e. the default) or the application will fail.

## Linux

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



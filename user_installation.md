# Installing SimVascular
The installers are on simtk.org.  You need to register (free) at simtk.org and then can download from the following link:

[Download Link for SimVascular](https://simtk.org/frs/index.php?group_id=188)

Detailed steps:

1. Login to SimTK. If you don’t have a SimTK account you will need to create one.

2. From the SimVascular **Download links** menu select the installer for your operating system and version.

3. List your intended use for the software and agree to the license agreement.

4. You may also download **svSolver** and **svFSI** solvers from this same web page.

Note: SimVascular is not guaranteed to work if installed on operating system versions not listed in the Download links menu.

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



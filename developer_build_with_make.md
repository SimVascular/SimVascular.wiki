# Overview of Make Build

The Make build relies on each directory of source code containing a "Makefile".  These Makefiles are called by the top level build in "BuildWithMake".  

There are three core platforms for the Make build:

 * x64_cygwin   -- Windows build using Cygwin
 * x64_linux  -- Linux
 * x64_macosx  -- MacOS

Inside of BuildWithMake, you will see a directory:

BuildWithMake/MakeHelpers

This folder contains three key types of files:

* compiler.PLATFORM.mk
* rules.PLATFORM.mk
* wget-externals.PLATFORM.sh
* external_package.PLATFORM.mk

The compiler file sets parameters for the compiler and linker.  The rules file handles make rules for various types of dependents.  wget-externals.PLATFORM.sh is used by the travis scripts to pull down pre-built binaries.  An "external_package.PLATFORM.mk" file exists for each major external package (e.g. vtk). 

# BuildWithMake/Makefile

The Makefile includes a critical file:

BuildWithMake/include.mk

This file specifies the paths to source code, default lib names, SV flags, etc.  This file shows many of the conditional compile options for SV.  You can override these options using one of the following files found under "Overriding Defaults".  Pay attention to where the override files are included in "include.mk".  Since some values are "hardcoded" in include.mk, you must use the override file included after the hardcoded value.  The default cluster for the Make build is Windows, so you will need to override the plaform in "cluster_overrides.mk" if you are building on Linux on MacOS.

# Overriding Defaults

You can override the defaults with:

  * cluster_overrides.mk
  * site_overrides.mk
  * global_overrides.mk
  * pkg_overrides.mk

# Cygwin Installation (Windows Only)

To build with Make on Windows, you need to install Cygwin with several packages not included in the basic default install.  Click on [[cygwin install instructions|developer_configure_cygwin]] for additional details. 

# SimaVascular Make Build

To build on the various platforms, the primary place to build is in the "BuildWithMake" directory.  

The details for each platform is included in the README file found in that directory:

[Make Build On Windows](https://github.com/SimVascular/SimVascular/blob/master/BuildWithMake/README-build-windows.txt)

[Make Build On Linux](https://github.com/SimVascular/SimVascular/blob/master/BuildWithMake/README-build-linux.txt)

[Make Build On MacOS](https://github.com/SimVascular/SimVascular/blob/master/BuildWithMake/README-build-macosx.txt)

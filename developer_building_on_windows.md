# Windows System Requirements

## Tested Configurations:
* Windows 10
* C++ compilers
## Supported Compilers:
* Visual Studio 2013 Community Edition (version 12.0 update 5 for x64)
* Visual Studio 2013 Professional (version 12.0 update 5 for x64)

Required Libraries
Windows
You need to install:

CMake, Visit cmake.org for details.
Microsoft Visual Studio (with x64 compilers).
Intel Visual Fortran
Qt developer package downloadable here.
MPICH2, available at: mpich2-1.4.1p1-win-x86-64.msi

Steps for compiling
Building SimVascular can be thought of as building two separate projects:

SimVascular’s externals
SimVascular itself
... SimVascularSrc
--- CMakeLists.txt: 
Highest level CMake file that contains very little. Simply builds the Externals project and then the SimVascular project. Should be the entrance location for anyone familiarizing themselves with SimVascular.

--- ... Externals
--- CMakeLists.txt: 
Main CMake file for Externals. Very involved and contains options to use different versions of the externals, to build or download certain externals, etc. Many of these options are not available using the highest level CMake file, so if fine tuning of the Externals is desired, this is the spot to be.

--- ... Code
--- CMakeLists.txt: 
Main CMake file for SimVascular. Very involved and contains options for building/not building certain libraries, shared/static libraries, etc. Many of these options are also not available using the highest level CMake file, so if fine tuning of the SimVascular build is desirec, this is the spot to be.

--- ... Remaining Src




## [[Windows Registry Entries|developer_Windows_Registry]]
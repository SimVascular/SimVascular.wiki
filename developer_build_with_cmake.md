# Steps for Compiling with CMake

## SimVascular

Building SimVascular can be thought of as building two separate projects:
* SimVascular’s externals
* SimVascular itself

###

#### SimVascularSrc
CMakeLists.txt: 
> Highest level CMake file that contains very little. Simply builds the Externals project and then the SimVascular project. Should be the entrance location for anyone familiarizing themselves with SimVascular.

> ---   Externals
> --- CMakeLists.txt:
> Main CMake file for Externals. Very involved and contains options to use different versions of the externals, to build or download certain externals, etc. Many of these options are not available using the highest level CMake file, so if fine tuning of the Externals is desired, this is the spot to be.

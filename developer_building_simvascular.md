You can build SimVascular (SV) using one of two build systems: CMake or Make.  The [Cmake](http://www.cmake.org) build system uses a tool from [Kitware](http://www.kitware.com) to create either makefiles (Linux, MacOS) or Visual Studio solutions (Windows).  CMake provides a combination of functionality found in the Linux commands config and make.  The original build system of SV, which predates the existence of CMake, is traditional Makefiles.  The Make build is cross platform (Linux, MacOS, Windows), and is the primary build system for some of the core SV developers on Windows.  The Make build system is more flexible but may require more cross-platform expertise. Ultimately, the choice of build system is by preference.  On Windows, using the Make build system requires Cygwin to build but does not link against the cygwin dlls so the executables created can be installed on any Windows machine.  Details instructions follow by build system:

[[Build with CMake|developer_build_with_cmake]]

[[Build with Make|developer_build_with_make]]

[[Building On Windows|developer_building_on_windows]]

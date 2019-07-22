# External Open Source Packages Used by SimVascular

A complete build of the latest version of SimVascular requires over ten external open source libraries.  Note that many of the open source packages include additional external open source packages and may require platform dependent system libraries.  This is generally transparent to the developer with the exception that exact version numbers of packages may be required for compatibility.  SimVascular has mandatory requirements, standard major requirements, and standard additional libraries as listed below.  For exact version numbers, see the source code or [[here|developer_svexternals_versions]].

Mandatory requirements:
* [[VTK|http://www.vtk.org]]
* [[Tcl/Tk|https://www.tcl.tk]]

Standard major requirements:
* [[ITK|https://itk.org]]
* [[MITK|http://mitk.org/wiki/MITK]]
* [[OpenCASCADE|https://www.opencascade.com]]
* [[Qt|https://www.qt.io]]
* [[MMG|https://www.mmgtools.org]]
* [[Python|https://www.python.org]]

Standard additional libraries:
* [[FreeType|https://www.freetype.org]]
* [[GDCM|http://gdcm.sourceforge.net/wiki/index.php/Main_Page]]
* [[hdf5|https://www.hdfgroup.org]]
* [[tinyxml2|https://github.com/leethomason/tinyxml2]]

Optional requirements include:

* [[Tensorflow|http://www.tensorflow.org]]

svSolver requires VTK and at least one MPI implementation:

* [[VTK|http://www.vtk.org]]
* [[openmpi|https://www.open-mpi.org//]]
* [[mpich|https://www.mpich.org/]]
* [[msmpi|https://msdn.microsoft.com/en-us/library/bb524831(v=vs.85).aspx]]  (Windows only)

For current version numbers of the external open source packages, click [[here|developer_svexternals_versions]].

Building all of these dependencies can take quite a while; thus, pre-built binaries are provided for the supported operating systems.

### Downloading SimVascular’s Externals

To download the most basic version of the externals, navigate to the externals, create a build directory, and configure:

`cd SimVascularSrc/Externals`

`mkdir Build`

`cd Build`

`ccmake ..`

By default, all externals should be set to be downloaded. To turn on and off certain externals, toggle the SVEXTERNALSENABLE‘External’ variables.

### Building SimVascular’s Externals

If using pre-built binaries isn’t working for your system, you may need to build your own externals.

To do this, toggle off the SVEXTERNALSDOWNLOAD‘External’ variables.

Building of externals has only been tested on the supported platforms, so there may be difficulties that arrise on other platforms

Note that on Mac you will need to obtain MacPorts with additional libraries, while on linux, additional packages will likely have to be installed with the package manager.

The source versions of the externals are available through github and on SimVascular’s server.
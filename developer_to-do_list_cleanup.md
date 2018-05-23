# To-Do List

__Temporary page for current cleanup, to be deleted when complete__ 

General: all classes need to be renamed from cvFoo -> sv::Foo

General: All c-style functions should be static members of parent C++ classes
         so we can get useful documentation in doxygen

Source/TclCleanUpHelpers: delete once code is completely renamed

Include/sv_VTK.h: Eliminate

   Replace this header with explicit inclusion of required vtk headers
   in each source file
   
Include/sv_IOstream.h: ?Should we keep this?

Include/delanauy_options.h: do we need this?  Drop or rename.

sv2/Globals/sv_globals.h:

	The repository globals should be in “sv”, should level set globals
	go in level set dir?

Rename in vtkSV to include vtkSV in filename:
  ./Modules/Boolean/vtkDelaunay2D_60.h
  ./Modules/Parameterization/svGCell.h
  ./Modules/Parameterization/svGraph.h

Application/: split this code into "sv2/Application" and "sv4gui/Application" and make main.cxx very basic.

Application/svMainWindow.h: move to sv4gui directory
Application/svMainWindow.cxx: move to sv4gui directory

Application/SimVascular_Init.cxx: remove refs to static sv tcl link libs
                                  (this can be done in tcl code if
				   ever needed agin)

Application/main.cxx: need to move mitk class stuff out, basically clean up

sv/Geometry/sv_geom_init.cxx: we have a LOT of functions here, maybe group logically into a couple of
                              init files (still with one main _Init call for the gui)

-------
Plugins
-------

* need to update MeshSim and Parasolid plugins to use the new file names
* need to add cmake build for meshsim and parasolid plugins




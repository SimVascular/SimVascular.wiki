Windows Registry for SimVascular

User level (SV2):
------------------------------------------------------------------------------
HKEY_CURRENT_USER/SOFTWARE/SimVascular/SimVascular

  LastProjectDir -  REG_SZ - Last working directory when running SV

All users (SV2):
------------------------------------------------------------------------------
HKEY_LOCAL_MACHINE/SOFTWARE/WOW6432Node/SimVascular

  Licenses/

    MESHSIM_KEY_ADAPT - REG_SZ - MeshSim license keys
    MESHSIM_KEY_ADV  - REG_SZ - MeshSim license keys
    MESHSIM_KEY_ATTRIBUTES  - REG_SZ - MeshSim license keys
    MESHSIM_KEY_DISCRETE  - REG_SZ - MeshSim license keys
    MESHSIM_KEY_EXPORT - REG_SZ - MeshSim license keys
    MESHSIM_KEY_GMIMPORT  - REG_SZ - MeshSim license keys
    MESHSIM_KEY_PARASOLID - REG_SZ - MeshSim license keys
    MESHSIM_KEY_SURFACE  - REG_SZ - MeshSim license keys
    MESHSIM_KEY_VOLUME  - REG_SZ - MeshSim license keys

  Modules/

    ParasolidAndMeshSim/

      SV_MESHSIM_ADAPT_DLL - REG_SZ - path to shared library
      SV_MESHSIM_DISCRETE_DLL - REG_SZ - path to shared library
      SV_MESHSIM_MESH_DLL - REG_SZ - path to shared library
      SV_MESHSIM_SOLID_DLL - REG_SZ - path to shared library
      SV_PARASOLID_DLL - REG_SZ - path to shared library
      SV_PARASOLID_PSCHEMA_DIR - REG_SZ - path to parasolid schema dir

  SimVascular/

    20YY-MM-DD/

      HomeDir - REG_SZ - Install directory, includes 20YY-MM-DD
      InstallDir - REG_SZ - Parent directory of 20YY-MM-DD
      PythonHome - REG_SZ - Python home directory
      PythonPackagesDir - REG_SZ - List of python package dirs (foo;bar;etc)
      QT_PLUGIN_PATH - REG_SZ - Qt plugin path
      RunDir - REG_SZ - Starting directory (default of HomeDir)
      SV_PLUGIN_PATH - REG_SZ - List of sv plugin dirs (foo;bar;etc)
      TclLibDir - REG_SZ - Tcl library path
      TimeStamp - REG_SZ - Build time stamp (20YY-MM-DD format)
      TkLibDir - REG_SZ - Tk library path

SV3/MITK User Info:
------------------------------------------------------------------------------
C:/Users/foobar/AppData/Local/SimVascular/

  SimVascularApplication_xxxxxxxx/  (where xxxxxxxx is a md5 code for the full path to the executable)

   plugins.db - automatically generated file with info about available plugins (MITK/CTK)
   data/ - data stored by the GUI (MITK)


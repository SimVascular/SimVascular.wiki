# Windows Tips for Linux/MacOS Users

There are several key differences between Windows and Linux/MacOS that are important when developing on Windows for SimVascular.

## Line Endings for Text Files

The default line ending for text files on Linux/MacoS is a "linefeed" (\n).  The default line ending for text files on Windows is a "linefeed" and "carriage return" (\n\r).  The carriage return breaks some tools (e.g. Make) expecting Linux style files!  All text files in the SimVascular repository are stored as linefeed only.  Do not use a Windows text editor (e.g. Notepad) to edit a SimVascular text file!

There are numerous text editors that will use linefeeds only, but one of the most popular (and installed if you followed our Cygwin installation instructions) is Emacs.  To edit file "foo" using the Windows version of Emacs, type the following at the Cygwin command prompt:

`% emacs-w32 foo &`

If you accidently added carriage returns to a file, you can use the "dos2unix" to strip carriage returns from the file "foo":

`% dos2unix foo`

Alternatively, if for some reason you want a file with carriage return line endings, you can use "dos2unix":

`% unix2dos foo`

## Paths Should Not Contain Spaces!

Windows seems to encourage users to use spaces in file names.  This is less common (but technically supported) on Linux.  Special care must be used when using file names with spaces, so best to avoid directories and/or file names containing spaces when developing or using SimVascular!  An easy work around is to use underscores (e.g. "foo_bar").

## Paths Must be Less than 255 Characters

Under normal conditions, the maximum Windows path is 255 characters (including the name of the file).  Linux is 1024 characters and MacOS exceeds 1024 characters.  This may not sound like a big deal BUT when building code with CMake and/or templates the MSVC compiler can automatically generate file names that exceed the allowable length limit if your path to SimVascular exceeds even a modest length.  If you are using CMake, you should keep the default build directory to less than 15 characters.  The errors you will receive from the compiler are very, very confusing so stick to less than 15 characters to the build directory if you are using CMake!  The Make build will allow longer paths, though it's probably a bad idea to exceed 100 characters to the toplevel directory.

## Windows paths map to Cygwin paths

Cygwin programs automatically map from the virtual file space (i.e. /) into physical space in the Windows file system (e.g. C:\cygwin64).  You can always use the "cygpath" command to map between the two:

`% cygpath -m /`

`% cygpath -u C:/cygwin64`

The most important implication for SimVascular developers is that the Cygwin build tools mostly expect Linux style paths (e.g. /foo/bar), but actual Windows applications either need relative file names (e.g. ../../foo/bar) or full file names (e.g. C:/cygwin64/foo/bar).  You will see conversations between the two path types in the Make build system.  Since SimVascular (even when built using Make) is a pure-Windows application, you must specify paths in Windows format when using the Tcl or Python interface!

# Cygwin launch script to include CL

If you need access to the CL compiler from the Cygwin prompt, you can either use the scripts in the BuildWithMake/README-Windows.txt or modify the default C:\cygwin64\Cygwin.bat script to include the call to the MSVC wrapper script:

`@echo off`

`call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Auxiliary\Build\vcvars64.bat"`

`setlocal enableextensions`

`set TERM=`

`cd /d "%~dp0bin" && .\bash --login -i`




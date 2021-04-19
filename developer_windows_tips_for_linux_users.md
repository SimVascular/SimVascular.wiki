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






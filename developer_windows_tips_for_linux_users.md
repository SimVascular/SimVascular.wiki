# Windows Tips for Linux/MacOS Users

There are several key differences between Windows and Linux/MacOS that are important when developing on Windows for SimVascular.

## Line Endings for Text Files

The default line ending for text files on Linux/MacoS is a "linefeed" (\n).  The default line ending for text files on Windows is a "linefeed" and "carriage return" (\n\r).  The carriage return breaks some tools (e.g. Make) expecting Linux style files!  All text files in the SimVascular repository are stored as linefeed only.  Do not use a text editor (e.g. Notepad) to edit a SimVascular text file!



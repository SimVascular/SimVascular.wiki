# Common Problems Launching SimVascular

The most common problem preventing SimVascular from launching when you click on the Desktop Icon / Applications Start Icon is a missing system library.  You need to launch SimVascular from the command line to see the errors.

## Ubuntu

Open a "Terminal" and from the command-line, run the simvascular wrapper script.  On linux, by default, it installs in the parent directory:

/usr/local/sv/simvascular/YEAR-MM-DD

where the "YEAR-MM-DD" is the release date.  For example, on Ubuntu 19, you might see an error such as:

    % /usr/local/sv/simvascular/2019-07-19/simvascular 

    No plugins installed for current SimVascular installed version.
    /usr/local/sv/simvascular/2019-07-19/bin/simvascular: error while loading shared libraries: 
    libssl.so.1.0.0: cannot open shared object file: No such file or directory

This indicates the shared openssl library is not installed.




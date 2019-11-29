Installing svSolver
Download the svSolver Ubuntu installer.

Double-click on the downloaded installation (.deb) file.

The solver is installed in /usr/local/sv/svsolver/yyyy-mm-dd

Installing MPI
Both svSolver and svFSI use MPI. 

For Ubuntu 16:
    sudo apt-get install libmpich-dev

Note that some applications may install a different implementation (e.g. Open MPI) of MPI. This may interfere with the MPI version needed by the svSolver or cause the solver not to execute correctly.
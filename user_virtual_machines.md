# Oracle VM VirtualBox (6.0.4+)

# Windows Guest Operating System

SimVascular can be run in virtual machines as long as they support OpenGL 3.2+ or higher.  Note that the Windows 10 graphics driver for guest Windows installations (even on native Windows hosts) DOES NOT SUPPORT OpenGL 3.2!

To check the version of OpenGL supported by your virtual machine, the easiest tool is:

[OpenGL Extensions Viewer](http://realtech-vr.com/admin/glview)

Your OpenGL version needs to be 3.2 or above, and "GL Extensions / Renderer Info / Shading language version" must be >= 1.50.  The default version returned on virtualbox with the guest graphics driver is opengl 1.1.

There are no official binary releases for MESA, but we have had success with the following distribution (19.1.2) on github from user pal1000:

[MESA for Windows](https://github.com/pal1000/mesa-dist-win/releases)

Install the version built with MSVC on your guest operating system.

Not extensive information on building MESA from scratch can also be found at:

[MESA build information](https://github.com/pal1000/mesa-dist-win)

Run the executable and replace the system OpenGL drivers with MESA.  DO NOT DO THIS ON YOUR HOST MACHINE!!  Only do this inside of a guest operating system on a virtual machine!

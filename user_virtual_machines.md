# Oracle VM VirtualBox (6.0.4+)

## Windows Guest Operating System

SimVascular can be run in virtual machines as long as they support OpenGL 3.2+ or higher.  Note that the Windows 10 graphics driver for guest Windows installations (even on native Windows hosts) DOES NOT SUPPORT OpenGL 3.2!

To check the version of OpenGL supported by your virtual machine, the easiest tool is:

[OpenGL Extensions Viewer](http://realtech-vr.com/admin/glview)

Your OpenGL version needs to be 3.2 or above, and "GL Extensions / Renderer Info / Shading language version" must be >= 1.50.  The default version returned on virtualbox with the guest graphics driver is opengl 1.1.

There are no official binary releases for MESA, but we have had success with the following distribution (19.1.2) on github from user pal1000:

[MESA for Windows](https://github.com/pal1000/mesa-dist-win/releases)

Install the version built with MSVC on your guest operating system.

Note: extensive information on building MESA from scratch can also be found at:

[MESA build information](https://github.com/pal1000/mesa-dist-win)

Run the executable and replace the system OpenGL drivers with MESA.  DO NOT DO THIS ON YOUR HOST MACHINE!!  Only do this inside of a guest operating system on a virtual machine!

If you now run "OpenGL Extensions Viewer", you will probably see openGL version 3.3 and shading language version 1.4.  This will NOT work for SimVascular!

You need to manually override the version numbers with the following:

    MESA_GL_VERSION_OVERRIDE=3.2
    MESA_GLES_VERSION_OVERRIDE=3.2
    MESA_GLSL_VERSION_OVERRIDE=150

You can either edit "sv.bat" at add these values or set these as "System Variables" (i.e. System -> "Advanced system settings" -> "Environment Variables").  We find it easier to set the "system variables".

You should launch "OpenGL Extensions Viewer" again and make sure that your OpenGL versions number match.  You can now launch SimVascular and the GUI will work!

On our test system, we are using the folllowing "Display" settings for VirtualBox:

    Graphics Controller: VMSVGA
    Enable 3D Acceleration
    Video Memory: 256 MB

## Linux Guest Operating System

Install the mesa-utils package.

% glxinfo | grep "version"

### Ubuntu 16 & 18

The versions of MESA shipped with Ubuntu 16+ should enable you to launch by default.  You host system will determine whether you can enable 3-D acceleration.

### CentOS 8 / RedHat 8

We have done limited testing on CentOS 8.  On a Windows host, we needed to use the graphics controller VMSVGA to be able to see the mouse pointer.  We've only tested the CentOS 8.0 1905 release.

SimVascular does build and seem to run without needing to update OpenGL options or the toolchain.  If you want to build SV, you do need to install system libs as found in Externals/Make/Prep/2019.06 for centos 8. 

Installing guest extensions may require that you install:

    % yum install -y elfutils-libelf-devel

before you try and run the installer.

### CentOS 7 / RedHat 7

Note: CentOS 7.6 has a serious mouse bug in the kernel (15570):

https://bugs.centos.org/view.php?id=15570

To use CentOS 7 in VirtualBox, we currently use the following kernel patch:

https://people.centos.org/toracat/kernel/7/plus/bug15570new/kernel-3.10.0-957.5.1.bug15570.plus.el7.x86_64.rpm

On CentOS 7, you must also use the updated toolchain:

   scl enable devtoolset-6 bash
   scl enable rh-git29 bash

    %cat /etc/profile.d/enabledevtoolset-6.sh 
    #!/bin/bash
    source scl_source enable devtoolset-6

    %cat /etc/profile.d/enablerh-git29.sh 
    source scl_source enable rh-git29

You also must also manually override the MESA version numbers:

    export MESA_GL_VERSION_OVERRIDE=3.2
    export MESA_GLES_VERSION_OVERRIDE=3.2
    export MESA_GLSL_VERSION_OVERRIDE=150

We do this in our ~/.bashrc file.

# VMWare Fusion 10


Some people claim that VMWare Fusion on MacOS supports OpenGL 3.2 for Windows guests, e.g.:
  
https://vxlabs.com/2017/11/27/if-you-want-to-run-opengl-3-2-apps-in-a-windows-guest-avoid-parallels-13-and-buy-vmware-fusion-10-instead/

We haven't verified these claims, but the takeaway is to try Fusion instead of Parallels for MacOS hosts. VirtualBox also runs on MacOS so the instructions above (tested on Windows) should work there as well.







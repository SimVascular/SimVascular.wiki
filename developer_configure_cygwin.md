# Cygwin installation (64 bit only)

## Step 1

We highly recommend installing Cygwin into the path:

`C:\cygwin64`

It's also recommended not to work from "My Documents" or "My Downloads".  We recommend keeping all Cygwin related content under C:\cygwin64.  Using Windows Explorer or the cmd prompt, create the directory:

`C:\cygwin64\install`

Download the installer found on [www.cygwin.com](http://www.cygwin.com) into C:\cygwin64\install.

## Step 2

Do (at least) the default install (for all users) using GUI based installer.  Pay attention as downloads sometimes fail when installing Cygwin.  If a package fails to download, click "Retry" or try to do another fresh install. Partial installs will very likely lead to obscure problems in the future.

## Step 3

Open a Cygwin prompt and run the command:
 
`cd /install`

`./setup-x86_64.exe -P make -P wget -P tcl -P zip -P git -P patch -P emacs-w32 -P dos2unix -P unzip` 

## Step 4

You are all set.  You also need to install the MSVC 2017 compiler and make sure it is properly in your PATH.  See the build instructions for Make builds on Windows for additional information.  See [[tips for linux users|developer_windows_tips_for_linux_users]] for important information about differences between Windows and Linux/MacOS. 

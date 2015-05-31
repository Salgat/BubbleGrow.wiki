## Building the project

BubbleGrow is designed to be as simple as possible to build from source. This includes limited library dependencies (only SFML) and limited tool requirements (only CMake, Make, and GCC/Clang). Below are the guides for your specific platform (BubbleGrow supports cross-platform compilation by using SFML, and the standard library, and no compiler or platform specific code).


## Building on Windows


## Step 1: Setup the build environment

The build environment is the platform and tools you will be using to build the BubbleGrow project. While there are many ways to setup a build environment, this guide will provide a specific way of accomplishing this. The follow tools are needed,

* Make for Windows
* CMake
* GCC (Compiler)


### Compiler

We'll start with the compiler. Depending on whether you are running 32-bit or 64-bit Windows (choose 32-bit if you aren't sure), click and download the following the link,

* [32-bit Windows GCC](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/4.9.2/threads-posix/dwarf/i686-4.9.2-release-posix-dwarf-rt_v4-rev2.7z/download)
* [64-bit Windows GCC](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/4.9.2/threads-posix/seh/x86_64-4.9.2-release-posix-seh-rt_v4-rev2.7z/download)

After downloading, extract the folder to your C:/ drive. You should now see a folder named C:/mingw64, which contains your compiler. Next we need to add Make.exe to the compiler folder.


### Make for Windows

Navigate to the C:\mingw64\bin folder. This folder contains all the compiler programs and libraries needed to compile your project. What it is missing, however, is the make.exe program. Download the following files, navigate to the /bin/ directory inside the the zip file, and extract make.exe, libiconv2.dll, and libintl3.dll to C:\mingw64\bin.

* [Make.exe](http://gnuwin32.sourceforge.net/downlinks/make-bin-zip.php)
* [libiconv2.dll, and libintl3.dll (make dependencies)](http://gnuwin32.sourceforge.net/downlinks/make-dep-zip.php)

Now that you now have both the compiler and Make, you need to add them to Window's PATH variable. The PATH variable tells Window's where all programs are located, which is why we want to add the compiler and Make to it. To modify Window's PATH variable, right click on "My Computer" (or "This PC" in the file explorer window), and click "Properties". From there, click "Advanced system settings", then click the "Advanced" tab, then the "Environment Variables..." button, then under System variables, find "Path", click it, click "Edit...", and finally add ";C:\mingw64\bin" to the end. Click OK to exit out (don't click cancel).

![](https://github.com/Salgat/BubbleGrow/blob/master/doc/path.png)


### CMake

CMake automates the creation of a Makefile, which is what your make.exe uses to build your project. Click the following link and install CMake,

* [CMake Installer](http://www.cmake.org/files/v3.2/cmake-3.2.2-win32-x86.exe)


## Step 2: Download the source code and SFML library

Now that the build environment is setup, we just need to download the source code and SFML.


### Download source code

Grab a copy of the source code and extract to anywhere on your computer.

* https://github.com/Salgat/BubbleGrow/archive/master.zip


### Downloading SFML (library dependency)

SFML is the only library dependency for BubbleGrow. We're going to need to download the version of SFML that is compatible with our compiler. Choose from the two download links below depending on which compiler you selected earlier. For 32-bit compiler, the compiler version is GCC 4.9.2 and uses DWARF2, so you will select "GCC 4.9.2 MinGW (DW2) - 32-bit". For the 64-bit compiler, the compiler version is GCC 4.9.2 and uses SEH, so you will select "GCC 4.9.2 MinGW (SEH) - 64-bit".

* [GCC 4.9.2 MinGW (DW2) - 32-bit](http://www.sfml-dev.org/files/SFML-2.3-windows-gcc-4.9.2-mingw-32-bit.zip)
* [GCC 4.9.2 MinGW (SEH) - 64-bit](http://www.sfml-dev.org/files/SFML-2.3-windows-gcc-4.9.2-mingw-64-bit.zip)

Now that you have them downloaded, you'll need 3 things from the SFML zip file.

* From the /bin/ folder, copy all the .DLL files and paste them to \BubbleGrow\bin\Release and \BubbleGrow\bin\Debug
* From the /lib/ folder, copy all .A files to \BubbleGrow\lib\
* From the /include/ folder, copy the SFML folder to \BubbleGrow\include\


## Step 3: Setup CMake and build

This last step will allow us to finally build the project; almost over!


### Setup CMake

CMake makes things a lot easier by automating the hard part of creating a Makefile. Start by opening up CMake-GUI, and setting the locations of the source code and where to build the binaries as follows,

* Where is the source code: C:/"Your directories"/BubbleGrow
* Where to build the binaries: C:/"Your directories"/BubbleGrow/bin/Release

Next, click "Configure". A popup will appear asking to specify the generator for the this project. Select "Unix Makefiles" and "Specify native compilers" then click "Next". For compilers, enter the following,

* C: C:/mingw64/bin/gcc.exe
* C++: C:/mingw64/bin/g++.exe

![](https://github.com/Salgat/BubbleGrow/blob/master/doc/png.png)

Click "Finish" and it should configure correctly. Finally, click "Generate" which creates the Makefile for you to build your project with!


### Build BubbleGrow

Open up the windows command prompt (if you do a windows search for "cmd", it will show up as the first entry). Navigate to the build directory by entering in "cd C:/"Your directories"/BubbleGrow/bin/Release". Type in "make", press enter, and watch your project be built!

![](https://github.com/Salgat/BubbleGrow/blob/master/doc/make.png)


### Running BubbleGrow

Now that the project is built, while still having the command prompt open, type in "BubbleGrow.exe" and press enter. Alternatively, you can go to C:/"Your directories"/BubbleGrow/bin/Release and double click the "BubbleGrow.exe" file.
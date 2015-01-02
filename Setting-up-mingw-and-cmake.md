## Windows
-----------------------------------------------------
### Installing MinGW 32-bit and/or 64-bit + boost + cmake
-----------------------------------------------------


________________
### MinGW for 32-bit

Download the MinGW installer ("mingw-get-setup.exe") from there :<br>
http://sourceforge.net/projects/mingw/files/

Install the manager in C:/MinGW/x86 for instance (so you can have both x64 and x86...).
![Installing MinGW manager](https://i.imgur.com/GcI3ypQ.png)

Then, make sure you install at least these components :
![Minimal MinGW packages](https://i.imgur.com/jjGpBVg.png)
(mingw32-base and mingw32-gcc-g++)<br>
To apply changes : choose "Installation" -> "Apply Changes", then click "Apply"

If you wanna work for 32-bit, you now can add C:/MinGW/x86/bin to you path (and you shouldn't add x86 AND x64 in the same time).


________________
### Boost while using MinGW for 32-bits

Download the latest version :<br>
http://www.boost.org/users/download/

Extract it somewhere in a path with no spaces in any part of the path<br>
Then use a command prompt to go in the boost folder.<br>
$ cd /D A:/PATH/TO/BOOST/<br>
And type the following command :<br>
$ bootstrap.bat mingw

Then to adjust configuration, edit 'project-config.jam'.<br>
For command line help, type :<br>
$.\b2 --help<br>
You can check getting started guide :<br>
http://boost.org/more/getting_started/windows.html<br>
And Boost.Build documentation:<br>
http://www.boost.org/boost-build2/doc/html/index.html

When you know what you want, type :<br>
$ b2 (args)<br>
For example :<br>
$ b2 toolset=gcc variant=release link=static --with-system --with-filesystem

If everything is ok, you'll see something like :<br>
"The Boost C++ Libraries were successfully built!"<br>
And various informations like what you have to add to compiler include path and linker library path.


________________
### MinGW for 64-bit

Download nuwen MinGW from there :<br>
http://nuwen.net/mingw.html<br>
(choose "mingw-x.x-without-git.exe" if you already have git..)

Install it in C:/MinGW/x64 for instance (so you can have both x64 and x86...).<br>
However, the install will create another "MinGW" folder. You can move files<br>
from it in x64.

After installation, you need to navigate to C:/MinGW/bin/ and find the file make.exe and rename the copy to mingw32-make.exe. <br>
This will allow CMake to recognize that you have MinGW installed. You should keep a copy of make.exe as well.

If you wanna work for 64-bit, you can now add C:/MinGW/x64/bin to you path (and you shouldn't add x86 AND x64 in the same time).

Be happy, Boost is already packed with nuwen MinGW.


________________
### Installing CMake

Download and install the latest version of CMake :<br>
http://www.cmake.org/cmake/resources/software.html <br>
(Go to "Binary Distributions" for Windows)

Make sure to add CMake to the system PATH while installing.<br>
If you are not given this option, do it yourself.

You can now build makefiles for MinGW from CMakeLists.txt with :<br>
$ cmake ./ -G"MinGW Makefiles"

To build MiraiProject lib. We recommand you to modify your CMakeCache.txt like that :<br>
Set <br>
* CMAKE_CXX_FLAGS:STRING=-pedantic -pedantic-errors -Wall -Wextra -Wold-style-cast -Woverloaded-virtual -Wfloat-equal -Wwrite-strings -Wpointer-arith -Wcast-qual -Wcast-align -Wconversion -Wshadow -Wredundant-decls -Wdouble-promotion -Winit-self -Wswitch-default -Wswitch-enum -Wundef -Wlogical-op -Winline -std=c++11
* CMAKE_CXX_FLAGS_DEBUG:STRING=-g<br>
* CMAKE_CXX_FLAGS_RELEASE:STRING=-s -O2<br>
* CMAKE_CXX_FLAGS_MINSIZEREL:STRING=-s -Os<br>

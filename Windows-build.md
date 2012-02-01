Building software on windows is a bit difficult as there is no such thing as a standardized developer setup, or standard location of include and library files. 

I recommend to use (de-facto) standard developer packages and locations for the dependencies though, as this tends to ease the pain. Further, I have only tested the procedure regularly on Windows XP (32bit indeed) using Visual Studio 2008 Express (VC9.0).

The procedure is as follows:

0. You need a developer machine - simplest setup is a Visual Studio C++ Express version (I recommend 2008, 2010 has some boost issues), also download and install CMake (http://www.cmake.org/cmake/resources/software.html) and msysgit (http://code.google.com/p/msysgit/downloads/list). **And, and, and...** also download and install 7-zip (http://www.7-zip.org/) otherwise unzipping boost could take a day using the default windows unzipped (Get into the match Redmond! You haven't even fixed this on Windows 7 ...). Now you are ready to install dependencies.

1. Download and install OpenSSL. A binary install exists (follow the link from: http://www.openssl.org/related/binaries.html) and choose "Win32 OpenSSL v1.0.0g" for 32bit windows and "Win64 OpenSSL v1.0.0g" for 64bit windows. Choose default installation folder, that might save you trouble later...

2. Download and build boost. (ad-hoc) Default location for boost on windows is C:\boost. Things will go smoother if you use this. Boost has an explanation of how to build on windows on their website (I recommend the  simple procedure - recall that it is not the usual "cmd", but the one you spawn from VC -  http://www.boost.org/doc/libs/1_48_0/more/getting_started/windows.html#or-simplified-build-from-source)

3. Download and install Oracle Berkeley DB ( http://www.oracle.com/technetwork/database/berkeleydb/downloads/index.html ). Again choose standard location.

4. Choose a good folder location for you libcoin endeavor (mine is obviously ~/Development/ceptacle/) right click here from a windows explorer and choose git bash (git is so much nicer from the command line). Write: `git clone git://github.com/ceptacle/libcoin.git` or go to http://github.com/ceptacle/libcoin and download and extract the zip file.

5. Start CMake. Choose the folder from 4. (for me that is ~/Development/ceptacle/libcoin) both for source and binaries. Press configure. Everything should be found automatically. If not, help CMake find e.g. the Berkeley DB library (should be in C:\Program Files\Oracle\Berkeley DB 11gR2 5.3.15\lib\libdb53.lib if you followed the steps above). Configure again and generate.

6. From the libcoin root folder open libcoin.sln (double click will do) and from Visual Studio choose build solution. This should build bitcoind as well as the examples. 

7. The reason you went through this pain was probably not to get your own build of bitcoind, but more likely because you want to do your own development. With libcoin this can be done orthogonal to the library and the basic bitcoin stuff, also it can be done independently of chain. I recommend you have a look at bitcoind.cpp, pontycoin.cpp and simplecoin.cpp. Then either play around with one of these examples or create your own (go to example folder, duplicate e.g. pontycoin, edit the CMakeLists.txt in the example folder and add your example. Further add the CMakeLists.txt file for your own example and you are ready to develop.)
  
**Note:** _You might run into an issue with Visual Studio not being able to locate your boost libraries - (a lot of linker errors) - then tell Visual Studio where you hide boost: From the menu: Tools->Options... expand "Projects and Solutions", choose VC++ Directories, choose "Library Files" in the drop down "Show directories for". Add the boost library folder to the end of the list._

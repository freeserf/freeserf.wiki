Having never compiled code before on Windows, I struggled quite a lot getting the game to compile and run from source.  The HACKING.md file was very helpful but not quite enough.

To compile and run on windows (Win7 64bit) I did the following:

* download/install Microsoft Visual Studio 2017 Community Edition
* when choosing installation options for Visual Studio, be sure to check C++ group and 'Windows 8.1 SDK' individual component
* download/install git client
* download/install cmake  (might not be necessary, Visual Studio likely includes cmake)
*   NOTE visual studio installs cmake at: C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe.  But this version is too old to use vcpkg!  You must download and install a newish version of cmake AND add its location to your windows Environment PATH variable
* start a CMD window, install vcpkg and use it to fetch SDL & libXMP libs
* `mkdir c:\tools`
* `cd c:\tools`
* `git clone https://github.com/Microsoft/vcpkg.git`  # IMPORTANT, you may need to clone an older version of vcpkg, as of oct 2020 I can't get the current vcpkg to work with VS2017, the bootstrap fails.  However, if I download branch 2019.11 that one works
* `cd c:\tools\vcpkg`
* `bootstrap-vcpkg.bat -disableMetrics`   # if this fails saying it cannot locate visual studio, search for and downlooad 'vswhere.exe' and place it in C:\Program Files (x86)\Microsoft Visual Studio\Installer\  directory
* most of my vcpkg issues were resolved by running windows update
* AS OF 2020 I cannot get vcpkg to work at all due to multiple issues.   vcpkg needs new cmake version so you have to manually isntall cmake can't used the VS2019 verison.  vcpkg needs 7zip which it tries to fetch from nuget repo but windows7 doesn't support modern SSL and the https winhttp get fails.  after installing cmake and an SSL update it can fetch 7zip but then fails because it cannot find ninja compiler.  Downloading ninja compiler, that fails with 'cannot find build.ninja'.  finally solved this by manually adding the <VS install root>VC\Tools\MSVC\<version>\bin\Hostx64\x64 directory to my PATH variable
* `vcpkg install sdl2:x64-windows`
#### NOTE - you might need to copy the sdl2main.lib file from c:\tools\vcpkg\installed\x64-windows\lib\manual-link\ to c:\tools\vcpkg\installed\x64-windows\lib\.  I am not sure what the 'manual-link' is about but cmake won't find it there for on my new machine. 
* `vcpkg install sdl2-mixer:x64-windows`
* `vcpkg install sdl2-image:x64-windows`
* `vcpkg install libxmp-lite:x64-windows`
* `vcpkg integrate install`

* set ENV env vars using Control Panel->System->Advanced System Settings->Advanced->Environment Variables according to the HACKING.md,  point to the lib dirs downloaded by vcpkg

* `SDL2DIR = C:\tools\vcpkg\packages\sdl2_x64-windows`
* `SDL2MIXERDIR = C:\tools\vcpkg\packages\sdl2-mixer_x64-windows`
* `SDL2IMAGEDIR = C:\tools\vcpkg\packages\sdl2-image_x64-windows`
* `XMPDIR = C:\tools\vcpkg\packages\libxmp-lite_x64-windows`

* in a CMD window, fetch freeserf, then run cmake with CMAKE_TOOLCHAIN_FILE arg as suggested by vcpkg integrate install's output
* `cd c:\`
* `git clone https://github.com/freeserf/freeserf.git`
* `cd freeserf`
* `mkdir build`
* `cd build`
* `cmake -G"Visual Studio 15 2017 Win64" -DCMAKE_TOOLCHAIN_FILE=c:/tools/vcpkg/scripts/buildsystems/vcpkg.cmake ..`
###  note you might not have to do this if you set VCPKG_ROOT and CMAKE_TOOLCHAIN_FILE env vars
###  also, you can skip command line cmake entirely and do "Open cmake..." from within visual studio
###  note- if you get errors with google/tests, try comment out 'test' section of CMakeLists.txt:
### option(ENABLE_TESTS "Enable compilation of tests" OFF)
### if(ENABLE_TESTS)
###   enable_testing()
###   add_subdirectory(tests)
### endif()
###  actually, it seems that if you build using cmake in VS, you don't even need the intermediate step of a VS project file???
* if successful, a FreeSerf.sln file will be generated
* open the generated solution file FreeSerf.sln in Visual Studio
* right click on FreeSerf project and click Build
* if successful, the build generates c:\freeserf\build\src\Debug\FreeSerf.exe
* done with Visual Studio, close if you want
* copy a game data file **from the original Settlers/Serf City game** like SPAE.PA to the same dir FreeSerf.exe is in, c:\freeserf\build\src\Debug\
* copy SDL2.dll from C:\tools\vcpkg\packages\sdl2_x86-windows\bin to same dir, c:\freeserf\build\src\Debug\
* game should start and run
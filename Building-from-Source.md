Having never compiled code before on Windows, I struggled quite a lot getting the game to compile and run from source.  The HACKING.md file was very helpful but not quite enough.

To compile and run on windows (Win7 64bit) I did the following:

* download/install Microsoft Visual Studio 2017 Community Edition 
* download/install git client
* download/install cmake  (might not be necessary, Visual Studio likely includes it)
* download/install SDL2 and SDL2_mixer *devel*  - not source or runtime lib
* from commandline:  git clone https://github.com/freeserf/freeserf.git
* set env vars using Control Panel->Edit Environment Variables according to the HACKING.md
* SDL2DIR c:\SDL\SDL2-2.0.9      # cmake fails without this
* SDL2MIXERDIR c:\SDL\SDL2_mixer-2.0.4     # cmake fails without this, despite being listed as optional
* I didn't use SDL2IMAGE, it didn't seem to be required 
* No matter what I did I could not get XMPDIR to work.  First of all libxmp is distributed only as source and it appears a binary is required in addition to the XMP.h file.  I tried compiling libxmp with MinGW/MSYS but even with the compiled version no matter what I set for env vars the FindXMP.cmake would never find it.  The HACKING.md says it is optional but I couldn't build without it.  While troubleshooting I noticed that "AppVeyor" installs libxmp-lite with "vcpkg" commands.  I downloaded and installed vcpkg from github and ran basically the same commands in the AppVeyor.yaml:
vcpkg install libxmp-lite:x86-windows
vcpkg integrate install
* cd freeserf
* mkdir build
* cd build
* cmake -DCMAKE_TOOLCHAIN_FILE=c:/vcpkg/scripts/buildsystems/vcpkg.cmake ..
* after doing this my cmake finally succeeded and I got FreeSerf.sln file which I could then open in Visual Studio
* in Visual Studio I attempted to build the FreeSerf project but, as of the current freeserf build in git cmake build fails as I described and worked-around in issue #412
* after making the changes in #412 I was able to build FreeSerf project in Visual Studio,  which generated build/src/Debug/FreeSerf.exe
* FreeSerf.exe crashes saying SDL.dll is missing, you have to copy it from your SDL dir to the FreeSerf.exe dir
* same with SDL_mixer.dll
* once both SDL dlls in place, running FreeSerf.exe without an original game data file causes it to exit with no obvious error.  I copied my SPAE.PA file from DOS Settlers game dir into the same dir as FreeSerf.exe and the game starts correctly, with sound and music.

* I suspect using vcpkg commands or AppVeyor itself (which I'm not failiar with) would be an easier way to get the SDL2 components, but I'm not sure if it will set the right env vars or if they still have to be specified.
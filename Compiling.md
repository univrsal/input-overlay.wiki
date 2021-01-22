This guide should help you compile input overlay from source, if you wish to do so.

## OBS build setup
For development and compiling on windows you need a working build of obs studio, on linux it's not needed for the master branch, but is required for the legacy branch. So unless you just want to compile the master branch on linux, you'll have to follow the official guides for building obs-studio from source:
- [Windows](https://github.com/obsproject/obs-studio/wiki/install-instructions#windows-build-directions)
- [Linux](https://github.com/obsproject/obs-studio/wiki/install-instructions#linux-build-directions)

## Building the plugin (legacy branch)
After that you should have a folder called 'obs-studio' with a subfolder called 'plugins' simply clone this repository into the 'plugins' folder:
``git clone --recursive https://github.com/univrsal/input-overlay.git -b legacy``
Now edit the ``CMakeLists.txt`` in the plugin folder and append ``add_subdirectory(input-overlay)``.

On Windows you now have to open CMake again and point the variables to the correct paths:
- ``UIOHOOK_INCLUDE_DIR`` to ``input-overlay/libuiohook/include``
- ``UIOHOOK_LIBRARY`` to ``input-overlay/libuiohook/bin/[win32/win64]/uiohook.lib``

On linux you'll need libuiohook installed correctly for your distro, or run CMake Gui and set the uiohook paths like this:
- ``UIOHOOK_INCLUDE_DIR`` to ``<path to libuiohook>/include``
- ``UIOHOOK_LIBRARY`` to ``<path to libuiohook>/libuiohook.so``

Now you can open your obs-studio solution in Visual studio and compile obs-studio with input-overlay, or if you're on linux you can open the project in QtCreator or build it directly over the command line:
``make -j<jobs> && make install`` where ``<jobs>`` is usually the amount of CPU cores. This command has to be run in the build directory you made when following the build instructions for obs studio.

Note that libuiohook provides nightly builds in the 1.2 branch, which you can get [here](https://github.com/kwhat/libuiohook/actions?query=workflow:%22Nightly+Build%22).

Now you should have a build of obs-studio with input-overlay installed. You might need to copy uiohook.dll into the plugins folder on windows, otherwise it won't start.

## Building the plugin (master branch, v5.0 and up)
It's recommended that you get a full build environment of obs-studio. This is only required on windows, but recommended for linux if you want to develop or debug the plugin. Here's the instructions for that:
- [Windows](https://github.com/obsproject/obs-studio/wiki/install-instructions#windows-build-directions)
- [Linux](https://github.com/obsproject/obs-studio/wiki/install-instructions#linux-build-directions)

After you've got obs built and running (On linux I recommend QtCreator for development) you can now clone this repository with
```git clone --recursive https://github.com/univrsal/input-overlay.git```

On linux you can now open the repository in QtCreator or build it directly with ``$ cd input-overlay && mkdir build && cd build && cmake .. && make -j8``. On Windows you'll have to open CMake gui and set the following paths
- "where is the source code": To the input-overlay repository
- "where to build the binaries": The folder where you want the binaries to be build (usually a folder called "build" in the repository folder)

Now add the following entries:

Replace **{OBS_SOURCE}** with the path you used for "where is the source code" when building obs studio.
Replace **{OBS_BINARIES}** with the path you used for "where to build the binaries" when building obs studio.
Replace **RelWithDebInfo** with Debug or Release, if you build obs studio in debug or release mode.

- "QTDIR", Type: PATH, Value: Same path as when building obs (e.g. D:\Qt\5.15.2\msvc2019_64)`
- "DepsPath", Type: PATH, Value: Same path as when building obs (e.g. C:\obs-deps\win64)
- "LibObs_DIR", Type: PATH, Value: "{OBS_BINARIES}\libobs"
- "LIBOBS_INCLUDE_DIR", Type: PATH, Value: "{OBS_SOURCE}\libobs"
- "LIBOBS_LIB, Type: FILEPATH, Value: "{OBS_BINARIES}\libobs\RelWithDebInfo\obs.lib"
- "OBS_FRONTEND_LIB", Type: FILEPATH, Value: "{OBS_BINARIES}\UI\obs-frontend-api\RelWithDebInfo\obs-frontend-api.lib" `
- "PTHREAD_LIB", Type: FILEPATH, Value: "{OBS_BINARIES}\deps\w32-pthreads\RelWithDebInfo\w32-pthreads.lib" `

Lastly if you only want to build the plugin (not the client software, or the config creation tool) uncheck ``ENABLE_TOOL`` and ``ENABLE_CLIENT``. If these options aren't in the entry list click configure (ignore the error) and they should show up.

Now click configure again (if there's still an error now something's wrong), then generate and finally open project. You should now have a Visual Studio solution with input-overlay.

## Building io-client
This tool has all its dependencies packed into the repository, so just open CMake gui and set the following options.
- "where is the source code": To the input-overlay repository
- "where to build the binaries": The folder where you want the binaries to be build (usually a folder called "build" in the repository folder)

Click configure (ignore the error message), then uncheck ``ENABLE_TOOL`` and ``ENABLE_PLUGIN`` in the list. Now click configure again (if there's still an error something's wrong), then generate and finally open project. You should now have a Visual Studio solution with just io-client.

On linux you can do the process through the terminal:
```
cd input-overlay && mkdir build && cmake .. -DENABLE_TOOL=OFF -DENABLE_PLUGIN=OFF && make -j8
```

## Building io-cct
You will need SDL2, SDL2_Image and SDL2_TTF. If you are on linux make sure that the correct packages for that are installed, for windows you can get the VC development binaries here. Just look for ``SDL2-devel-2.*.*-VC.zip``, ``SDL2_image-devel-2.*.*-VC.zip`` and ``SDL2_ttf-devel-2.*.*-VC.zip`` (unzip them somewhere and use the path when configuring in CMake gui):
- [SDL2](https://www.libsdl.org/download-2.0.php)
- [SDL2_image](https://www.libsdl.org/projects/SDL_image/)
- [SDL2_ttf](https://www.libsdl.org/projects/SDL_ttf/)

Open CMake gui and set the following options.
- "where is the source code": To the input-overlay repository
- "where to build the binaries": The folder where you want the binaries to be build (usually a folder called "build" in the repository folder)

Click configure (ignore any errors, we'll fix them now), then add the following entries (Replace **{VERSION}** with the latest SDL2, SDL2_Image and SDL2_ttf version):
- "SDL2_INCLUDE_DIRS", Type: PATH, Value: "{SDL2_VC_PATH}\SDL2-{VERSION}\include" `
- "SDL2TTF_INCLUDE_DIRS", Type: "{SDL2_TTF_VC_PATH}\SDL2_ttf-{VERSION}\include" `
- "SDL2IMAGE_INCLUDE_DIRS", Type: PATH: "{SDL2_IMAGE_VC_PATH}\SDL2_image-{VERSION}\include" `
- "SDL2_LIBRARIES", Type: FILEPATH, Value: "{SDL2_VC_PATH}\SDL2-{VERSION}\lib\x64\SDL2.lib" `
- "SDL2TTF_LIBRARIES", Type: FILEPATH, Value: "{SDL2_TTF_VC_PATH}\SDL2_ttf-{VERSION}\lib\x64\SDL2_ttf.lib" `
- "SDL2IMAGE_LIBRARIES", Type: FILEPATH, Value: "{SDL2_IMAGE_VC_PATH}\SDL2_image-{VERSION}\lib\x64\SDL2_image.lib" ..

Now click configure then generate and finally open project.

On linux you can do the process through the terminal:
```
cd input-overlay && mkdir build && cmake .. -DENABLE_CLIENT=OFF -DENABLE_PLUGIN=OFF && make -j8
```
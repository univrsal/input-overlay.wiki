This guide should help you compile input overlay from source, if you wish to do so.

## OBS build setup
Since this plugin is designed to be compiled alongside obs-studio (For easier debugging) you'll need all the requirements to compile obs-studio. Technically plugins can be compiled without compiling obs-studio but it doesn't really simplify the process. So first make sure you get a working development environment for obs-studio, for a guide on how to do that follow the official one:
- [Windows](https://github.com/obsproject/obs-studio/wiki/install-instructions#windows-build-directions)
- [Linux](https://github.com/obsproject/obs-studio/wiki/install-instructions#linux-build-directions)

## Building the plugin
After that you should have a folder called 'obs-studio' with a subfolder called 'plugins' simply clone this repository into the 'plugins' folder:
``git clone --recursive https://github.com/univrsal/input-overlay.git``
(If you want to compile the currently stable release, run ``git checkout legacy``)
Now edit the ``CMakeLists.txt`` in the plugin folder and append ``add_subdirectory(input-overlay)``.

On Windows you now have to open CMake again and point the variables to the correct paths:
- ``NETLIB_INCLUDE_DIR`` to ``input-overlay/netlib/include``
- ``NETLIB_LIBRARY`` to ``input-overlay/netlib/bin/[win32/win64]/netlib.lib``
- ``UIOHOOK_INCLUDE_DIR`` to ``input-overlay/libuiohook/include``
- ``UIOHOOK_LIBRARY`` to ``input-overlay/libuiohook/bin/[win32/win64]/uiohook.lib``

On linux for the master branch the paths are automatically set, for legacy, you'll have to either have libuiohook installed correctly for your distro, or run CMake Gui and set the uiohook paths like this:
- ``UIOHOOK_INCLUDE_DIR`` to ``input-overlay/libuiohook/include``
- ``UIOHOOK_LIBRARY`` to ``input-overlay/libuiohook/bin/linux64/libuiohook.so``

Now you can open your obs-studio solution in Visual studio and compile obs-studio with inpu-overlay, or if you're on linux you can open the project in QtCreator or build it directly over the command line:
``make -j<jobs> && make install`` where ``<jobs>`` is usually the amount of CPU cores. This command has to be run in the build directory you made when following the build instructions for linux.

If you run into issues with libraries on linux, you can compile/install [netlib](https://github.com/univrsal/netlib) and [libuiohook](https://github.com/kwhat/libuiohook) yourself and replace the paths with your own binaries.

Note that libuiohook provides nightly builds in the 1.2 branch, which you can get [here](https://github.com/kwhat/libuiohook/actions/runs/117016774).

## Building io-client
This tool only requires [netlib](https://github.com/univrsal/netlib) and libuiohook. The former is currently included in the repository and therefore doesn't have to be installed. Compiling should only be the usual steps for cmake:
```cd io-client && mkdir build && cd build
cmake ..
make -j8
```
Or create a Visual Studio solution on windows.

## Building io-cct
You will need SDL2, SDL2_Image and SDL2_TTF. If you are on linux make sure that the correct packages for that are installed, for windows you can get the MSCV development binaries here:
- [SDL2](https://www.libsdl.org/download-2.0.php)
- [SDL2_image](https://www.libsdl.org/projects/SDL_image/)
- [SDL2_ttf](https://www.libsdl.org/projects/SDL_ttf/)
When configuring the project with cmake point the missing paths to the *.lib files and the include directory.
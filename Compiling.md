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

If you run into issues with libraries on linux, you can compile/install [netlib](https://github.com/univrsal/netlib) and [libuiohook](https://github.com/univrsal/libuiohook) yourself and replace the paths with your own binaries.
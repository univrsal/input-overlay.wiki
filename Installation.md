Make sure you always get the [latest](https://github.com/univrsal/input-overlay/releases) release.
There is also a **[video tutorial](https://www.youtube.com/watch?v=7DTVIh3w6U8)** showing the installation and usage.

Each release contains these files (`X.Y.Z` is the version):

| File | What it is |
|---|---|
| `input-overlay-X.Y.Z-windows-x64-Installer.exe` | Windows installer |
| `input-overlay-X.Y.Z-windows-x64.zip` | Manual install files for Windows |
| `input-overlay-X.Y.Z-presets.zip` | Preset files **_YOU NEED THESE UNLESS YOU HAVE MADE YOUR OWN PRESET_** |
| `input-overlay-X.Y.Z-x86_64-linux-gnu.deb` | Debian/Ubuntu installer |
| `input-overlay-X.Y.Z-x86_64-linux-gnu.zip` | Manual install files for Linux, includes the prebuilt io_client |

The `-dbgsym.ddeb` and `-source.tar.xz` files are debug symbols and source code, you don't need them to use the plugin.

## Windows

Starting with OBS Studio 33 plugins belong in `C:\ProgramData\obs-studio\plugins`. Plugins in the old location inside the OBS installation folder (`C:\Program Files\obs-studio\obs-plugins\64bit`) are marked as **Legacy** in the plugin manager and **will not be loaded by OBS Studio 34 and newer**. See [Legacy Plugin Locations](https://obsproject.com/kb/legacy-plugin-locations) for details.

### Installer
Your best bet is to download the installer, it'll take care of everything. It installs the plugin to `C:\ProgramData\obs-studio\plugins\input-overlay` and removes files left over by older versions of input-overlay from the OBS installation folder.

### Manual installation
Extract the zip archive into `C:\ProgramData\obs-studio\plugins` (create the folder if it doesn't exist). The `ProgramData` folder is hidden by default, so paste the path into the address bar of the file explorer. Afterwards the folder should look like this:

```
C:\ProgramData\obs-studio\plugins\input-overlay\
├── input-overlay.dll
├── SDL3.dll
├── data\
└── io_client\
```

If you previously installed an older version manually, delete `obs-plugins\64bit\input-overlay.dll` and the folder `data\obs-plugins\input-overlay` from your OBS installation folder, otherwise OBS will show a second, legacy copy of the plugin.

### Portable mode
Portable versions of OBS don't load plugins from `ProgramData`. Instead put the `input-overlay` folder into a folder called `plugins` inside your portable OBS folder, e.g. `D:\obs-portable\plugins\input-overlay\input-overlay.dll`. You can also use the installer and select that folder when it asks for the installation location.

### Please note:

- If you're having issues getting the plugin to load you might be missing the [Visual C++ Redistributables](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- The plugin _**does not and will not work with Streamlabs OBS**_!
- Since this plugin hooks into input you shouldn't open two instances of OBS, because it will result in stuttering input. If you do need two instances, you might want to look into [portable mode](https://github.com/obsproject/obs-studio/wiki/install-instructions#portable-version) of obs.

## Linux

### Debian/Ubuntu
If you use Ubuntu or Debian you can use the .deb installer. It installs the plugin system wide.

### Manual installation
The zip archive contains a folder called `input-overlay` with the plugin and the prebuilt io_client. Where it goes depends on your OBS version, you can tell which one the archive was built for by its contents:

- **OBS Studio 33 and newer:** the archive contains `input-overlay/input-overlay.so`. Extract it into `~/.local/share/obs-studio/plugins` (or `$XDG_DATA_HOME/obs-studio/plugins` if you've set `XDG_DATA_HOME`):
  ```
  ~/.local/share/obs-studio/plugins/input-overlay/
  ├── input-overlay.so
  ├── data/
  └── io_client
  ```
- **OBS Studio 32 and older:** the archive contains `input-overlay/bin/64bit/input-overlay.so`. Extract it into `~/.config/obs-studio/plugins`:
  ```
  ~/.config/obs-studio/plugins/input-overlay/
  ├── bin/64bit/input-overlay.so
  ├── data/
  └── io_client
  ```

OBS Studio 33 still loads plugins from `~/.config/obs-studio/plugins` but marks them as **Legacy**, and future versions will stop loading them. A plugin built for OBS 32 or older won't load in OBS 33, so always use the archive that matches your OBS version.

If no matching archive is available you'll have to build the plugin from source. If you use the flatpak version of obs I can't help you as I have no experience with it.

**For Arch-based linux distros:**

You should be able to install the plugin via the [AUR](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=input+overlay&outdated=&SB=n&SO=a&PP=50&do_Search=Go).

## Note about Wayland and mouse/keyboard input not working
libuiohook cannot hook into mouse and keyboard input on Wayland and therefore only gamepad overlays will reliably work. If you need keyboard or mouse overlays you either have to use X11 or try running OBS with `QT_QPA_PLATFORM=xcb obs` as a workaround.

# Troubleshooting
After the installation is done you should see both a new source type in the list of sources as well as a new menu option under tools:

![image](https://github.com/univrsal/input-overlay/assets/8353672/c7eb4734-a0a7-49b8-b28a-a94c36eca5b0)
![image](https://github.com/univrsal/input-overlay/assets/8353672/453926dc-b44e-4b75-9be9-fd2950de987c)

If neither of those options show up OBS couldn't load the plugin. If that is the case make sure that you followed the installation process closely. You can check [the OBS log](https://obsproject.com/forum/threads/please-post-a-log-with-your-issue-heres-how.23074/) and look for input overlay. It should show up like this (`input-overlay.so` on Linux)
```
12:37:56.741: ---------------------------------
12:37:56.741:   Loaded Modules:
[... more lines ...]
12:37:56.741:     input-overlay.dll
[... more lines ...]
12:37:56.741: ---------------------------------
```

If the plugin manager in OBS Studio 33 or newer shows input-overlay as **Legacy**, it was loaded from an old location. Move it to the location described above for your platform.

## After installing
Head over to [usage](https://github.com/univrsal/input-overlay/wiki/Usage) for information on how to use the plugin.

Make sure you always get the [latest](https://github.com/univrsal/input-overlay/releases) release.
There is also a **[video tutorial](https://www.youtube.com/watch?v=7DTVIh3w6U8)** showing the installation and usage.

![img](https://i.imgur.com/DgWDi35.png)
### 1: Windows installer (5 for 32bit)
### 2: Manual install files for Windows (6 for 32bit)
### 3: Preset files **_YOU NEED THESE UNLESS YOU HAVE MADE YOUR OWN PRESET_**
### 4: Debian installer

## Windows

Your best bet is to download the installer (Number 1 in the picture), it'll take care of everything (except if you installed obs studio to a custom location you might have to check that the path is correct in the installer). You can also install it manually via the zip archive (Number 2 in the picture). Inside it are three folders. The folder "obs-plugins" and "data" need to go in the root folder of your obs installation:

![Installation](https://i.imgur.com/77Pj6yG.png)

Now head over to [usage](https://github.com/univrsal/input-overlay/wiki/Usage) for information on how to use the plugin.
### Please note:

- If you're having issues getting the plugin to load you might be missing the [Visual C++ Redistributables](https://aka.ms/vs/17/release/vc_redist.x64.exe).
- The plugin _**does not and will not work with Streamlabs OBS**_!
- Since this plugin hooks into input you shouldn't open two instances of OBS, because it will result in stuttering input. If you do need two instances, you might want to look into [portable mode](https://github.com/obsproject/obs-studio/wiki/install-instructions#portable-version) of obs.
## Linux

If you use Ubuntu or Debian you can use the .deb installer inside the zip archive (Number 4 in the screenshot). Other distros currently have to either build the plugin from source or [extract the binaries from the debian installer and move them into the correct folders manually](https://vrsal.xyz/issues/linux). If you use the flatpak version of obs I can't help you as I have no experience with it

**For Arch-based linux distros:**

You should be able to install the plugin via the [AUR](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=input+overlay&outdated=&SB=n&SO=a&PP=50&do_Search=Go).

## Note about Wayland and mouse/keyboard input not working
libuiohook cannot hook into mouse and keyboard input on Wayland and therefore only gamepad overlays will reliably work. If you need keyboard or mouse overlays you either have to use X11 or try running OBS with `QT_QPA_PLATFORM=xcb obs` as a workaround.

# Troubleshooting
After the installation is done you should see both a new source type in the list of sources as well as a new menu option under tools:

![image](https://github.com/univrsal/input-overlay/assets/8353672/c7eb4734-a0a7-49b8-b28a-a94c36eca5b0)
![image](https://github.com/univrsal/input-overlay/assets/8353672/453926dc-b44e-4b75-9be9-fd2950de987c)

If neither of those options show up OBS couldn't load the plugin. If that is the case make sure that you followed the installation process closely. You can check [the OBS log](https://obsproject.com/forum/threads/please-post-a-log-with-your-issue-heres-how.23074/) and look for input overlay. It should show up like this
```
12:37:56.741: ---------------------------------
12:37:56.741:   Loaded Modules:
[... more lines ...]
12:37:56.741:     input-overlay.dll
[... more lines ...]
12:37:56.741: ---------------------------------
```

## After installing
Head over to [usage](https://github.com/univrsal/input-overlay/wiki/Usage) for information on how to use the plugin.


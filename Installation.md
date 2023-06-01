Make sure you always get the [latest](https://github.com/univrsal/input-overlay/releases) release.

![img](https://i.imgur.com/DgWDi35.png)
### 1: Windows installer (5 for 32bit)
### 2: Manual install files for Windows (6 for 32bit)
### 3: Preset files **_YOU NEED THESE UNLESS YOU HAVE MADE YOUR OWN PRESET_**
### 4: Debian installer

## Windows

Your best bet is to download the installer (Number 1 in the picture), it'll take care of everything (except if you installed obs studio to a custom location you might have to check that the path is correct in the installer). You can also install it manually via the zip archive (Number 2 in the picture). Inside it is a folder called "plugin" The contents of that folder need to go in the root folder of your obs installation:

![Installation](https://i.imgur.com/77Pj6yG.png)

Now head over to [usage](https://github.com/univrsal/input-overlay/wiki/Usage) for information on how to use the plugin.
### Please note:

- If you're on a fresh installation of windows or you don't play any games there's a high chance that you don't have the [Visual C++ 2019 Redistributables](https://obsproject.com/visual-studio-2019-runtimes) installed, which are _**required**_.
- The plugin _**does not and will not work with Streamlabs OBS**_!
- Since this plugin hooks into input you shouldn't open two instances of OBS, because it will result in stuttering input. If you do need two instances, you might want to look into [portable mode](https://github.com/obsproject/obs-studio/wiki/install-instructions#portable-version) of obs.
## Linux

If you use Ubuntu or Debian you can use the .deb installer inside the zip archive (Number 4 in the screenshot). Other distros currently have to either build the plugin from source or [extract the binaries from the debian installer and move them into the correct folders manually](https://vrsal.xyz/issues/linux). If you use the flatpak version of obs I can't help you as I have no experience with it

**For Arch-based linux distros:**

You should be able to install the plugin via the [AUR](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=input+overlay&outdated=&SB=n&SO=a&PP=50&do_Search=Go).

Now head over to [usage](https://github.com/univrsal/input-overlay/wiki/Usage) for information on how to use the plugin.
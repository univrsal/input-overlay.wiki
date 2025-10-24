# input-overlay wiki
### Contents
- [Installation](https://github.com/univrsal/input-overlay/wiki/Installation)
- [Usage](https://github.com/univrsal/input-overlay/wiki/Usage)
  - [input-overlay](https://github.com/univrsal/input-overlay/wiki/Usage#websocket-server)
  - [input-history](./Input-History)
  - [WebSocket Server](./Usage#websocket-server-replacement-for-input-history)
  - [Remote connection](https://github.com/univrsal/input-overlay/wiki/Usage#remote-connection)
  - [io-cct](https://github.com/univrsal/input-overlay/wiki/Usage#io-cct)
- [Creating presets](https://github.com/univrsal/input-overlay/wiki/Creating-presets)
- [Contributing](https://github.com/univrsal/input-overlay/wiki/Contributing)
  - [Developing](https://github.com/univrsal/input-overlay/wiki/Contributing#developing)
  - [Translating](https://github.com/univrsal/input-overlay/wiki/Contributing#translating)
  - [Bug reports](https://github.com/univrsal/input-overlay/wiki/Contributing#bug-reports)
  - [Submitting overlays](https://github.com/univrsal/input-overlay/wiki/Contributing#submitting-overlays)
- [FAQ](https://github.com/univrsal/input-overlay/wiki#FAQ)
- [Contact](https://github.com/univrsal/input-overlay/wiki#contact)
***

- [Video tutorial](https://www.youtube.com/watch?v=7DTVIh3w6U8) explaining the installation of the plugin and all new features
- [Video tutorial](https://www.youtube.com/watch?v=BdJ8OM353qM) explaining the preset editor

### FAQ
#### I installed it and it doesn't work, your plugin sucks. (not a real question)

Did you closely follow the [installation instructions](./Installation)? Did you download the correct version? If the (honest) answer to those questions is 'yes' you can ask for help in the [obs forums thread](https://obsproject.com/forum/threads/input-overlay.72759/).

#### Can you create this overlay for me?

Generally the answer is no. I made a [tool](./Usage#io-cct), which you can use to create your own overlays. If you run into issues with that (after watching the tutorial video for it) feel free to ask me though.

#### Can you add this feature? 

Unless it's very trivial I don't plan on adding anything after 5.0. You can still submit a request, although I can't guarantee anything.

#### Does this work on macOS?

Yes and no. The only dependency I use is compatible with macOS, but I won't spend any time myself on porting it.
So as of right now there's no way of using this on macOS.

#### How does (insert feature) work?
You can find explanations for the entire plugin on this wiki.

#### Where are the keycodes?
Generally you should use [io-cct](./Usage#io-cct) which will find the keycode for you, otherwise they're here:

For v5.6 and older:
- [Keyboard](https://github.com/kwhat/libuiohook/blob/1.2/include/uiohook.h#L137)
- [Mouse](https://github.com/kwhat/libuiohook/blob/1.2/include/uiohook.h#L393)

For v5.1 and newer:
- [Keyboard](https://github.com/TolikPylypchuk/libuiohook/blob/1.3/include/uiohook.h#L142)
- [Mouse](https://github.com/TolikPylypchuk/libuiohook/blob/1.3/include/uiohook.h#L398)

#### What fonts do the wasd and qwerty presets use?
BigNoodleTooOblique and Futura No2 D Demi Bold, you can get the *.psd files [here](https://github.com/univrsal/input-overlay/raw/v5.0.0/docs/cct/layout-projects.zip).

#### My [gamepad or other arcane input device that I've never heard of] doesn't work, what now?
I don't know. I only have one gamepad to test with and anything beyond that is a mystery to me. If your game pad works in the [config creation tool](https://github.com/univrsal/input-overlay/wiki/Usage#io-cct) but doesn't work in obs you can try following [these instructions](https://www.youtube.com/watch?v=Tk_eMJpiOb4) to load your gamepad preset in the obs browser source, this defers gamepad input handling to Chromium (i.e. a web browser) which usually work (maybe).

### Contact
You can reach me over the contacts listed on [vrsal.cc](https://vrsal.cc)
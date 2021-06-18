# input-overlay wiki
### Contents
- [Installation](./Installation)
- [Usage](./Usage)
  - [input-overlay](./Usage#input-overlay)
  - [WebSocket Server](./Usage#wss)
  - [Remote connection](./Usage#remote-connection)
  - [io-cct](./Usage#io-cct)
- [Creating presets](Creating-presets)
- [Contributing](Contributing)
  - [Developing](Contributing#Developing)
  - [Translating](Contributing#Translating)
  - [Feature requests](Contributing#feature-requests)
  - [Bug reports](Contributing#bug-reports)
  - [Submitting overlays](Contributing#submitting-overlays)
- [FAQ](#FAQ)
- [Contact](#Contact)
***

### FAQ
**I installed it and it doesn't work, your plugin sucks. (not a real question)**

Did you closely follow the [installation instructions](./Installation)? Did you download the correct version? If the (honest) answer to those questions is 'yes' you can submit an issue and I'll try my best to help you.

**Can you create this overlay for me?**

Generally the answer is no. I made a [tool](./Usage#io-cct), which you can use to create your own overlays. If you run into issues with that (after watching the tutorial video for it) feel free to ask me though.

**Can you add this feature?**

Unless it's very trivial I don't plan on adding anything after 5.0. You can still submit a request, although I can't guarantee anything.

**Does this work on macOS?**

Yes and no. The only dependency I use is compatible with macOS, but I won't spend any time myself on porting it.

**How does this (insert feature) work?**
You can find explanations for the entire plugin on this wiki.

**Where are the keycodes?**
Generally you should use [io-cct](./Usage#io-cct) which will find the keycode for you, otherwise they're here:
- [Keyboard](https://github.com/kwhat/libuiohook/blob/1.2/include/uiohook.h#L137)
- [Mouse](https://github.com/kwhat/libuiohook/blob/1.2/include/uiohook.h#L393)
***

### Contact
You can reach me over
- [email](mailto:uni@vrsal.de)
- Here on github
- [OBS forums](https://obsproject.com/forum/members/universallp.53146/)
- Discord/the OBS Discord (universal#8427).
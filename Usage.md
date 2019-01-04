As for most content, there are videos about this topic, so if you don't like reading you can watch them instead.

## input-overlay
This new source type takes an image and a config file to visualize the current state of different input devices.
First grab yourself a preset from the ``presets`` folder you extracted during the installation. There's a couple of premade and community made ones, so just use whichever you like and extract it or [create your own](./io-cct). For this test I'll use ``wasd.zip``.

Now create a new input-overlay source, and provide the source with both the texture and the config file of your chosen preset:
![obs](https://i.imgur.com/Ox65c5D.png)

That's it. Unless you chose a mouse or gamepad overlay, there's no further configuration needed. If you did here's some information on how to configure them:

### Gamepad Overlay
The gamepad overlay offers two additional configuration options. "Gamepad id" and "dead zones". If you're on linux there won't be any deadzone options, because linux doesn't capture the input as precise as windows.

#### Gamepad id
is the specific gamepad of which you want the input to be displayed. Since there can be more than one gamepad connected to a computer, you'll have to decide which one to use. "0" means Player 1, "1" means Player 2, and so on.

#### Left stick deadzone / Right stick deadzone
On windows the movement of the analog sticks is captured very precisely (a value roughly between -32000 and 32000), which means that even the slightest movement will be displayed. Additionally cheaper or older gamepads tend to report movement, even though the analog stick has not been touched. With the dead zone value you can specify a radius in which movement will be ignored, though too high values are not recommended.

### Mouse overlay
If you use a mouse overlay with movement enabled, you'll be presented with additional options:

#### Mouse sensitivity
This value determines how much mouse movement has how much impact on the displayed movement. This only applies if you use the "dot movement" preset. If you move your mouse to the left the dot will also move to the left. Currently the sensitivity is an inverse ratio, meaning that if it's lower the mouse movement will be amplified. If you move slightly to the left the dot will move quite a bit. If it's higher it will move less. (I might change it so it's not as confusing anymore)

#### Monitor center
This option is very useful, since mouse movement is only really interesting when playing games. With this option enabled the displayed mouse movement will be far more accurate. For this to work you will need to find out the center of your screen (duh). Now it's important to remember, that if you do not play the game in fullscreen, the values you need to put in ``Monitor horizontal center`` and ``Monitor vertical center`` are not the exact center of your screen.

So first of if you do play in full screen, you can assume that horizontal center is ``Screen Width / 2`` and vertical center is ``Screen height / 2``. If that doesn't work you'll have to use the second method.

If you do not play in full screen or using the screen size didn't work, you can use this method. Start the program called ``demo_hook.exe`` (There's also a linux version), which is located inside the "util" folder in the release zip archive. On windows I'd recommend you hold Shift and then right click somewhere inside the folder and then click on ``Open PowerShell window here``. Then type ``demo_hook.exe`` and press enter, that way the command line will stay open even after the program has closed. After you've started it enter your game and move your mouse around for a while.
## input-history

## Remote connection

## io-cct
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

If you do not play in full screen or using the screen size didn't work, you can use this method. Start the program called ``demo_hook.exe`` (There's also a linux version), which is located inside the "util" folder in the release zip archive. On windows I'd recommend you hold Shift and then right click somewhere inside the folder (Not on any file) and then click on ``Open PowerShell window here``. Then type ``demo_hook.exe`` and press enter, that way the command line will stay open even after the program has closed. After you've started it enter your game and move your mouse around for a while. Then press Escape, which will close the program. Now after you leave the game the command line will be full of input which looks like this:

``id=9,when=0,mask=0x0,x=581,y=475,button=0,clicks=0``

Now what we're interested in are the values ``x=581`` and ``y=475``. Everytime you move your mouse in the game the game will put it back to the center of the game screen. So there should now be a lot of lines which all contain roughly the same x and y values. Take the one that appears the most and put the x values as ``horizontal center`` and the y values as ``vertical center``. If you have to screens you can also leave the program running on the second screen so you can monitor the values while in game.

#### Mouse deadzone
This specifies a region in which mouse movements will be ignored. So you can filter out slight movements, which should be ignored. Higher value means more significant movements will be ignored.

## input-history

## Remote connection
The remote connection allows you to connect multiple computers with input-overlay and display their input on stream. For this you'll have to configure input-overlay first, though:
1. Go to ``Tools`` at the top of obs-studio
2. Click on ``input-overlay configuration``
3. Check ``Enable remote connection``
4. Specify which port to use for network communication (default is fine)
5. Restart obs-studio

Now you'll have to start the client software on all devices that you want to connect. The client software can be found in the "util" folder inside the release zip. To start it provide it with the following arguments:

``io_client.exe <server ip> <client name> <port>``

Run the program with no arguments to see the whole list. The server IP will be shown in the configuration screen of obs-studio (On linux you'll have to find it out over other methods ``$ ip addr`` or ``$ ipconfig``). This is the local IP address of the computer that runs obs-studio.

Now if the connection has been established, you can choose which overlay source the input of which client:

![source selection](https://i.imgur.com/nt96z9D.png)

If anything went wrong, you can enable logging in the input-overlay configuration and check the log for more information.

## io-cct
This program lets you create config files for overlays. You can download the most recent version of it along the [latest release](https://github.com/univrsal/input-overlay/releases). Once you opened it, just provide it with an existing or new config path and a valid image file:

![iocct](https://i.imgur.com/X39dmBp.png)

Click OK and you can start editing/creating. The controls are:
- Left click select top most element
- Right click and dragging moves the view around
- Scrolling zooms in/out

You can now add, modify and remove elements with the controls on the right. These are the current available types:
- Static texture
- Buttons
- Mouse wheel
- Mouse movement
- Gamepad analog stick
- Gamepad trigger
- Gamepad ID
- Text
- Gamepad D-Pad

Most of them are pretty straightforward: Select the subregion of the unpressed texture and fill out the information on the left. Here are all explanations for the properties of each type:

#### Button
Keycodes can be recorded, if "Record keybind" is checked. Then just select the textbox and press the respective key or button.

#### Mouse wheel
As explained in the tool, you only have to select the texture that shows the default mouse wheel. On the right side next to should be in order (and with a 3 pixel gap in between each): Mouse wheel pressed down, mouse wheel scrolling up, mouse wheel scrolling down

#### Mouse movement
The type can either be moving texture or arrow. Moving texture means that the texture you selected will rest where you place the element later and will move in the directions you move your mouse. The radius defines by how much it can at maximum move.

The arrow type means that the texture will be rotated to point in the direction the mouse is being moved. For the rotation the center of the element will be used. The radius is not used for this type.

#### Gamepad analog stick
You can choose whether this stick will represent the movement of the left analog stick on your gamepad or the right one as well as the maximum radius it can move in any direction.

#### Gamepad trigger
You can choose whether this trigger will represent the left or the right trigger on your gamepad. If "Is button" is checked the element will only show either the unpressed texture or the pressed one after a certain threshold is surpassed (Triggers are the type of button on the gamepad that can be pressed down with different strength). If it is not set the strength with which the trigger is being pressed will be represented by gradually filling up the unpressed texture with the filled texture. You can choose in which direction the progression is being displayed with the option "Fill direction:".

#### Gamepad ID
This one is self explanatory. It will show which player is using this gamepad. You select the texture with Player one being selected and then next to it in order (with a 3 pixel gap in between each): Player 2, 3, 4.

#### Text
For this one you don't have to select any texture part. Just type in any text you'd like to display and the format for it, which is also explained in the program:
- %w will turn into the amount the scroll wheel has been scrolled up or down
- %l will turn into the amount of left mouse clicks
- %r will turn into the amount of right mouse clicks
- %m will turn into the amount of middle mouse clicks
- %x will turn into the global mouse position x
- %y will turn into the global mouse position y

"Reset numbers frequently" means that for example the left click counter will be reset once anything, but the left mouse button was clicked. This applies to all mouse button counters.

#### Gamepad D-Pad
As it is explained in the program you have to select the Texture that shows the dpad centered (E.g. an arcade stick, which is in the center). And then next to it in order (with a 3 pixel gap in between each): Dpad to the left, right, up, down, top left, top right, bottom left and bottom right.

***

That's all there's to the different element types.
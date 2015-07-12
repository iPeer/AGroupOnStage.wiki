# Warning

Editing the config file with invalid entries can cause things to break. Don't edit this file unless you know what you're doing.

# Location

The configuration file for AGOS 2 can be found at: `YOURKSPINSTALLLOCATION\GameData\iPeer\AGroupOnStage\PluginData\AGroupOnStage\settings.cfg`

# Entries

Entry name | Type |Entry description | Default value | Since version
-----------|------|------------------|---------------|---------------
InstantCameraTransitions | Boolean| Tells AGOS whether to use instant camera transitions or not when told to change camera mode via action groups | True | 2.0
wPosX | Integer | Used to remember the X position of the AGOS window | 0 | 2.0
wPosY | Integer |Same as above, only for the Y coordinate | 0 | 2.0
HereBeDragons | Boolean | Used to tell AGOS if it should display the "Here Be Dragons" dialog for experimental releases | True | 2.0
LogNodeSaving | Boolean | Used to tell AGOS whether it should dump module save nodes to the debug log during saving. This is mostly useful for debugging purposes. | False | 2.0.2
wPosSX | Integer | Used to remember the X position of the AGOS settings window | 0 | 2.0.7
wPosSY | Integer | Same as above, only for the Y coordinate | 0 | 2.0.7
AllowEE | Boolean | Stands for "Allow Easter Eggs"; (dis)allows AGOS-specific easter eggs | True | 2.0.7
LockInputsOnGUIOpen | Boolean | Allows AGOS to lock certain parts of the game's GUI while it's GUIs are open to help prevent clickthrough | True | 2.0.7
SilenceWhenGUIHidden | Boolean | Stops AGOS producing screen messages if the game's GUI is hidden (F2) | True | 2.0.7
UseStockToolbar | Boolean | Should AGOS use the stock toolbar or Blizzy's? This setting is ignored if Blizzy's toolbar isn't installed | True | 2.0.8
MaxGroupTimeDelay | Float | Maximum amount of time (in seconds) the user can delay a delayed action group for | 10 | 2.0.8
AddAGOSKerbals<sup>1</sup> | Boolean | Allow AGOS to automatically recruit Kerbals relating to AGOS in Sandbox and Science saves | False | 2.0.9
TacosAllDayErrDay | Boolean | Force AGOS to always use the alternate 'shimmyTaco' toolbar buttons | False | 2.0.9
AGOSGroupsLast | Boolean | Tell AGOS if AGOS's custom groups (Toggle Fine Controls, throttle control, etc.) should be listed AFTER stock groups | False | 2.0.9
EnableDebugOptions | Boolean | Enabled AGOS' debug options. Here be dragons: This could break your game, use at your own risk. | False | 2.0.9
DEBUGForceSpecialOccasion | Boolean | [DEBUG OPTION] Force AGOS to fire special occasion code | False | 2.0.9

1. This setting was present in 2.0.8 and defaulted to True. Users who ran 2.0.8 and updated to 2.0.9 or later will find that this setting is True and not the intended default of False.
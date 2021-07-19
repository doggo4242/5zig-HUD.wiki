# 5zig-HUD

* [Install](#Install)
* [Features](#Features)
* [Configuration](#Configuration)
* [Commands](#Commands)
  * [Aliases](#Aliases)
  * [Examples](#Examples)
  * [Arguments](#Arguments)
* [Mapping](#Mapping)
  * [Mapping config file](#Mapping-config-file)
* [Macros](#Macros)
  * [Macro config file](#Macro-config-file)
* [Navigation System](#Navigation-System)

## Install
To install, download the latest release from the releases page, then move the .jar into your mods folder. 
## Features
5zig-HUD shows coordinates, fps, direction, armor durability, death location coordinates, and has a coordinate mapper and macro parser. A demo can be seen on the README.md on the repository homepage.
## Configuration
5zig-HUD generates a config file called "5zigHUD.cfg" on first run, which you can use to change its settings. You can also change settings using commands.

HUD-X sets the x coordinate of the HUD.

HUD-Y sets the y coordinate of the HUD.

HUD-Alignment sets the alignment of the HUD. 0 is horizontal, 1 is vertical.

HUD-Enabled enables/disables the HUD. 0 is disabled, 1 is enabled.

ArmorX sets the x coordinate of the armor pane.

ArmorY sets the y coordinate of the armor pane.

ArmorAlignment sets the alignment of the armor pane. 0 is horizontal, 1 is vertical.

ArmorEnabled enables/disables the armor pane. 0 is disabled, 1 is enabled.

DeathTimerX sets the x coordinate of the death timer.

DeathTimerY sets the y coordinate of the death timer.

DeathTimerAlignment sets the alignment of the death timer. 0 is horizontal, 1 is vertical.

DeathTimerEnabled enables/disables the death timer. 0 is disabled, 1 is enabled.

NavX sets the x coordinate of the navigation compass.

NavY sets the y coordinate of the navigation compass.

NavToDeathEnabled enables/disables the navigation system on death. 0 is disabled, 1 is enabled.

UpdaterEnabled enables/disables the update notification. 0 is disabled, 1 is enabled.
## Commands
All commands are prefixed with `5h` or `/5h` (it does not matter which is used). Messages displayed by commands are only visible to the client player.

`5h dump` dumps current coordinates to chat. alias: `5h d`

`5h dumpDeath` dumps death coordinates to chat. X: 0, Y: 0, Z: 0 is shown if there are no death coordinates. alias: `5h dd`

`5h toggleTimer` enables/disables the death timer. alias: `5h tt`

`5h toggleHUD` enables/disables the HUD. alias: `5h th`

`5h toggleArmorPane` enables/disables the HUD. alias: `5h tap`

`5h checkForUpdates` checks for updates to 5zig-HUD. alias: `5h cfu`

`5h save` saves any settings changed with commands so they persist upon next run of 5zig-HUD. alias: `5h s`

`5h toggleUpdater` enables/disables the update notification. alias: `5h tu`

`5h help` displays a message showing available commands and their purpose. alias: `5h h`

`5h setHUDX <x>` sets the x coordinate of the HUD. This command takes 1 argument. alias: `5h shx`

`5h setHUDY <y>` sets the y coordinate of the HUD. This command takes 1 argument. alias: `5h shy`

`5h setArmorX <x>` sets the x coordinate of the armor pane. This command takes 1 argument. alias: `5h sax`

`5h setArmorY <y>` sets the y coordinate of the armor pane. This command takes 1 argument. alias: `5h say`

`5h setArmorAlignment <0|1>` sets the alignment of the armor pane. This command takes 1 argument. alias: `5h saa`

`5h setHUDAlignment <0|1>` sets the alignment of the HUD. This command takes 1 argument. alias: `5h sha`

`5h setDeathTimerAlignment <0|1>` sets the alignment of the death timer. This command takes 1 argument. alias: `5h sdta`

`5h reset` resets all settings to defaults. alias: `5h r`

`5h updaterOffSave` internal command used by update notification disabler. Disables updater and saves settings. alias: `5h uos`

`5h saveCoords <location name> <x> <y> <z>` saves specified coordinates. Takes a name for the location and the x, y, and z values of the coordinates as arguments. alias: `5h sc`

`5h saveCurrentCoords <location name>` saves current coordinates. Takes a name for the location as an argument. alias: `5h scc`

`5h addMacro <macro name> <macro>` adds a macro. Takes a *one word* name for the macro and the text/command to run as arguments. alias: `5h am`

`5h delMacro <macro>` deletes a macro. Takes the name of the macro as an argument. alias: `5h dm`

`5h getCoords <location>` gets the coordinates of a specified location. Takes the name of the location as an argument. alias: `5h gc`

`5h delCoords <location>` deletes the coordinates of a specified location. Takes the name of the location as an argument. alias: `5h dc`

`5h listMacros` lists all macros. alias: `5h lm`

`5h addAction <action name> <action 1>:<action 2>...` Adds an action. Takes the action name and the desired commands separated by `:` as arguments. alias: `5h aa`

`5h delAction <action name>` Deletes an action. Takes the action name 

`5h listCoords` lists location coordinates for the current world, as well as global coordinates. alias: `5h lc`

`5h listAllCoords` lists location coordinates for all worlds, as well as global coordinates. alias: `5h lac`

`5h setLocationDimension <location> <0|1|2>` sets the dimension of a specified location and sets its world to the current world. Takes the name of the location and 0, 1, or 2 (representing the Overworld, Nether, and End, respectively) as arguments. alias: `5h sld`

`5h setLocationWorld <location>` sets the world of a specified location to the current world. Takes the name of the location as an argument. alias: `5h slw`

`5h nav <location>|<x> <y> <z>` navigates to a specified location. Takes the name of the location or x y and z coordinates as argument(s). alias: `5h n`

`5h setNavX <x>` sets the x coordinate of the navigation compass. Takes the desired x coordinate as an argument. alias: `5h snx`

`5h setNavY <y>` sets the y coordinate of the navigation compass. Takes the desired y coordinate as an argument. alias: `5h sny`

`5h finishNav` stops navigation. alias: `5h fn`

### Aliases
Command aliases are a shorthand version of the command they run. Every alias is made up of the first letters of each word in the command, converted to lowercase.

### Examples: 

The alias of `5h dump` is `5h d`.

The alias of `5h setDeathTimerAlignment` is `5h sdta`
### Arguments
Commands that take arguments take one integer argument that goes after the command.

Example:

In `5h setHUDX 100`, the argument is 100.

## Mapping

Using the four commands `saveCoords`, `saveCurrentCoords`, `getCoords`, and `delCoords`, one can store the coordinates of various locations. For example, if I wanted to save a location called "home", and I was currently at said location, I would run `/5h saveCurrentCoords home`. Then to get the coordinates, I would run `/5h getCoords home`. If I was not at the location but knew the coordinates, I could run `/5h saveCoords home 100 70 100`. If I wanted to delete the coordinates, I would run `/5h delCoords home`. To list all locations and their coordinates, run `/5h listCoords`.

### Mapping config file:

The mapping config file is created on the first run of 5zig-HUD, or if it does not exist. Mappings are saved in the format `<location name>;X: <x coordinate> Y: <y coordinate> Z: <z coordinate>` and separated by newlines. You can add mappings via the config file, but to avoid potential issues, it is recommended to use commands.

## Macros

Using the commands `addMacro` and `delMacro`, one can add and remove macros. For example, if I wanted to make a macro called "h" that then sent "Hi, how's it going" to the chat, I would run `/5h addMacro h Hi, how's it going`. To use the macro, I would enter "h" in the chat, and it would automatically expand to "Hi, how's it going". If I wanted to delete this macro, I would run `/5h delMacro h`. To list all macros, run `/5h listMacros`. Macros can be used on 5zig-HUD commands as well as any other command, however, you cannot have a macro for a macro due to how the parser works. Macros for commands work in the same way as they do for text. If I wanted to add a macro that would teleport me to X: 0 Y: 71 Z: 0 when I entered "home", I would run `/5h addMacro home /tp @s 0 71 0`. A visualization of the examples is shown below:

```
*Player types "h" into chat*
<Player> Hi, how's it going
*Player types "home" into chat*
*Player is teleported to X: 0 Y: 71 Z: 0*
```

### Macro config file:

The macro config file is created on the first run of 5zig-HUD, or if it does not exist. Macros are saved in the format `<macro name>;<command to run/text to send>` and are separated by newlines. You can add macros via the config file, but to avoid potential issues, it is recommended to use commands.

## Navigation System

5zig-HUD's navigation system is a simple navigation system that shows a compass pointing towards the destination coordinates and the degree value of the compass (it is best to have degrees be close to 0). It accepts the location names of coordinates saved with 5zig-HUD and xyz coordinates. It navigates based on the horizontal (XZ) plane, thus it does not take the Y value into account. To use, run `5h nav <location name>` or `5h nav <x> <y> <z>`. A compass icon and text showing the degree value of the compass will appear, pointing to the location entered. The degree value ranges from [-180, 180].

Demo (see bottom right corner): 

The bedrock pillar is the destination

![NavDemo](https://raw.githubusercontent.com/doggo4242/5zig-HUD/main/NavDemo.png)
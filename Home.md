# 5zig-HUD
## Install
To install, download the latest release from the releases page, then move the .jar into your mods folder. 
## Features
5zig-HUD shows coordinates, fps, direction, armor durability, and death location coordinates. A demo can be seen on the README.md on the repository homepage.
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

UpdaterEnabled enables/disables the update notification. 0 is disabled, 1 is enabled.
## Commands
All commands are prefixed with `5h` or `/5h` (it does not matter which is used). Messages displayed by commands are only visible to the client player.

`5h dump` dumps current coordinates to chat. alias: `5h d`

`5h dumpDeath` dumps death coordinates to chat. X: 0, Y: 0, Z: 0 is shown if there are no death coordinates. alias: `5h dd`

`5h toggleTimer` enables/disables the death timer. alias: `5h tt`

`5h toggleHUD` enables/disables the HUD. alias: `5h th`

`5h toggleArmorPane` enables/disables the HUD. alias: `5h tap`

`5h checkForUpdates` checks for updates to 5zig-HUD. alias: `5h cfu`

`5h save` saves any settings changed with commands so they persist upon next run of 5zig-HUD. alias: `5h cfu`

`5h toggleUpdater` enables/disables the update notification. alias: `5h tu`

`5h help` displays a message showing available commands and their purpose. alias: `5h h`

`5h setHUDX` sets the x coordinate of the HUD. This command takes 1 argument. alias: `5h shx`

`5h setHUDY` sets the y coordinate of the HUD. This command takes 1 argument. alias: `5h shy`

`5h setArmorX` sets the x coordinate of the armor pane. This command takes 1 argument. alias: `5h sax`

`5h setArmorY` sets the y coordinate of the armor pane. This command takes 1 argument. alias: `5h say`

`5h setArmorAlignment` sets the alignment of the armor pane. This command takes 1 argument. alias: `5h saa`

`5h setHUDAlignment` sets the alignment of the HUD. This command takes 1 argument. alias: `5h sha`

`5h setDeathTimerAlignment` sets the alignment of the death timer. This command takes 1 argument. alias: `5h sdta`

`5h reset` resets all settings to defaults. alias: `5h r`

`5h toggleUpdaterSave` internal command used by update notification disabler. Toggles updater enabled/disabled state and saves settings. alias: `5h tus`
### Aliases
Command aliases are a shorthand version of the command they run. Every alias is made up of the first letters of each word in the command, converted to lowercase.

Examples: 

The alias of `5h dump` is `5h d`.

The alias of `5h setDeathTimerAlignment` is `5h sdta`
### Arguments
Commands that take arguments take one integer argument that goes after the command.

Example:

In `5h setHUDX 100`, the argument is 100.
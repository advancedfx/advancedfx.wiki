This command is useful for scheduling commands to be executed at a specific (game) time.

Other option is [Valve's demoui PlayCommands](https://developer.valvesoftware.com/wiki/Demo_Recording_Tools#Demo_editor), which has a nice GUI.

**Table of Contents**
* [Built-in command help](#built-in-command-help--navigation)
* [Enable or disable this feature](#enable-or-disable-this-feature)
* [Example: Schedule a command](#example-schedule-a-command)
* [Example: Schedule multiple commands at once](#example-schedule-multiple-commands-at-once)
* [Save/load from local file](#save-as--load-from-xml-file)
* [Print information](#print-information)
* [Animated command curves](#animated-commands--command-curves)

## Built-in command help / navigation

The manual doesn't cover all the options available through the `mirv_cmd` command. Basically enter the `mirv_cmd` command to get help for the current (sub-)command. If the help displays a subcommand with <tt>[...]</tt> behind it, then you can enter everything in-front to get more help for that sub-command.

## Enable or disable this feature

By default it is enabled. If you want to disable it, enter this command: `mirv_cmd enabled 0`

## Example: Schedule a command

`mirv_cmd add "mirv_fov 60"`

Use the current demo time to schedule a [[FOV|Source:mirv_fov]] change to 60.

## Example: Schedule multiple commands at once

`mirv_cmd addAtTick 1337 "cl_draw_only_deathnotices 1; mirv_streams record start"`

On demo tick 1337, HLAE will set and use those commands, which will hide most of the HUD and start recording. However, since this is only an example, it's missing a few other neccessary commands to properly record footage.

## Save as / load from xml file

Save or load scheduled commands into a local file to be used later:
```
mirv_cmd save "test.xml"
mirv_cmd load "test.xml"
```

Files are stored relative to the game .exe folder.

## Print information

`mirv_cmd print`

Prints command(s) you have scheduled (based on tick and time) and whether the feature is enabled or not.

## Animated commands / command curves

Example (for CS:GO specifically):

```
// Example config for driving time with mirv_cmd curves:
mirv_cmd clear
mirv_cmd addCurves tick 1000 4000 - interp=cubic space=abs 1000 1 1300 2 1600 0.5 1900 2 2100 0.5 2500 2 2800 1 3100 2 3400 0.5 3700 2 4000 1 - interp=linear 0 0 1 100 -- "mirv_time drive {0}; echo {1}% finished: driving: {0}"
mirv_cmd addAtTick 4000 "mirv_time drive default"
```

The example adds two commands:

The first command is executed between tick 1000 and 4000 with two curves that can be used inside the command: The first curve referred to by `{0}` is set to be interpolated cubically (needs at least 4 key-value pairs) and the key times are given in absolute space, the second referred to by `{1}` is interpolated linearly (needs at least 2 key-value pairs) and the key times are given in default relative space.

The second command is set to be executed at (approximately) tick 4000 in order to restore the default mirv_time drive.

# See also

* [[Source:Commands]]
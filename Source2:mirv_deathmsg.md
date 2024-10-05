This command allows to filter death notifications, control the death notification display time and more.
 
**Table of Contents**
* [Supported Games](#supported-games)
* [Differences from CS:GO](#differences-from-csgo-version)
* [Command list reference](#currently-available-commands)
* **Examples**
  * [Disable red border (local player)](#disable-red-border-local-player)
  * [Change player colors](#change-player-colors)
  * [Change border and background](#change-border-and-background)
  * [List players](#list-players)
 
# Supported Games
 
Only Counter-Strike 2 is supported.
 
# Differences from CS:GO version
 
It works mostly the same as CS:GO one, [see reference here.](https://github.com/advancedfx/advancedfx/wiki/Source:mirv_deathmsg)
 
Key differences:
- deprecated commands were not ported (see list of available ones below)
- `show numbers` was not ported due to CS2 has the feature already: `cl_deathnotices_show_numbers`
- added `clear` feature
- added `colors` feature
- added `mirv_deathmsg help players` subcommand
 
# Currently available commands
```
mirv_deathmsg clear - Clears all deathnotices.
mirv_deathmsg filter [...] - Filter death messages.
mirv_deathmsg lifetime [...] - Controls lifetime of death messages.
mirv_deathmsg lifetimeMod [...] - Controls lifetime modifier of death messages for the "local" player.
mirv_deathmsg localPlayer [...] - Controls what is considered "local" player (and thus highlighted in death notices).
mirv_deathmsg debug [...] - Enable / Disable debug spew upon death messages.
mirv_deathmsg colors [...] - Controls colors of death messages.
mirv_deathmsg help [...] - Print help.
```
Enter command in console without arguments to see more information.
 
# Colors
`mirv_deathmsg colors` allows colors of certain death message elements to be changed. 
```
mirv_deathmsg colors ct <option> - Control CT color.
mirv_deathmsg colors t <option> - Control T color.
mirv_deathmsg colors border <option> - Control border color of local player.
mirv_deathmsg colors background <option> - Control background color.
mirv_deathmsg colors backgroundLocal <option> - Control background color of local player.
```
Where `<option>` it expects a color in one of following formats:
- `default` - use default game color for given element
- `<0-255> <0-255> <0-255> <0-255>` - color in RGBA format, e.g. `255 0 0 255` is solid red color
- `<color>` - one of default provided colors, e.g. `red`
 
Available default colors:
 
`red`, `green`, `blue`, `yellow`, `cyan`, `magenta`, `white`, `black`, `90black`, `75black`, `50black`, `25black`, `10black`, `transparent`
 
# Examples

## Disable red border (local player)
There are two ways to achieve this (either should work).
1) Using filters
```
mirv_deathmsg filter add attackerIsLocal=0 victimIsLocal=0
```
2) Using global setting (provide non existing id).
```
mirv_deathmsg localplayer -1
```
 
## Change player colors
```
mirv_deathmsg colors ct white
mirv_deathmsg colors t red
```
It will make CT color and T color in death messages white and red respectively.
 
## Change border and background
 
```
mirv_deathmsg colors border 255 255 0 255
mirv_deathmsg colors backgroundLocal 0 0 0 192
```
It will make border of "local" player yellow and background of "local" player 75% black
 
## List players
Use `mirv_deathmsg help players` to print table of available players and their ids.
 
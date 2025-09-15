This command allows for granular control of what should glow and what shouldn't. 

## Supported Games

Only Counter-Strike 2 is supported.

## Currently available commands
```
mirv_glow projectiles [...] - Control glow per projectiles.
mirv_glow players [...] - Control glow per player.
```
Enter commands in console without arguments to see more information.

## Examples

1) Disable glow and trails for smokes.
```
mirv_glow projectiles smokes T 0
mirv_glow projectiles smokes CT 0
```

2) Disable glow for specific player
```
mirv_glow players set x76561198106931330 0
```
Tip: You can get a list of player IDs by entering `mirv_glow players help`

# See also
* [Source2:mirv_colors](https://github.com/advancedfx/advancedfx/wiki/Source2%3Amirv_colors)
This command allows for granular control of what should glow and what shouldn't. 

## Supported Games

Only Counter-Strike 2 is supported.

## Currently available commands
```
mirv_glow projectiles [...] - Control glow per projectiles.
mirv_glow players [...] - Control glow per player.
mirv_glow entities [...] - Control glow per entity.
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

3) Force glow for specific entity
```
mirv_glow entities set 3471718 1
```
This command takes handle as id, you can get it from `mirv_listentities`<br>
Also this could lead into bugged behavior by game e.g. wrong glow color. To resolve this just rewind to the beginning of the round and let it play, so it takes correct color as events happen to given entity.

# See also

* [Source2:mirv_listentities](https://github.com/advancedfx/advancedfx/wiki/Source2%3Amirv_listentities)
* [Source2:mirv_colors](https://github.com/advancedfx/advancedfx/wiki/Source2%3Amirv_colors)
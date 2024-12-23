This command allows to set colors of certain game elements.

## HLAE version pre-release

Requires the HLAE 2.178.0 pre-release or newer.

## Supported Games

Only Counter-Strike 2 is supported.

## Currently available commands
```
mirv_colors glow [...] - Control glow colors.
mirv_colors trails [...] - Control grenade trails colors.
mirv_colors smokes [...] - Control smokes colors.
mirv_colors teamid [...] - Control team id overhead colors.
```
Enter command in console without arguments to see more information.

Colors can be set in following way:
```
mirv_colors glow ct <option>
```
Where `<option>` it expects color in one of following formats:
- `default` - use default game color for given element
- `<0-255> <0-255> <0-255> <0-255>` - color in RGBA format e.g. `255 0 0 255` is solid red color. **Note: smokes only support RGB colors e.g.** `255 0 0`
- `<color>` - one of default provided colors e.g. `red`

Available default colors:
`red`, `green`, `blue`, `yellow`, `cyan`, `magenta`, `white`, `black`

Deathnotices colors can be set with `mirv_deathmsg colors`. [[See reference.\|Source2:mirv_deathmsg#colors]]

It's also possible to set width of grenade trails with `mirv_colors trails width`

## Example
```
mirv_colors glow ct blue
mirv_colors glow t red
mirv_colors trails ct blue
mirv_colors trails t red
mirv_colors smokes ct blue
mirv_colors smokes t red
mirv_colors teamid ct blue
mirv_colors teamid t red
mirv_deathmsg colors ct blue
mirv_deathmsg colors t red
```
It will make CT and T colors blue and red respectively in multiple places.

## About updating colors

The game doesn't update these values instantly: Glow updates when switching spectate mode or when changing spectated player. Same applies to teamid_overhead, but it can also be updated by switching `sv_teamid_overhead` off/on. Trails color applies only on it's creation, same for smokes.
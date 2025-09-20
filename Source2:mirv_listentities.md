This command is for listing the entities known to the engine when the command is executed.

## Supported Games

Only Counter-Strike 2 is supported.

## Usage

When entered the command prints a list of known entities in following format:
```
entryIndex / handle / debugName / className / clientClassName / [ x , y , z , rX , rY , rZ ]
```

Output of this command can be customized with following options:

- `isPlayer=1` - Print only player entities (controllers and pawns). Unless you need handles it's better to use `mirv_deathmsg help players`
- `sort=distance` - Sort entities by distance relative to current position, from closest to most distant.
- `limit=<i>` - Limit number of printed entries.

These options can be combined. Also `mirv_listentities help` will print this help information.

## Examples
1. Default print (no options):
```
mirv_listentities
```

2. Sort by distance to current position and limit number of entries:
```
mirv_listentities sort=distance limit=10
```

3. Print only player related entities e.g. if you need handles for those, otherwise `mirv_deathmsg help players` might be more useful.
```
mirv_listentities isPlayer=1
```
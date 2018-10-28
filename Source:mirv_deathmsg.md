This command allows to filter death notifications and to control the death notification display time.

# Supported games

Only Counter-Strike: Global Offensive is supported!

# Examples

# How to block everything but a specific player:

1) `mirv_listentities isPlayer=1` // note down the XUID (replace <XUID> bellow with it)
2) `mirv_deathmsg filter clear`
3) `mirv_deathmsg filter add attackerMatch=!x<XUID> victimMatch=!x<XUID> block=1 lastRule=1`



## Block everything except specific multiple players:
```
mirv_deathmsg filter clear
mirv_deathmsg filter add block=1
// Repeat these two for every player <XUID> you want to see:
mirv_deathmsg filter add attackerMatch=x<XUID> block=0
mirv_deathmsg filter add victimMatch=x<XUID> block=0
```

## Block everything except specific multiple players + highlight (red-border):
```
mirv_deathmsg filter clear
mirv_deathmsg filter add block=1
// Repeat these two for every player <XUID> you want to see:
mirv_deathmsg filter add attackerMatch=x<XUID> attackerIsLocal=1 block=0 
mirv_deathmsg filter add victimMatch=x<XUID> victimIsLocal=1 block=0
```

## Highlight (red-border) only specific multiple players, without blocking
```
mirv_deathmsg localPlayer default
mirv_deathmsg filter clear
mirv_deathmsg filter add attackerIsLocal=0 victimIsLocal=0
// Repeat these two for every player <XUID> you want to highlight:
mirv_deathmsg filter add attackerMatch=x<XUID> attackerIsLocal=1
mirv_deathmsg filter add victimMatch=x<XUID> victimIsLocal=1
```

# This page needs to be updated

Additional info can be found in this Twitter thread: https://twitter.com/dtugend/status/1016163031347232768
In this Twitter thread too: https://twitter.com/dtugend/status/1018367109036945408

Some info can be found in the [HLAE 2.51.0 (2018-07-07T12:44Z) changelog here](https://github.com/advancedfx/advancedfx/releases/tag/v2.51.0).

# Script by Chet Jong

This script toggles on/off to limit the death notices to the currently spectated player.

```
alias "localplayer" "localplayer_on"
alias "localplayer_on" "mirv_deathmsg filter add attackerMatch=!xTrace block=1 lastRule=1;alias localplayer localplayer_off;echo KILLFEED: ONLY LOCAL PLAYER"
alias "localplayer_off" "mirv_deathmsg filter clear;alias localplayer localplayer_on;echo KILLFEED: DEFAULT"

unbind h
bind "h" "localplayer" 
```

# More options

There are more options for the mirv_deathmsg command and it's subcommands, just enter the command / subcommand without parameters to get a help printed in console.

# See also

* [[Source:Commands]]

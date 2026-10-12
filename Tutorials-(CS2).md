**Table of Contents**

* **Basic Counter-Strike 2 Tutorials**
  * [Launch CS2 with HLAE](#launch-cs2-with-hlae)
  * [Hide the end match screen](#hide-the-end-match-screen)
  * [Hide the bomb planted alert](#hide-the-bomb-planted-alert)
  * [Remove the flashbang effect](#remove-the-flashbang-effect)
  * [Remove smoke effects](#remove-smoke-effects)
  * [Mute specific sounds (radio examples)](#Mute-specific-sounds)
* **Advanced CS2 Tutorials**
  * [Change the skybox](#change-the-skybox)
  * [How to use ReShade with HLAE in CS2](#how-to-use-reshade-with-hlae-in-cs2)

## Launch CS2 with HLAE

See the [AfxHookSource2](https://github.com/advancedfx/advancedfx/wiki/AfxHookSource2#launching-counter-strike-2) page.

If you are using an older HLAE version that doesn't have the dedicated CS2 launcher, you need to use the custom loader method instead.

## Hide the end match screen

`mirv_endofmatch 0` with HLAE version 2.181.1 or newer. Default is `1` which shows the end screen.

## Hide the bomb planted alert

`mirv_panorama panelstyle panelClassName=CSGOHudHintText opacity=0` with HLAE version 2.187.6 or newer.

See [[Source2:mirv_panorama]] for more information. 

## Remove the flashbang effect

`mirv_noflash 1` with HLAE version 2.176.0 or newer. Set to `0` to show the effect again.

## Remove smoke effects

`sc_setclassflags SmokeVolumeObject 8`<br>
`sc_setclassflags SmokeVolumeObject 0` // to bring it back

## Mute specific sounds

`mirv_cvar_unhide_all` is required to unlock the following commands.

**Mute end round radio**:
```
snd_remove_soundevent Announcer.CTWin.CS2_Classic
snd_remove_soundevent Announcer.TWin.CS2_Classic
snd_remove_soundevent Event.CTWin
snd_remove_soundevent Event.TERWin
```

**Mute bomb planted**/**defused radio**:
```
snd_remove_soundevent Event.BombDefused
snd_remove_soundevent Event.BombDefused_Legacy1
snd_remove_soundevent Event.BombDefused_Legacy2
snd_remove_soundevent Event.BombDefused_Legacy3
snd_remove_soundevent Event.BombPlanted
snd_remove_soundevent Announcer.BombDefused.CS2_Classic
snd_remove_soundevent Announcer.BombPlanted.CS2_Classic
```

To get a list of all sounds: `snd_list_soundevents` // This command will spam the console with around 20 000 sounds, which are too many to reveal properly in the console. One way to read them all would be to add the `-condebug` launch option to HLAE, which will export everything from the console into a `console.log` file that gets saved to the `...\Counter-Strike Global Offensive\game\csgo` sub-folder.

Unfortunately there is no known way to use wildcards with this feature.

## Change the skybox

Video tutorial: https://www.youtube.com/watch?v=72enNR9rosc

See [[Source2:mirv_sky]] for a text version.

## How to use ReShade with HLAE in CS2

https://github.com/advancedfx/ReShade_advancedfx/wiki

# See also

* [[FAQ]]
* [[Source2:Commands]]
* [[Tutorials]] (Old page that has CS:GO and HLAE tutorials)
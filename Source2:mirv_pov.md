Turns a CSTV demo into a fake POV demo for the chosen player index or steamid.<br>
<sub>Requires HLAE 2.194.0 or newer.</sub>

# Usage

```
mirv_pov -1 | userid (0..63) | x<SteamID64>
```

Enter id of the player you want to have the POV of **before loading the demo**. To find the index number or steamid, load the demo and enter `mirv_deathmsg help players`. <br>Use `-1` to disable the feature.

# Example

You might want to combine it with other commands as follows:
```
mirv_pov x76561198106931330; // set player before loading the demo
voice_modenable 1; // to remove "voice disabled" panel
cl_show_observer_crosshair 2; // to show spectated player's crosshair
```

Optionally, if demo contains players voices and you want them to be included, do the following:

1) Use `mirv_script_load "mirv_script_voice.js"`
2) Then `mirv_script_voice all|ct|t` e.g. if your spectated player starts on CT then do `mirv_script_voice ct` <br> 
_It's only required to do it once per demo. It does set userids to `tv_listen_voice_indices` and `tv_listen_voice_indices_h` cvars to enable their voices._
3) `mirv_fix voiceUi 1` to display voice indicators in UI of players that are currently speaking
4) Also make sure that `snd_voipvolume` is set to value higher than `0` e.g. `1` (sets voices volume)

# See also

* [[Source:mirv_pov]] (for CS:GO)
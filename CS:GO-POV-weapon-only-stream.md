## New Method

Requires HLAE 2.90.1 or newer.

```
// viewmodel only stream:
// Last change: 2022-03-19T14:21Z
mirv_streams add baseFx viewModel
mirv_streams edit viewModel actionFilter clear
// uncomment to hide stickers // mirv_streams edit viewModel actionFilter addEx "shader=WeaponDecal_dx9" "action=noDraw"
// uncomment to hide stattrack // mirv_streams edit viewModel actionFilter addEx "name=models/weapons/stattrack/\*" "action=noDraw"
// uncomment to hide name tags // mirv_streams edit viewModel actionFilter addEx "name=models/weapons/uid/\*" "action=noDraw"
// uncomment to make visible while flashed // mirv_streams edit viewModel actionFilter add "effects/flashbang" noDraw; mirv_streams edit viewModel actionFilter add "effects/flashbang_white" noDraw
// uncomment to make visible in smoke // mirv_streams edit viewModel smokeOverlayAlphaFactor 0
mirv_streams edit viewModel actionFilter addEx "className=predicted_viewmodel" "action=draw"
mirv_streams edit viewModel actionFilter addEx "name=vgui_\*" "action=draw"
mirv_streams edit viewModel actionFilter addEx "name=dev/glow_\*" "action=noDraw"
mirv_streams edit viewModel actionFilter addEx "name=dev/halo_\*" "action=noDraw"
mirv_streams edit viewModel actionFilter addEx "name=particle/\*" "action=noDraw"
mirv_streams edit viewModel actionFilter addEx "name=engine/\*" "action=draw"
mirv_streams edit viewModel actionFilter addEx "name=dev/\*" "action=draw"
mirv_streams edit viewModel actionFilter addEx "textureGroup=SkyBox textures" "action=mask"
mirv_streams edit viewModel actionFilter addEx "action=noDraw"
mirv_streams edit viewModel drawHud 0
mirv_streams preview viewModel
```

## Old method

If you don't need the map fog (most official maps don't have fog), you can use the fogui to work around that problem, add these to your config.

Add this to your config **if you don't need stickers anyway**:

```
// These settings need to be executed after the demo is loaded, since some can change with demo:
fog_enable 0
fog_color "0 255 0"
fog_start 1
fog_end 1
fog_override 1
fog_hdrcolorscale 1
fog_maxdensity 1 // if models are semi-transparent, try setting this to 2 or higher
mirv_streams add matteEntity myMatte
mirv_streams edit myMatte attachCommands "fog_enable 1"
mirv_streams edit myMatte detachCommands "fog_enable 0"
mirv_streams edit myMatte stickerAction noDraw
```

**If you need stickers**, then the only option is to make another stream in order to mask the matteEntity stream with it, **then use this instead**:

```
// These settings need to be executed after the demo is loaded, since some can change with demo:
fog_enable 0
fog_color "0 255 0"
fog_start 1
fog_end 1
fog_override 1
fog_hdrcolorscale 1
fog_maxdensity 1 // if models are semi-transparent, try setting this to 2 or higher
mirv_streams add matteEntity myMatte
mirv_streams add matteEntity vmMask
mirv_streams edit vmMask attachCommands "fog_enable 1"
mirv_streams edit vmMask detachCommands "fog_enable 0"
mirv_streams edit vmMask stickerAction noDraw
```
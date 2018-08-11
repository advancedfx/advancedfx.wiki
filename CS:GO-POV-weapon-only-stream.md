This is actually a weakness of the current way mirv_streams is implemented.

If you don't need the map fog (most official maps don't have fog), you can use the fogui to work around that problem, add these to your config.

Add this to your config **if you don't need stickery anyway**:

```
// This settings need to be one after the demo is loaded, since some can change with demo:
fog_enable 0
fog_color "0 255 0"
fog_start 1
fog_end 1
fog_override 1
fog_hdrcolorscale 1
fog_maxdensity 1
mirv_streams add matteEntity myMatte
mirv_streams edit myMatte attachCommands "fog_enable 1"
mirv_streams edit myMatte detachCommands "fog_enable 0"
mirv_streams edit myMatte stickerAction noDraw
```

**If you need stickers**, then the only option is to make another stream in order to mask the matteEntity stream with it, **then use this instead**:

```
// This settings need to be one after the demo is loaded, since some can change with demo:
fog_enable 0
fog_color "0 255 0"
fog_start 1
fog_end 1
fog_override 1
fog_hdrcolorscale 1
fog_maxdensity 1
mirv_streams add matteEntity myMatte
mirv_streams add matteEntity vmMask
mirv_streams edit vmMask attachCommands "fog_enable 1"
mirv_streams edit vmMask detachCommands "fog_enable 0"
mirv_streams edit vmMask stickerAction noDraw
```
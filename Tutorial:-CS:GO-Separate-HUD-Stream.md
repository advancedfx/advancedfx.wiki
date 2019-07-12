How to separate the HUD from game footage and composite it again.

## Video Tutorial

### Adobe After Effects:
* ENG: https://youtu.be/mnlIlwUURPg
* RU: https://youtu.be/wd4Ofgt2B5o

### Sony Vegas:  
* ENG: https://youtu.be/fpySV41IvY8
* RU: https://youtu.be/09WXbbr9hbA

## Separate scope / death notifications (Scaleform UI)

**Does not work with current CS:GO version / Panorama UI anymore!**

It is possible to have streams that either have the scope or the death notifications, example:

Try this:
```
mirv_cvar_unhide_all // required, since r_drawsacleform is hidden
mat_queue_mode 0 // required, since won't work with multi threading
cl_draw_only_deathnotices 1

// streamNoUI = everything but death notifications
mirv_streams add basefx streamNoUI 
mirv_streams edit streamNoUI drawHud 1
mirv_streams edit streamNoUI attachcommands "r_drawscaleform 0"
mirv_streams edit streamNoUI detachcommands "r_drawscaleform 1"

// streamNoScope = everything but scope
mirv_streams add basefx streamNoScope
mirv_streams edit streamNoScope drawHud 1
mirv_streams edit streamNoScope attachcommands "mirv_vpanel hide HudZoom"
mirv_streams edit streamNoScope detachcommands "mirv_vpanel show HudZoom"
```

These techniques can be combined with HUD Separation (see above).
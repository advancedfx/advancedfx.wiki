How to separate the HUD from game footage and composite it again.

## Video Tutorials

### Adobe After Effects:
* ENG: https://youtu.be/mnlIlwUURPg
* RU: https://youtu.be/wd4Ofgt2B5o

### Sony Vegas:  
* ENG: https://youtu.be/fpySV41IvY8
* RU: https://youtu.be/09WXbbr9hbA

### Seperate HUD Config:

```
mirv_streams add normal main  
mirv_streams add baseFX hudBlack  
mirv_streams add baseFX hudWhite  

mirv_streams edit main drawHud 0  
mirv_streams edit hudBlack drawHud 1  
mirv_streams edit hudWhite drawHud 1  

mirv_streams edit hudBlack clientEffectTexturesAction noDraw  
mirv_streams edit hudBlack worldTexturesAction noDraw  
mirv_streams edit hudBlack skyboxTexturesAction black  
mirv_streams edit hudBlack staticPropTexturesAction noDraw  
mirv_streams edit hudBlack cableAction noDraw  
mirv_streams edit hudBlack playerModelsAction noDraw  
mirv_streams edit hudBlack weaponModelsAction noDraw  
mirv_streams edit hudBlack statTrakAction noDraw  
mirv_streams edit hudBlack shellModelsAction noDraw  
mirv_streams edit hudBlack otherModelsAction noDraw  
mirv_streams edit hudBlack decalTexturesAction noDraw  
mirv_streams edit hudBlack effectsAction noDraw  
mirv_streams edit hudBlack shellParticleAction noDraw  
mirv_streams edit hudBlack otherParticleAction noDraw  
mirv_streams edit hudBlack stickerAction noDraw  
mirv_streams edit hudBlack errorMaterialAction noDraw  
mirv_streams edit hudBlack otherAction noDraw  

mirv_streams edit hudWhite clientEffectTexturesAction noDraw  
mirv_streams edit hudWhite worldTexturesAction noDraw  
mirv_streams edit hudWhite skyboxTexturesAction white  
mirv_streams edit hudWhite staticPropTexturesAction noDraw  
mirv_streams edit hudWhite cableAction noDraw  
mirv_streams edit hudWhite playerModelsAction noDraw  
mirv_streams edit hudWhite weaponModelsAction noDraw  
mirv_streams edit hudWhite statTrakAction noDraw  
mirv_streams edit hudWhite shellModelsAction noDraw  
mirv_streams edit hudWhite otherModelsAction noDraw  
mirv_streams edit hudWhite decalTexturesAction noDraw  
mirv_streams edit hudWhite effectsAction noDraw  
mirv_streams edit hudWhite shellParticleAction noDraw  
mirv_streams edit hudWhite otherParticleAction noDraw  
mirv_streams edit hudWhite stickerAction noDraw  
mirv_streams edit hudWhite errorMaterialAction noDraw  
mirv_streams edit hudWhite otherAction noDraw  
```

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
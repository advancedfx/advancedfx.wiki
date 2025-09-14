This command allows some sky manipulation. **This command will be featured in upcoming HLAE release.**

## Supported Games
Only Counter-Strike 2 is supported.

## Currently available commands
```
mirv_sky color <iR> <iG> <iB> <iA> | default - Set color override. RGBA format, values from 0 to 255.
mirv_sky material <sRelativePathToFile> | default - Set skybox material.
mirv_sky clouds color <iR> <iG> <iB> | default - Set color override. RGB format, values from 0 to 255.
mirv_sky clouds draw 0|1 - Enable (1) / disable (0) drawing of clouds.
```

## How to find materials 
For `mirv_sky material` command you would have to provide relative path to appropriate .vmat_c file.

Using [Source2Viewer](https://github.com/ValveResourceFormat/ValveResourceFormat) open pak01_dir.vpk in game/csgo folder and find some in materials/skybox of vpk file. Then right click and press "Copy file path in package". You should get something like this `materials/skybox/cs_italy_s2_skybox_2.vmat_c`. Then in game do `mirv_sky material "materials/skybox/cs_italy_s2_skybox_2.vmat_c"`

## How to make custom material

You can create your custom material using CS2 Workshop Tools. First would need to create addon, then in addon's folder create `materials` folder and drop your HDRI environment map texture there. You can find you addon folder at `content\csgo_addons\YOUR_ADDON_NAME`. For texture you can use any image with 2:1 aspect ratio.

In workshop tools open material editor and create new material using sky shader. Save material to the same folder as your texture. Then you can select your texture in material and save again. Workshop tools should automatically compile it. You can find compiled files in `game\csgo_addons\YOUR_ADDON_NAME\materials`.

In `HLAE_FOLDER\resources\AfxHookSource2` create `cs2` folder and then `materials` folder. So you would have `HLAE_FOLDER\resources\AfxHookSource2\cs2\materials`. Copy there compiled files here and then in game you can reference them like this `mirv_sky "materials/my_cool_material.vmat_c"`
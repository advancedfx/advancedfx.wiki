Information on how to set up and access the screen recording feature. The previous stream system from CS:GO is also available in a more primitive form, see [multiple streams](#multiple-streams).

* [Supported games](#supported-games)
  * [Enable screen recording](#enable-screen-recording)
  * [Set the FPS](#set-the-fps)
  * [Set the file path](#set-the-file-path-optional)
  * [Create a recording preset](#Create-a-recording-preset-optional)
  * [Recording preset to use](#recording-preset-to-use-optional)
  * [Record sound](#record-sound-optional)
  * [Start and stop recording](#start-and-stop-recording-respectively)
* [Multiple streams](#multiple-streams)
  * [Example: recording a depth and before Panorama UI captured normal stream](#example-recording-a-depth-and-before-panorama-ui-captured-normal-stream)
  * [Settings for OpenEXR depth (23-bit)](#settings-for-openexr-depth)
  * [10-bit precision depth](#10-bit-precision-depth)
  * [Separate HUD on alpha](#separate-hud-on-alpha)
  * [Separate HUD (white/black method)](#separate-hud-whiteblack-method)
  * [Depth based matte](#depth-based-matte)
  * [Advanced depth based matte with median filter](#advanced-depth-based-matte-with-median-filter-to-filter-out-speckles)
  * [Alpha matte streams](#alpha-matte-stream-examples)
  * [Restoring old streams behavior](#restoring-old-streams-behavior)
* [Editing streams](#editing-streams)

# Supported games

Counter-Strike 2 is the only Source 2 game that is supported. For Source (1) engine games, see [[Source:mirv_streams|Source:mirv_streams]].

## Enable screen recording
* `mirv_streams record screen enabled 1`

**Note**: Disabled (0) by default. This command is **not** required to record through the [stream system](#multiple-streams).

## Set the FPS
* `mirv_streams record fps 300`

Choose how many FPS that you want to record as. If using a sampler, this will be the input FPS.

## Set the file path (Optional)
* `mirv_streams record name "C:\example\path"`

**Note**: The default setting exports to `...Counter-Strike Global Offensive\game\bin\win64`.

## Create a recording preset (Optional)
_[!] Make sure FFmpeg is installed properly if you want to use that; using the HLAE installer gives you an option to install it along HLAE, or if you are using the .zip version then you need to follow the instructions found in the ffmpeg sub-folder in the HLAE folder. You have installed/extracted it correctly if ffmpeg.exe exists in the ffmpeg\bin folder._

* **FFmpeg**: `mirv_streams settings add ffmpeg FFmpegPresetName "enter codec/ffmpeg parameters here"`

The FFmpeg parameters are too complicated to go through as the possibilities are nearly endless.<br>
[See this example config](https://github.com/Purple-CSGO/CS2-Config-Presets/blob/en/ffmpeg.cfg) with a few of those possibilities.

* **Sampler**: `mirv_streams settings add sampler SamplerPresetName`

After creating a sampler, enter `mirv_streams settings edit SamplerPresetName` to get a list of options.<br>
For example, the FPS setting will set the export FPS, while the [record fps](#set-the-fps) will be used as input FPS.

When combining FFmpeg and a sampler, use the FFmpeg preset name in the sampler settings, like this:<br>
`mirv_streams settings edit SamplerPresetName settings FFmpegPresetName`<br>
Then use the sampler preset name as the recording preset (see below).

## Recording preset to use (Optional)
* `mirv_streams settings edit afxDefault settings presetName` // globally apply a pre-existing preset or one that you made

* `mirv_streams edit streamName settings presetName` // apply a preset per stream, see [multiple streams](#multiple-streams)

**Note**: The default preset (afxDefault with afxClassic settings) exports an uncompressed (tga) image sequence, so you can skip this step if you want that.

Other available (built-in) FFmpeg example presets can be found [on the reference page](https://github.com/advancedfx/advancedfx/wiki/HLAE-recording-path-reference#included-ffmpeg-presets).

**Note**: Some programs may have trouble handling specific file formats, codecs and/or ffmpeg parameters.

## Record sound (Optional)
`mirv_streams record startMovieWav 1`

**Note**: Enabled (1) by default. HLAE records the audio through the startmovie function.

## Start and stop recording respectively
Once you have [applied](#set-the-fps) the [neccessary](#enable-screen-recording) settings, you can start (and stop) recording:

`mirv_streams record start` / `mirv_streams record end`

_[!] If the console is getting spammed with `AFXERROR: Failed writing image ...` then it's likely related to FFmpeg. Either FFmpeg has [not been installed or extracted](#create-a-recording-preset-optional) properly, or wrong/broken FFmpeg settings are being used. Above those errors there will usually be a more specific error._

# Multiple streams

This feature is separate from the screen recording feature seen above, but streams can be used in combination with it, although it's not mandatory. A "normal" stream should in practice behave and look similar to a screen-recorded output. Unlike screen recording, this stream system can record multiple streams (layers) at the same time.

The previous section still applies here, so it is recommended to read through it for more information on how to set up the FPS, output folder, FFmpeg, how to start recording and so on.

### Example: recording a depth and before Panorama UI captured normal stream

```
mirv_streams add depth d
mirv_streams add normal n
mirv_streams edit n capture beforeUi
mirv_streams settings edit afxDefault settings afxFfmpegYuv420p // afxDefault affects all streams, but changing a specific stream's settings will ignore the afxDefault so you can record in multiple different outputs, see the next command below
mirv_streams edit d settings afxFfmpegRaw // optional example command; this will output the depth layer to an uncompressed .avi
...
mirv_streams record fps 300; demo_resume; mirv_streams record start
...
mirv_streams record end; demo_pause
```

### Settings for OpenEXR depth:

(Up to 23-bit precision)

```
mirv_streams add depth exr
mirv_streams edit exr depthMode linear // alternatively use pyramidalLinear for not using spherical correction
mirv_streams edit exr depthVal 0
mirv_streams edit exr depthValMax 0 // when both depthVal and depthValMax are 0, HLAE uses the game live used values as the absolute output value, alternatively use e.g. 7 for depthVal and 4200 for depthValMax
mirv_streams edit exr depthChannels gray
mirv_streams edit exr captureType depthF
mirv_streams edit exr settings afxClassic
```


### 10-bit precision depth:

Requires HLAE 2.188.0 or newer.

```
// This one requires FFmpeg 8 or newer. We use Prores4444 codec for example.
// Hint: adjust both "4096" values to your wanted maximum depth value.

mirv_streams settings add ffmpegEx ffDepth "";
mirv_streams settings edit ffDepth options "{QUOTE}{FFMPEG_PATH}{QUOTE} -f rawvideo -pixel_format {PIXEL_FORMAT} -loglevel repeat+level+warning -framerate {FRAMERATE} -video_size {WIDTH}x{HEIGHT} -i pipe:0";
mirv_streams settings edit ffDepth options+ " -filter_complex {QUOTE}[0:v]setsar=sar=1/1,geq=lum_expr='p(X,Y)/4096'[out]{QUOTE}";
mirv_streams settings edit ffDepth options+ " -c:v prores_ks -profile:v 4 -pix_fmt yuv444p10le -map {QUOTE}[out]{QUOTE} {QUOTE}{AFX_STREAM_PATH}\\video.mov{QUOTE}";

mirv_streams add normal depth;
mirv_streams edit depth capture beforeUi;
mirv_streams edit depth captureType depthF;
mirv_streams edit depth depthChannels gray;
mirv_streams edit depth depthMode pyramidalLinear;
mirv_streams edit depth depthVal 0;
mirv_streams edit depth depthValMax 4096;
mirv_streams edit depth settings ffDepth;
```

### Separate HUD on alpha
```
mirv_streams add normal n;
mirv_streams edit n capture beforeUi;

mirv_streams add normal hud;
mirv_streams edit hud captureType rgba;
mirv_streams edit hud clearBeforeUI 0.5 0.5 0.5 0;

// Using ffmpeg with codec that supports alpha channel
mirv_streams settings add ffmpeg prores4444alpha "-c:v prores_ks -profile:v 4 -pix_fmt yuva444p10le {QUOTE}{AFX_STREAM_PATH}\\video.mov{QUOTE}";
mirv_streams settings edit afxDefault settings prores4444alpha;
```
**Note:** this method is not perfect and has some flaws, the perfect hud separation could be achieved in next example.

### Separate HUD (white/black method)
Since HLAE 2.188.0 it's possible to do the same hud compositing [using this tutorial](https://github.com/advancedfx/advancedfx/wiki/Tutorial%3A-CS%3AGO-Separate-HUD-Stream).<br>
Note that in CS2 hud can be disabled using stream settings:
```
mirv_streams add normal n;
mirv_streams edit n capture beforeUi;
```

Example for recording:
```
mirv_streams add normal normal;
mirv_streams add hudBlack hudBlack;
mirv_streams add hudWhite hudWhite;

mirv_streams edit normal settings afxFfmpegProres;
mirv_streams edit hudBlack settings afxFfmpegProres;
mirv_streams edit hudWhite settings afxFfmpegProres;
```

### Depth-based matte

Requires HLAE 2.188.0 or newer.
```
mirv_cvar_unhide_all;

mirv_streams add normal n;
mirv_streams edit n capture beforeUi;

mirv_streams add depth d;

mirv_streams add depth dNoEnts;
mirv_streams edit dNoEnts beforeCommands clear;
mirv_streams edit dNoEnts beforeCommands add sc_setclassflags SkinnedObject 8;
mirv_streams edit dNoEnts afterCommands clear;
mirv_streams edit dNoEnts afterCommands add sc_setclassflags SkinnedObject 0;
```

### Advanced depth-based matte with median filter to filter out speckles

Requires HLAE 2.188.0 or newer.
```
// This one requires FFmpeg 8 or newer. We use Prores4444 codec for example.

mirv_streams settings add ffmpeg Prores4444 "-c:v prores_ks -profile:v 4 -pix_fmt yuv444p10le {QUOTE}{AFX_STREAM_PATH}\\video.mov{QUOTE}";

mirv_streams settings add ffmpegEx ffInterMaskEx "";
mirv_streams settings edit ffInterMaskEx options "{QUOTE}{FFMPEG_PATH}{QUOTE} -f rawvideo -pixel_format {PIXEL_FORMAT} -loglevel repeat+level+warning -framerate {FRAMERATE} -video_size {WIDTH}x{HEIGHT} -i pipe:0";
mirv_streams settings edit ffInterMaskEx options+ " -filter_complex {QUOTE}[0:v]setsar=sar=1/1,geq=lum_expr='p(X,Y)/4096'[s];[s]select=n=2:e='mod(n,2)+1'[s0][s1];[s0]setpts=(PTS/2-STARTPTS/2)[s0s];[s1]setpts=(PTS/2-STARTPTS/2)[s1s];[s0s][s1s]blend=all_expr='clip(abs(A-B)*2048,0,1)',median[out]{QUOTE}";
mirv_streams settings edit ffInterMaskEx options+ " -c:v prores_ks -profile:v 4 -pix_fmt yuv444p10le -map {QUOTE}[out]{QUOTE} -fps_mode passthrough {QUOTE}{AFX_STREAM_PATH}\\video.mov{QUOTE}";

mirv_streams settings add interleave myInter myInter2;
mirv_streams settings edit myInter settings ffInterMaskEx;

mirv_streams add normal normal;
mirv_streams edit normal capture beforeUi;
mirv_streams edit normal settings Prores4444;

mirv_streams add normal depth;
mirv_streams edit depth capture beforeUi;
mirv_streams edit depth captureType depthF;
mirv_streams edit depth depthChannels gray;
mirv_streams edit depth depthMode pyramidalLinear;
mirv_streams edit depth depthVal 0;
mirv_streams edit depth depthValMax 4096;
mirv_streams edit depth settings myInter;

mirv_streams add normal depthNoEnts;
mirv_streams edit depthNoEnts capture beforeUi;
mirv_streams edit depthNoEnts captureType depthF;
mirv_streams edit depthNoEnts depthChannels gray;
mirv_streams edit depthNoEnts depthMode pyramidalLinear;
mirv_streams edit depthNoEnts depthVal 0;
mirv_streams edit depthNoEnts depthValMax 4096;
mirv_streams edit depthNoEnts beforeCommands clear;
mirv_streams edit depthNoEnts beforeCommands add sc_setclassflags SkinnedObject 8;
mirv_streams edit depthNoEnts afterCommands clear;
mirv_streams edit depthNoEnts afterCommands add sc_setclassflags SkinnedObject 0;
mirv_streams edit depthNoEnts settings myInter2;
```

### Alpha matte stream examples

Requires HLAE 2.192.2 or newer and FFmpeg
```
mirv_streams add world world;
mirv_streams add weaponsMatte weapons;
mirv_streams add playersMatte players;
mirv_streams add viewModelMatte viewModel;
mirv_streams add particlesBlack particlesBlack;
mirv_streams add particlesWhite particlesWhite;

mirv_streams edit world settings afxFfmpegProres;
mirv_streams edit weapons settings afxFfmpegProresAlpha;
mirv_streams edit players settings afxFfmpegProresAlpha;
mirv_streams edit viewModel settings afxFfmpegProresAlpha;
mirv_streams edit particlesBlack settings afxFfmpegProres;
mirv_streams edit particlesWhite settings afxFfmpegProres;
```
#### Compositing the streams

This should be composed in the video editor as follows from bottom layer left to top layer right:<br/>
`aSolidBlackLayerHere | (world | players | weapons | viewmodel) * (particlesWhite - particlesBlack) + particlesBlack`<br/>
`|` = normal compositing (straight alpha-blending if any)<br/>
`+` = Add<br/>
`-` = Subtract<br/>
`*` = Multiply<br/>

See video tutorial demonstrating it: https://youtu.be/MueAj5j4XtU

Notes:
- `weaponsMatte`/`playersMatte`/`viewModelMatte` are normal streams with predefined settings and they could be edited with `mirv_streams edit`
- **Question**: _Why do some zOnly things flicker between black and transparent with custom settings, based on e.g. distance?_<br/>
**Answer**: _This depends on the drawing order of things and is not really a bug, the background might be really black there (drawn early) or transparent (drawn after world)._ 

### Restoring Old Streams Behavior

CS2 update (1.41.8.3) was a breaking change for HLAE and in the hurry the streams behavior changed in the version [HLAE 2.192.4 (2026-09-24T11:58Z)](https://github.com/advancedfx/advancedfx/releases/tag/v2.192.4) that addressed it.

Here's how to restore streams behavior close to the previous version [HLAE 2.192.3 (2026-09-23T14:38Z)](https://github.com/advancedfx/advancedfx/releases/tag/v2.192.3):

### Old-style normal stream

mirv_streams add normal oldNormal;
mirv_streams edit oldNormal capture beforePresent;
mirv_streams edit oldNormal actionFilter clear;
mirv_streams edit oldNormal actionFilter addEx "viewName=CSGOHud" scope=pass action=noDraw;
mirv_streams edit oldNormal actionFilter addEx "viewName=PanoramaEngineConsole" scope=pass action=noDraw;

### Old-style hud stream

mirv_streams add normal oldHud;
mirv_streams edit oldHud clearBeforeUi 0.5 0.5 0.5 0;
mirv_streams edit oldHud scopeAction noDraw;
mirv_streams edit oldHud overlaysAction noDraw;
mirv_streams edit oldHud actionFilter clear;
mirv_streams edit oldHud actionFilter addEx "viewPass=CSGOCrosshair" scope=pass action=noDraw;

# Editing streams

Streams can be edited in a similiar fashion as in AfxHookSource (CS:GO), but are somewhat limited: there are fewer actions and they are limited to `draw`, `noDraw` and `zOnly`.

To see available actions, add a stream, e.g. `mirv_streams add normal normal` and then enter `mirv_streams edit normal`.<br>
Most actions are available since HLAE 2.192.2 and `scopeAction` since HLAE 2.193.0.

Since HLAE 2.193.0 there is `mirv_streams edit <stream> actionFilter` similar to CS:GO, but only with `draw`, `noDraw` and `zOnly` actions. Also the `mirv_streams picker` sub-command is slightly different from CS:GO, it doesn't need adding a stream to function. See examples below on how to use them. 

While editing you can preview stream with `mirv_streams preview` e.g. `mirv_streams preview normal`.<br>
Disable preview with `mirv_streams preview ""`.

## Example, hide stattrack and nametags

```
mirv_streams add normal normal;
mirv_streams edit normal actionFilter addEx "modelName=\*/stattrak/\*" action=noDraw;
mirv_streams edit normal actionFilter addEx "modelName=\*/nametag/\*" action=noDraw;
```

## How to use picker

Start by picking either entity or material e.g. `mirv_streams picker ent 1`. If the entity is now invisible enter `mirv_streams picker ent 0`, then if it became visible enter `mirv_streams picker ent 1` and so on until you see an `Entity determined!` message. 

Don't forget to stop the picker with `mirv_streams picker stop`.

When an entity is determined you will see a message like this:
```
---- Materials: ----
"name=characters/models/ctm_sas/materials/ctm_sas_body.vmat" (visible)
"name=characters/models/ctm_sas/materials/ctm_sas_bodylegs.vmat" (visible)
"name=characters/models/ctm_sas/materials/ctm_sas_head_gasmask.vmat" (visible)
"name=characters/models/ctm_sas/materials/ctm_sas_lenses.vmat" (visible)
---- Entities: ----
handle=18481389 parentHandle=? rootHandle=18481389 "className=c_cs_player_for_precache" "modelName=agents/models/ctm_sas/ctm_sas.vmdl" (visible)
---- END ----
==== Entity determined! ====
```

This information can be used with `actionFilter` to hide some entities. For example, to hide the player and all entities related to it:<br> `mirv_streams edit normal actionFilter addEx rootHandle=18481389 action=noDraw`

**Notes**: 
- In the example we used `rootHandle` instead of `handle` because otherwise in that case only the player model would be hidden and gloves/weapons would still be visible.
- In CS2, handles are not guaranteed to be stable and might be assigned differently each time, e.g. for gloves. In these cases match either by `parentHandle` or `rootHandle`, also you can combine these and also match with `className` and `modelName`.

# See also

* [[FAQ]]
* [[Source2:Commands]]
* [[Tutorials-(CS2)]]
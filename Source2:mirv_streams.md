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

# Supported games

Counter-Strike 2 is the only Source 2 game that is supported. For Source (1) engine games, see [[Source:mirv_streams|Source:mirv_streams]].

## Enable screen recording
`mirv_streams record screen enabled 1`

**Note**: Disabled (0) by default.

## Set the FPS
`mirv_streams record fps 300`

Choose how many FPS that you want to record as. If using a sampler, this will be the input FPS.

## Set the file path (Optional)
`mirv_streams record name "C:\example\path"`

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
`mirv_streams record screen settings presetName` // apply a pre-existing preset or one that you made

**Note**: The default preset exports an uncompressed (tga) image sequence, so you can skip this step if you want that.

Other available (built-in) example presets (these cannot be modified):
* `afxClassic` // tga image sequence
* `afxFfmpeg` // average quality, low file size .mp4
* `afxFfmpegHuffyuv` // lossless, higher file size .avi (requires Huffyuv to be installed)
* `afxFfmpegLosslessBest` // lossless, high file size .mp4
* `afxFfmpegLosslessFast` // lossless, higher file size .mp4
* `afxFfmpegRaw` // raw (uncompressed) .avi
* `afxFfmpegYuv420p` // low quality, low file size .mp4
* `afxSampler30` // basic sampler that exports to 30 FPS

**Note**: Some programs may have trouble handling specific file formats, codecs and/or ffmpeg parameters.

## Record sound (Optional)
`mirv_streams record startMovieWav 1`

**Note**: Enabled by default. HLAE records the audio through the startmovie function.

## Start and stop recording respectively
Once you have [applied](#set-the-fps) the [neccessary](#enable-screen-recording) settings, you can start (and stop) recording:

`mirv_streams record start` / `mirv_streams record end`

_[!] If the console is getting spammed with `AFXERROR: Failed writing image ...` then it's likely related to FFmpeg. Either FFmpeg has [not been installed or extracted](#create-a-recording-preset-optional) properly, or wrong/broken FFmpeg settings are being used. Above those errors there will usually be a more specific error._

# Multiple streams

This section is separate from the screen recording feature seen above, but streams can be used in combination with it, although it's not mandatory. A "normal" stream should in practice behave and look similar to a screen-recorded output. Unlike screen recording, this stream system can record multiple streams (layers) at the same time.

### Example: recording a depth and before Panorama UI captured normal stream

```
mirv_streams add depth d
mirv_streams add normal n
mirv_streams edit n capture beforeUi
mirv_streams settings edit afxDefault settings afxFfmpegYuv420p // afxDefault affects all streams, but changing a specific stream's settings will ignore the afxDefault so you can record in multiple different outputs
...
host_framerate 300; demo_resume; mirv_streams record start
...
mirv_streams record end; demo_pause; host_framerate 0
```

### Settings for OpenEXR depth:

```
mirv_streams add depth exr
mirv_streams edit exr depthMode linear // alternatively use pyramidalLinear for not using spherical correction
mirv_streams edit exr depthVal 0
mirv_streams edit exr depthValMax 0 // when both depthVal and depthValMax are 0, HLAE uses the game live used values as the absolute output value, alternatively use e.g. 7 for depthVal and 4200 for depthValMax
mirv_streams edit exr depthChannels gray
mirv_streams edit exr captureType depthF
mirv_streams edit exr settings afxClassic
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
Since HLAE 2.187.7 it's possible to do the same hud compositing [using this tutorial](https://github.com/advancedfx/advancedfx/wiki/Tutorial%3A-CS%3AGO-Separate-HUD-Stream).
Note that in CS2 hud can be disabled using stream settings:
```
mirv_streams add normal n;
mirv_streams edit n capture beforeUi;
```

### Depth based matte (since HLAE 2.187.7)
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
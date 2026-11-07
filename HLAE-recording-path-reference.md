Since HLAE 2.193.0 there is a lot more customizability with regards to output files.

* [Variables](#variables)
* [Customizable commands and their default values](#customizable-commands-and-their-default-values)
* [FFmpeg variables](#ffmpeg-variables)
* [Included FFmpeg presets](#included-ffmpeg-presets)
* [Default output files layout](#default-output-files-layout)
  * [AfxHookGoldSrc](#afxhookgoldsrc)
  * [AfxHookSource](#afxhooksource-1)
  * [AfxHookSource2](#afxhooksource2)
* [Examples](#examples)
  * [Custom layout for AfxHookSource & AfxHookSource2](#custom-layout-for-afxhooksource--afxhooksource2)
  * [Custom layout with mirv-script for AfxHookSource2](#custom-layout-with-mirv-script-for-afxhooksource2)

## Variables

`{RECORD_PATH}` - full path of mirv_streams record name.<br>
`{TAKE}` - mirv_streams record take.<br>
`{TAKE_NUMBER}` - numeric, default width 4 (can be customized e.g. `{TAKE_NUMBER:2}` for width of 2).<br>
`{TICK}` - numeric, game tick at start of recording (can be customized e.g. `{TICK:6}` for width of 6).<br>
`{TIME}` - game client time at start of recording.<br>

**Streams only**:<br>
`{STREAM_NAME}` - name of the stream.<br>
`{STREAM_PATH}` - output folder of the stream.<br>

**Classic image sequence only**:<br>
`{SEQUENCE_NR}` - numeric, image number, default width 5 (can be customized e.g. `{SEQUENCE_NR:6}` for width of 6). <br>
`{EXT}` - image file extension (without dot).<br>

**Other**:<br>
`{SETTING_NAME}` - name of the child setting (multi settings only).<br>
`{ENTITY_INDEX}` - numeric, entity index for per entity outputs.<br>

**Notes**:
- Literal braces: use `{{` and `}}` for `{` and `}` accordingly.
- AfxHookGoldSrc doesn't use templates, only `{AFX_OUTPUT_FILE}` and `{AFX_STREAM_PATH}` can be used with ffmpeg options.

## Customizable commands and their default values

### AfxHookSource & AfxHookSource2:

`mirv_streams record name <name>` - Record name, its full path is `{RECORD_PATH}`<br>
Default: untitled_rec<br>

`mirv_streams record take <name>` - Take name, used for `{TAKE}`<br>
Default: take<br>

`mirv_streams record screen name <name`> - Name used for `{STREAM_NAME}` of the screen recording<br>
Default: screen<br>

`mirv_streams record cam path default|<pathTemplate>` - Camera motion data output file<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\cam_main.cam"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record campath path default|<pathTemplate>` - Campath output file<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\campath.xml"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record startMovieWavPath default|<pathTemplate>` - WAV audio output file<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\audio.wav"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams settings edit afxClassic path default|<pathTemplate>` - Output path of the images<br>
Default: `"{STREAM_PATH}\{SEQUENCE_NR}.{EXT}"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`, `{STREAM_NAME}`, `{STREAM_PATH}`, `{SEQUENCE_NR} (required)`, `{EXT}`<br>

`mirv_streams settings edit <ffmpegSetting> path default|<pathTemplate>` - Output file, used for `{AFX_OUTPUT_FILE}`<br>
Default (e.g. for afxFfmpegProres): `"{STREAM_PATH}\video.mov"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`, `{STREAM_NAME}`, `{STREAM_PATH}`<br>

`mirv_streams settings edit <multiSetting> path default|<pathTemplate>`<br>
Default: `"{STREAM_PATH}\{SETTING_NAME}"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`, `{STREAM_NAME}`, `{STREAM_PATH}`, `{SETTING_NAME}`<br>

### AfxHookSource

`mirv_streams record agr path default|<pathTemplate>` - AGR output file<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\afxGameRecord.agr"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record bvh cam path default|<pathTemplate>` - Main camera BVH output file<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\cam_main.bvh"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record bvh ent path default|<pathTemplate>` - Entity BVH output file (32-bit CS:GO/CS:CO only)<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\cam_ent_{ENTITY_INDEX}.bvh"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`, `{ENTITY_INDEX} (required)`<br>

`mirv_streams record voices path default|<pathTemplate>` - Voice WAV audio output file for each entity (32-bit CS:GO/CS:CO only)<br>
Default: `"{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\entity_{ENTITY_INDEX}.wav"`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`, `{ENTITY_INDEX} (required)`<br>

## FFmpeg variables

`mirv_settings add ffmpeg <name> <options>`

Variables:
* `{QUOTE}` - for `"`
* `{AFX_OUTPUT_FILE}` - output file path
* `{AFX_STREAM_PATH}` - folder of `{AFX_OUTPUT_FILE}`

Example:

`mirv_streams settings add ffmpeg exampleProres4444 "-c:v prores_ks -profile:v 4 -pix_fmt yuv444p10le {QUOTE}{AFX_OUTPUT_FILE}{QUOTE}"`

Then edit path if needed (e.g. to correct file extension):<br>
`mirv_settings edit exampleProres4444 path "{STREAM_PATH}\video.mov"`

Default path is: `"{STREAM_PATH}\video.mp4"`

---

`mirv_settings add ffmpegEx <name> <options>`

Variables are the same as above and additionally:
* `{FFMPEG_PATH}`
* `{PIXEL_FORMAT}`
* `{FRAMERATE}`
* `{WIDTH}`
* `{HEIGHT}`

Example:
```
mirv_streams settings add ffmpegEx exampleProres4444 "{QUOTE}{FFMPEG_PATH}{QUOTE} -f rawvideo -pixel_format {PIXEL_FORMAT} -loglevel repeat+level+warning -framerate {FRAMERATE} -video_size {WIDTH}x{HEIGHT} -i pipe:0 -vf setsar=sar=1/1 -c:v prores_ks -profile:v 4 -pix_fmt yuv444p10le {QUOTE}{AFX_OUTPUT_FILE}{QUOTE}";
mirv_streams settings edit exampleProres4444 path "{STREAM_PATH}\video.mov";
```

## Included FFmpeg presets

HLAE provides the following presets:
```
afxFfmpeg                - H.264 (slow, CRF 22), lossy, pixel format chosen by FFmpeg, .mp4
afxFfmpegYuv420p         - H.264 (slow, CRF 22), lossy, yuv420p, .mp4
afxFfmpegLosslessFast    - H.264 RGB (ultrafast, CRF 0), lossless, faster encoding but larger files, .mp4
afxFfmpegLosslessBest    - H.264 RGB (veryslow, CRF 0), lossless, slower encoding but smaller files, .mp4
afxFfmpegRaw             - Uncompressed/raw video, the highest possible quality and file size, .avi
afxFfmpegHuffyuv         - HuffYUV, lossless, .avi
afxFfmpegProres422Proxy  - ProRes 422 Proxy 10-bit, .mov
afxFfmpegProres422LT     - ProRes 422 LT 10-bit, .mov
afxFfmpegProres422       - ProRes 422 10-bit, .mov
afxFfmpegProres422HQ     - ProRes 422 HQ 10-bit, .mov
afxFfmpegProres4444      - ProRes 4444 10-bit without alpha, .mov
afxFfmpegProres4444Alpha - ProRes 4444 10-bit with alpha, .mov
afxFfmpegProres          - Non spec compliant fast ProRes 4444 10-bit without alpha, .mov
afxFfmpegProresAlpha     - Non spec compliant fast ProRes 4444 10-bit with alpha, .mov
```
For general video editing work we recommend using prores options, as they have the least decoding lag in video editors. We recommend `afxFfmpegProres` and `afxFfmpegProresAlpha` presets, but note that they are non-spec compliant in terms of bitrate, they use fixed ffmpeg quality scale. In our tests they encode much faster than normal `prores_ks` encoder and produce files smaller than `prores` encoder.

More exact details about these presets can be found here:<br>
https://github.com/advancedfx/advancedfx/blob/main/shared/RecordingSettings.cpp


## Default output files layout

### [[AfxHookGoldSrc]]
```
untitled_rec\
└── take0000\
    ├── campath.xml               // only if the campath is saved at record start
    ├── motion.bvh                // mirv_camexport_mode other than 0 or 2
    ├── motion_left.bvh           // mirv_camexport_mode 2 or higher
    ├── motion_right.bvh          // mirv_camexport_mode 2 or higher
    ├── sound.wav                 // mirv_movie_export_sound
    ├── sound_extra.wav           // mirv_movie_export_sound with extra sound
    ├── all\                      // each stream has 00000.bmp, 00001.bmp... or video.mp4
    ├── world\
    ├── entity\
    ├── depthall\
    ├── depthworld\
    ├── hudcolor\
    ├── hudalpha\
    └── debug\
```

### [[AfxHookSource]]
```
untitled_rec\                                   // mirv_streams record name
└── take0000\                                   // {TAKE}{TAKE_NUMBER} / mirv_streams record take
    ├── afxGameRecord.agr                       // mirv_streams record agr path 
    ├── audio.wav                               // mirv_streams record startMovieWav path
    ├── campath.xml                             // mirv_streams record campath path
    ├── cam_ent_<entityIndex>.bvh               // mirv_streams record bvh ent path (32-bit CS:GO/CS:CO only)
    ├── cam_main.bvh                            // mirv_streams record bvh cam path
    ├── cam_main.cam                            // mirv_streams record cam path
    ├── entity_<entityIndex>.wav                // mirv_streams record voices path (32-bit CS:GO/CS:CO only)
    ├── 00000.tga, 00001.tga... or screen.mov   // screen recording / mirv_streams record screen name
    ├── <streamName>\                           // one folder per stream
    │   └── 00000.tga, 00001.tga... or video.mov
    └── <multiStream>\                          // stream using a multi setting
        ├── afxClassic\                         // <childSettingName>
        │   └── 00000.tga, 00001.tga...
        └── afxFfmpeg\                          // <childSettingName>
            └── video.mp4
```

### [[AfxHookSource2]]
```
untitled_rec\                                   // mirv_streams record name
└── take0000\                                   // {TAKE}{TAKE_NUMBER} / mirv_streams record take
    ├── audio.wav                               // mirv_streams record startMovieWav path
    ├── campath.xml                             // mirv_streams record campath path
    ├── cam_main.cam                            // mirv_streams record cam path
    ├── 00000.tga, 00001.tga... or screen.mov   // screen recording / mirv_streams record screen name
    ├── <streamName>\                           // one folder per stream
    │   └── 00000.tga, 00001.tga... or video.mov
    └── <multiStream>\                          // stream using a multi setting
        ├── afxClassic\                         // <childSettingName>
        │   └── 00000.tga, 00001.tga...
        └── afxFfmpeg\                          // <childSettingName>
            └── video.mp4
```

## Examples

### Custom layout for AfxHookSource & AfxHookSource2
```
mirv_streams record name "D:\recordings";
mirv_streams settings edit afxFfmpegProres path "{RECORD_PATH}\{TAKE}{TAKE_NUMBER}_{STREAM_NAME}.mov";

mirv_streams record startMovieWavPath "{RECORD_PATH}\{TAKE}{TAKE_NUMBER}.wav";
mirv_streams record campath path "{RECORD_PATH}\{TAKE}{TAKE_NUMBER}.xml";
mirv_streams record campath enabled 1;
mirv_streams record cam path "{RECORD_PATH}\{TAKE}{TAKE_NUMBER}.cam"
mirv_streams record cam enabled 1;

mirv_streams add normal normal;
mirv_streams add depth depth;
mirv_streams edit normal settings afxFfmpegProres;
mirv_streams edit depth settings afxFfmpegProres;
```

Results in following layout:
```
D:\recordings\
├── take0000_normal.mov
├── take0000_depth.mov
├── take0000.wav
├── take0000.xml
└── take0000.cam
```

### Custom layout with mirv-script for AfxHookSource2

HLAE 2.193.0 ships a mirv-script `"mirv_script_record_name.js"` snippet that improves layout slightly.

Example:
```
mirv_streams add normal normal;
mirv_streams add depth depth;
mirv_streams edit normal settings afxFfmpegProres;
mirv_streams edit depth settings afxFfmpegProres;

mirv_streams record name "D:\recordings";
// These can be disabled if not needed
mirv_streams record cam enabled 1;
mirv_streams record campath enabled 1;

// Add ffmpeg presets with compatible file extension to be updated.
mirv_script_load "mirv_script_record_name.js";
mirv_script_record_name ffmpegPresets add afxFfmpegProres mov;
mirv_script_record_name enabled 1;
```

Results in following layout:
```
//
D:\recording\
└── demo-file-name\
    ├── pov_player1_012345_normal_00.mov   // pov/cam_tick_stream_takenumber.mov
    ├── pov_player1_012345_depth_00.mov    // or could be also 
    ├── pov_player1_012345_audio_00.wav    // cam_012345_normal_00.mov if no player is being spectated
    ├── pov_player1_012345_camera_00.cam
    └── pov_player1_012345_campath_00.xml
```

Notes: 

Because mirv-script api is limited, it cannot auto-detect ffmpeg settings/presets in use, so they needed to be added manually `mirv_script_record_name ffmpegPresets add` with appropriate file extension as in example above.

What script does is that on every tick it checks demo name, if player is being spectated and their name, then updates all added presets, wav path also campath path and .cam path with the data it got, and on recording it results in layout mentioned above.

# See also

* [[Source:mirv_streams]]
* [[Source2:mirv_streams]]
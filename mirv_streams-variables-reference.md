Since HLAE 2.193.0 there is a lot more possible to customize with regards to output files.

## Reference

`{RECORD_PATH}` - full path of mirv_streams record name.<br>
`{TAKE}` - mirv_streams record take.<br>
`{TAKE_NUMBER}` - numeric, default width 4 (can be customized e.g. `{TAKE_NUMBER:2}` for width of 2).<br>
`{TICK}` - numeric, game tick at start of recording.<br>
`{TIME}` - game client time at start of recording.<br>
Streams only:<br>
`{STREAM_NAME}` - name of the stream.<br>
`{STREAM_PATH}` - output folder of the stream.<br>
Classic image sequence only:<br>
`{SEQUENCE_NR}` - numeric, image number, default width 5 (can be customized e.g. `{SEQUENCE_NR:6}` for width of 6). <br>
`{EXT}` - image file extension (without dot).<br>
Other: <br>
`{SETTING_NAME}` - name of the child setting (multi settings only).<br>
`{ENTITY_INDEX}` - numeric, entity index for per entity outputs.<br>
`{AFX_OUTPUT_FILE}` - output file path for ffmpeg options.<br>
`{AFX_STREAM_PATH}` - folder of `{AFX_OUTPUT_FILE}` ffmpeg options.

Notes:

- Literal braces: use `{{` and `}}`
- AfxHookGoldSrc doesn't use templates, only `{AFX_OUTPUT_FILE}` and `{AFX_STREAM_PATH}` can be used with ffmpeg.

## Customizable commands and their default value

AfxHookSource, AfxHookSource2:

`mirv_streams record name <name>` - Record name, its full path is `{RECORD_PATH}`<br>
Default: untitled_rec<br>

`mirv_streams record take <name>` - Take name, used for `{TAKE}`<br>
Default: take<br>

`mirv_streams record screen name <name`> - Name used for `{STREAM_NAME}` of the screen recording<br>
Default: screen<br>

`mirv_streams record cam path default|"<pathTemplate>"` - Camera motion data output file<br>
Default: `{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\cam_main.cam`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record campath path default|"<pathTemplate>"` - Campath output file<br>
Default: `{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\campath.xml`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>

`mirv_streams record startMovieWavPath default|"<pathTemplate>"` - WAV audio output file<br>
Default: `{RECORD_PATH}\{TAKE}{TAKE_NUMBER}\audio.wav`<br>
Variables: `{RECORD_PATH}`, `{TAKE}`, `{TAKE_NUMBER}`, `{TICK}`, `{TIME}`<br>


## Examples
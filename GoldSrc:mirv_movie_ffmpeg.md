## Installing FFMPEG

_[zip version]_ See the readme.advancedfx.txt in the ffmpeg folder where HLAE was extracted.

_[Setup version]_ If you use the HLAE installer, that will allow you to install ffmpeg automatically.

# Usage

Disable/enable FFMPEG for a given group of streams:
```
mirv_movie_ffmpeg all|allColor|allMain|allWorld|allEntity|allDepth enabled 0|1
```

Gets or sets current enabled state on a given stream:
```
mirv_movie_ffmpeg main|mainRight|world|worldRight|entity|entityRight|depthMain|depthMainRight|depthWorld|depthWorldRight|hudColor|hudAlpha|debug enabled [0|1]
```

Set options for the given group of streams:
```
mirv_movie_ffmpeg all|allColor|allMain|allWorld|allEntity|allDepth options <sOptions>
```

Gets or sets options on the given stream:
```
mirv_movie_ffmpeg main|mainRight|world|worldRight|entity|entityRight|depthMain|depthMainRight|depthWorld|depthWorldRight|hudColor|hudAlpha|debug options <sOptions>
```

**In short**, if you'd want to simply record everything with FFmpeg:

`mirv_movie_ffmpeg all enabled 1`<br>
`mirv_movie_ffmpeg all options "-c:v rawvideo {QUOTE}{AFX_STREAM_PATH}\video.avi{QUOTE}"` // Example settings for uncompressed .avi, you can find more examples in [[this config|https://github.com/Purple-CSGO/CSGO-Config-Presets/blob/En-US/ffmpeg.cfg]].

Also see included (built-in) presets [on this page.](https://github.com/advancedfx/advancedfx/wiki/mirv_streams-recording-reference#included-ffmpeg-presets)

# See also

* [[GoldSrc:mirv_movie_filename]]
* [[GoldSrc:mirv_movie_fps]]
* [[GoldSrc:mirv_recordmovie_start]]
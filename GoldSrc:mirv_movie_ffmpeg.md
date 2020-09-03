### Installing FFMPEG

See the readme.advancedfx.txt in the ffmpeg folder where HLAE is located.

## Commands

`mirv_movie_ffmpeg all|allColor|allMain|allWorld|allEntity|allDepth enabled 0|1` // Disables/enables FFMPEG for the given group of streams.

`mirv_movie_ffmpeg main|mainRight|world|worldRight|entity|entityRight|depthMain|depthMainRight|depthWorld|depthWorldRight|hudColor|hudAlpha|debug enabled [0|1]` // Gets or sets current enabled state on the given stream.

`mirv_movie_ffmpeg all|allColor|allMain|allWorld|allEntity|allDepth options <sOptions>` // Sets <sOptions> for the given group of streams.

`mirv_movie_ffmpeg main|mainRight|world|worldRight|entity|entityRight|depthMain|depthMainRight|depthWorld|depthWorldRight|hudColor|hudAlpha|debug options <sOptions>` // Gets or sets options on the given stream.
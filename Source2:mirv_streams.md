## Enable the feature
`mirv_streams record screen enabled 1`

## Set the file path to record to (Optional)
`mirv_streams record name "C:\example\path"`

**Note**: The default setting exports to `...Counter-Strike Global Offensive\game\bin\win64`.

## Set the FPS
`mirv_streams record fps 300`

Choose how many FPS that you want to record as. If using a sampler, this will be the input FPS.

## Make a recording preset (Optional)
* FFmpeg: `mirv_streams settings add ffmpeg presetName "settings"`
* Sampler: `mirv_streams settings add sampler presetName2`

After making a sampler, enter `mirv_streams settings edit presetName2` to get a list of options.

## Recording preset to use (Optional)
`mirv_streams record screen settings presetName` // apply the preset that you made in the previous step

**Note**: The default preset exports an uncompressed (tga) image sequence, so you can skip this step if you want that.

Other available (built-in) presets (these cannot be edited):
* `afxClassic` // tga image sequence
* `afxFfmpeg`
* `afxFfmpegHuffyuv`
* `afxFfmpegLosslessBest`
* `afxFfmpegLosslessFast`
* `afxFfmpegRaw`
* `afxFfmpegYuv420p`
* `afxSampler30` // basic sampler that exports to 30 FPS

## Record sound (Optional)
`mirv_streams record startMovieWav 1`

**Note**: Enabled by default. HLAE records the audio through the startmovie function.

## Start and stop recording respectively
`mirv_streams record start` / `mirv_streams record end`
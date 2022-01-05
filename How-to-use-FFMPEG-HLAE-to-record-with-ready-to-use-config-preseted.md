This tutorial is based on a config file (ffmpeg.cfg) along with some presets written and tested by [Purple-CSGO](https://twitter.com/Purp1eCSGO).

Video tutorial: https://b23.tv/av56424646 [English subtitles available]

~Written tutorial: https://purp1e.top/hlaeffmpeg-en/ [[zh-CN](https://purp1e.top/hlae-ffmpeg/)]~ (*dead link*)

Download [ffmpeg.cfg](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg.cfg) [[zh-CN](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/ffmpeg.cfg)] or [ffmpeg420.cfg ](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg420.cfg)[[zh-CN](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/ffmpeg420.cfg)] (Added"-pix_fmt yuv420p" to avoid some errors)

## Brief Description

Step 1: Install ffmpeg to `hlae/ffmpeg/`. (With installer, it is automatically done)

Step 2: Download ffmpeg.cfg to your cfg folder.

Step 3: Open and check ffmpeg.cfg. Change the default record setting by modifying Line 30 if you want.

Step 4: Start csgo with hlae, exec your cfg and ffmpeg.cfg.

It only changes record settings, you can change anything else and start/stop your recording as per usual. If you want to change the record setting, simply execute the commands shown in the console.

![1565080764180](https://user-images.githubusercontent.com/47248616/62528250-1da8e780-b86f-11e9-8edb-4254cec9c40d.png)

For instance, default preset is `p3`. I want to record with smaller size. So type `p1` in console, and it's done.

## Which preset to use

- After testing all the presets, I highly **recommend** using **`p2`**, **`p3`** and **`p4`**.
- I **don't recommend** **`afxFfmpeg`** cause it's slow when recording.
- I can hardly tell the difference between **`p3`**, **`p4`**, **`p5`** and lossless tga files.
- If you are making an epic fragmovie, **just use `p5`**. HDDs and SSDs will both work well because it only takes 1/4 of the space compared to lossless .tga files.
- `afxClassic` switches settings back to output tga files.

## Solution to some problems

Having troubles playing back clips recorded by ffmpeg:

-  Your media player probably doesn't have the required codecs, use VLC, potplayer etc.

Video editing software doesn't recognize clips recorded by ffmpeg, or shows errors when importing:

- Use up-to-date versions. Premiere Pro < 2019 may have problems. Vegas 14 may have problems. It is probably caused by "yuv444" record setting, which gives more space for color correction.
- Install Codecs.
- Use [ffmpeg420.cfg](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg420.cfg) that record "yuv420p" clips that can be recognized by almost all software.
This tutorial is based on a ffmpeg.cfg along with some tested presets written by Purple-CSGO.

Video tutorial: https://b23.tv/av56424646 [English subtitle available]

Blog: https://purp1e.site/hlae/hlaeffmpeg-en.html [[zh-CN](https://purp1e.site/hlae/hlaeffmpeg.html)]

Download [ffmpeg.cfg](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg.cfg) [[zh-CN](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/ffmpeg.cfg)] or [ffmpeg420.cfg ](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg420.cfg)[[zh-CN](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/ffmpeg420.cfg)] (Added"-pix_fmt yuv420p" to avoid some errors)

## Brief Description

Step 1: Install ffmpeg to `hlae/ffmpeg/`. (With installer, it is automatically done)

Step 2: Download ffmpeg.cfg to your cfg folder.

Step 3: Open and check ffmpeg.cfg. Change default setting appears in Line 30 if you want to.

Step 4: Start csgo with hlae, exec your cfg and ffmpeg.cfg.

It only changes record settings. Do other things as usual. And it's done if you're satisfied with default preset. If not, use commands appear in console to change settings.

![1565080764180](https://user-images.githubusercontent.com/47248616/62528250-1da8e780-b86f-11e9-8edb-4254cec9c40d.png)

For instance, default preset is `p3`. I want to record with smaller size. So type `p1` in console, then it is done.

## Which preset to use

- After testing all the presets, I highly **recommend** using **`p2`**, **`p3`** and **`p4`**.
- I **don't recommend** **`afxFfmpeg`** cuz it's slow when recording.
- I can hardly tell the difference between **`p3`**, **`p4`**, **`p5`** and lossless tga files.
- If you are making an epic fragmovie, **just use `p5`**. HDDs and SSDs will clap for you cuz it takes only 1/4 space compared to lossless .tga files with ≈0 loss.
- `afxClassic` switches settings back to output tga files.

## Solution to some problems

Having troubles playing back clips recorded by ffmpeg:

- Use VLC, potplayer etc.

Video editing software doesn't recognize clips recorded by ffmpeg, or shows errors when importing:

- Use up-to-date versions. Premiere Pro < 2019 may have problems. Vegas 14 may have problems. It is probably caused by "yuv444" record setting, which gives more space for color correction.
- Install Codecs.
- Use [ffmpeg420.cfg](https://github.com/Purple-CSGO/Cfg-Preset-By-Purp1e/blob/v1.2/en/ffmpeg420.cfg) that record "yuv420p" clips that can be almost recognized by all softwares.
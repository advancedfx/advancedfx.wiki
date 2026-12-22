## `mirv_fix forceClInterpRatio 0|1`

By default (1), this forces `cl_interp_ratio 1` automatically after loading a demo, which can help to reduce player stuttering when recording.
<br>
<sub>Requires HLAE 2.192.2 or newer.</sub>

## `mirv_fix time [...]`

Fixes Panorama UI and Scene System (e.g. water shader) time when recording with [[mirv_streams|Source2:mirv_streams]].
Default is auto enabled when recording.
<br>
<sub>Requires HLAE 2.176.0 or newer.</sub>

## `mirv_fix animations 0|1*`

Enable (1) / disable (0) fix for smooth animations (Default: 0).
<br>
<sub>`*` This command has been removed as of HLAE [2.187.5](https://github.com/advancedfx/advancedfx/releases/tag/v2.187.5), since Valve [fixed third-person animation smoothness in demos](https://store.steampowered.com/news/app/730/view/578276333072678914).<br>Originally added in HLAE 2.185.0</sub>

## `mirv_fix demoClock 0|1`

Enabled by default (1), normalizes demo clock on pause/recording start, which results in a more consistent camera position between repeated takes.
<br>
<sub>Requires HLAE 2.194.0 or newer.</sub>

## `mirv_fix voiceUi 0|1`

Enable (1) / disable (0) fix to show talking players in HUD during demo playback. Disabled by default (0).<br> 
See usage example [here.](https://github.com/advancedfx/advancedfx/wiki/Source2%3Amirv_pov#example)
<br>
<sub>Requires HLAE 2.194.0 or newer.</sub>
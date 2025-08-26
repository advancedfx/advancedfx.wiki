This command can import and export camera motion data (.cam files) to be used from / by third-party software such as Blender, After Effects and Cinema 4D.

Plug-ins for these can be found here: https://github.com/advancedfx/advancedfx/blob/main/related-tools.md#hlae-camera-io

# Supported Games

All Source games supported by AfxHookSource.

# Exporting camera data

`mirv_camio export start <fileName>`

`mirv_camio export end` // to stop exporting

An alternative option to export is to use `mirv_streams record cam enabled 1` and it will start exporting once recording starts through `mirv_streams` in supported games, and stop exporting once recording ends. It will use the same file path as chosen with `mirv_streams record name`.

# Importing camera data

`mirv_camio import start <fileName>`

`mirv_camio import end` // to stop importing
# See also

* [[mirv_camexport|Source:mirv_camexport]]
* [[mirv_camimport|Source:mirv_camimport]]
* [[mirv_campath|Source:mirv_campath]]
* [[mirv_cfg|Source:mirv_cfg]] fovScaling
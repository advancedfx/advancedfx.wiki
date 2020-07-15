This command can import and export camera motion data (.cam files) to be used by third-party software such as Blender, After Effects etc.

# Supported Games

Most Source-based games.

# Exporting camera data

`mirv_camio export start <fileName> <fovScaling>` // fovScaling can be `none` or `alienSwarm` (CS:GO uses the latter.)

`mirv_camio export end` // to stop exporting

# Importing camera data

`mirv_camio import start <fileName>`

`mirv_camio import end` // recommended to type even after the imported camera data has ended

# See also

* [[Source:mirv_camexport]]
* [[Source:mirv_camimport]]
* [[Source:mirv_campath]]
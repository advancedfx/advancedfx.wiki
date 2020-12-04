# Half-Life 1 coordinate system

![Half-Life coordinate system graphic](https://user-images.githubusercontent.com/3610128/63039584-e87e4400-bec3-11e9-968b-448be9ce2f49.jpg)

The image above shows the internal left-handed Half-Life 1 coordinate system, which is equivalent to the Quake 1 coordinate system:

* **Red:** X-axis (forward / thumb)
* **Green:** Y-axis (left / second finger)
* **Blue:** Z-axis (up / first finger)
* **Cyan:** skybox planes, the text reflects the sky image orientation and order accordingly

The labels "pitch" and "yaw" reflect the engine definition and are _different from definitions in aviation_!

## Rotation direction

See [Right-hand grip rule](http://en.wikipedia.org/wiki/Right_hand_grip_rule).

## Rotation order

1. X-axis (Roll)
2. Y-axis (Pitch)
3. Z-axis (Yaw)

## Detailed information

* <tt>[Half-Life 1 SDK\multiplayer\pm_shared\pm_math.c](https://github.com/ValveSoftware/halflife/blob/master/pm_shared/pm_math.c)\AngleVectors</tt>
* <tt>[Quake 1 Source\QW\client\mathlib.c](https://github.com/id-Software/Quake/blob/master/QW/client/mathlib.c)\AngleVectors</tt>

# DemoEdit coordinates

![DemoEdit coordinates image](https://user-images.githubusercontent.com/3610128/63039590-eae09e00-bec3-11e9-9da9-619eea869fc5.jpg)

The position and angles are coded in the Half-Life order as shown in the image above (color codes and namings as in Half-Life coordinate system image in the previous section).

## Negative values

While you can enter negative values, and those will work correctly, the dialogue will display negative values as values greater or equal to 4096.0:

Let x be the value Valve's Campath dialog displays then:<br />
0.0 &lt;= x &lt; 4096.0 --&gt; real value = x<br />
4096.0 &lt;= x &lt; 8192.0 --&gt; real value = 8192-x<br />

Example:

The Dialog displays a value of 8101.75.

This value is greater than 4096, so we subtract 8192:
8101.75 - 8192 = -90.25

So the real value is -90.25.

## Precision

Btw Valve's DemoEdit precision of the stored values of the control points is as follows:

16 bit = 1 bit for sign + 12 bit before the point + 3 bit after the point

This means:<br />
Greatest possible value = +4095.875<br />
Smallest possible value = -4096.000 (?)<br />
Smallest non zero difference between two values = +/- 0.125

Of course, the interpolation between the values / control points is much smoother.

## Interpolation

The location / position is probably interpolated using quadratic (degree 2) polynomial splines.

The view angles are probably interpolated linearly.

# See also

* [[Coordinate systems]]

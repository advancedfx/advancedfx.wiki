**Table of Contents**

* **Basic Counter-Strike 2 Tutorials**
  * [Launch CS2 with HLAE](#launch-cs2-with-hlae)
  * [Hide the end match screen](#hide-the-end-match-screen-in-cs2)
  * [Remove the flashbang effect](#remove-the-flashbang-effect-in-cs2)
  * [Remove smoke effects](#remove-smoke-effects-in-cs2)
* **Advanced CS2 Tutorials**
  * [Change the skybox](#change-the-skybox-in-cs2)

## Launch CS2 with HLAE

See the [AfxHookSource2](https://github.com/advancedfx/advancedfx/wiki/AfxHookSource2#launching-counter-strike-2) page.

If you are using an older HLAE version that doesn't have the dedicated CS2 launcher, you need to use the custom loader method instead.

## Hide the end match screen in CS2

`mirv_endofmatch 0` // Default is `1` which shows the end screen.

## Remove the flashbang effect in CS2

`mirv_noflash 1` with HLAE version 2.176.0 or newer. Set to `0` to show the effect again.

## Remove smoke effects in CS2

`sc_setclassflags SmokeVolumeObject 8`<br>
`sc_setclassflags SmokeVolumeObject 0` // to bring it back

## Change the skybox in CS2

Video tutorial: https://www.youtube.com/watch?v=72enNR9rosc

See [[Source2:mirv_sky]] for a text version.

# See also

* [[FAQ]]
* [[Tutorials]] (Old page that has CS:GO and HLAE tutorials)
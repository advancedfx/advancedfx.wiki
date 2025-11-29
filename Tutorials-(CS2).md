**Table of Contents**

* **Counter-Strike 2 Tutorials**
  * [Launch CS2 with HLAE](#launch-cs2-with-hlae)
  * [Remove the flashbang effect](#remove-the-flashbang-effect-in-cs2)
  * [Remove smoke effects](#remove-smoke-effects-in-cs2)

## Launch CS2 with HLAE

See the [AfxHookSource2](https://github.com/advancedfx/advancedfx/wiki/AfxHookSource2#launching-counter-strike-2) page.

If you are using an older HLAE version that doesn't have the dedicated CS2 launcher, you need to use the custom loader method instead.

## Remove the flashbang effect in CS2

`mirv_noflash 1` with HLAE version 2.176.0 or newer. Set to `0` to show the effect again.

## Remove smoke effects in CS2

`sc_setclassflags SmokeVolumeObject 8`<br>
`sc_setclassflags SmokeVolumeObject 0` // to bring it back

# See also

* [[FAQ]]
* [[Tutorials]] (Old page that has CS:GO and HLAE tutorials)
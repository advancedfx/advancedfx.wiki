This is a list of things that are still missing from documentation:

## Commands

* [[mirv_camio|Source:mirv_camio]]
* [[mirv_pgl|Source:mirv_pgl]]
* [[mirv_vpanel|Source:mirv_vpanel]]
  - for old VGUI (Valve GUI) panels only (there's plenty of them, panorama runs inside one)
  - can show / hide a panel (be aware some panels are updated by code and reset next frame if you don't force with attach commands of a stream or s.th.
  - can run "commands" on a panel, which are usually used by the buttons of a panel, thus the example of DemoUI panel
* real fov option should be documented: https://github.com/advancedfx/advancedfx/commit/63541222f3d34cf1630358ae7fcd553becb413e2

## Changelogs

Newly added features, changes and examples from changelogs need to be added:

* https://github.com/advancedfx/advancedfx/releases/tag/v2.73.0
* https://github.com/advancedfx/advancedfx/releases/tag/v2.74.0
* https://github.com/advancedfx/advancedfx/releases/tag/v2.76.0.1
* https://github.com/advancedfx/advancedfx/releases/tag/v2.79.0
* https://github.com/advancedfx/advancedfx/releases/tag/v2.89.0 -> Tools ColorLookupTables instead of AfxRgbaLut, file for death notification colors in panoramaUI is hud.css, for over head: "The over head names are controlled by Panorama UI in styles\hud\hudreticle.css, (see .playerid--team-(c)t related CSS selectors there)"  , also add CSS for playerid__name: 
```
.playerid--team-t .playerid__name {
	color:#ff0000 !important;
	wash-color-fast: #ff0000 !important;
}

.playerid--team-ct .playerid__name {
	color:#0000ff !important;
	wash-color-fast: #0000ff !important;
}
```
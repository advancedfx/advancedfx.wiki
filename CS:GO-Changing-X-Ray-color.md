```
// This config shows how to map the x-ray glow colors using an blast.afxlut file (can be generated in Tools -> ColorLookupTables).
// The death notification colors and the overhead id colors need to be changed by customizing PanoramaUI / game files instead!

mirv_streams actions add glowColorMap blastGlow

mirv_streams actions edit blastGlow load "C:\Users\Dominik\Desktop\blast.afxlut" // update this path to yours.

mirv_streams add baseFx blast
mirv_streams edit blast forceBuildingCubeMaps 0
mirv_streams edit blast doBloomAndToneMapping 1
mirv_streams edit blast doDepthOfField 1
mirv_streams edit blast actionFilter clear // Just in case someone execs this cfg multiple times (We don't want the list to grow larger and larger!).
mirv_streams edit blast actionFilter add "__utilwireframe" blastGlow
mirv_streams edit blast actionFilter add "__utilwireframeignorez" blastGlow
mirv_streams edit blast actionFilter add "__utilvertexcolor" blastGlow
mirv_streams edit blast actionFilter add "__utilvertexcolorignorez" blastGlow
mirv_streams edit blast actionFilter add "dev/glow_color" blastGlow
mirv_streams preview blast

mirv_fix selectedPlayerGlow 0 // disable glowing of selected player.

glow_outline_width 3 // It's recommended to lower glow_outline_width from 6 to 3.
```

## Edit Panorama UI / other game files

- See [[How to change Panorama UI]].
- File for death notification colors in panoramaUI is hud.css
- The over head names are controlled by Panorama UI in styles\\hud\\hudreticle.css, (see .playerid--team-(c)t related CSS selectors there)" , also add CSS for playerid__name:
```
.playerid--team-t .playerid__name {
	color:#ffffff !important;
	wash-color-fast: #ffffff !important;
}

.playerid--team-ct .playerid__name {
	color:#ffffff !important;
	wash-color-fast: #ffffff !important;
}
```
- You also need to update `Panorama_HUD_playerid_overhead_ct*` / `Panorama_HUD_playerid_overhead_t*` in `C:\Program Files (x86)\Steam\steamapps\common\Counter-Strike Global Offensive\csgo\resource\csgo_english.txt` or the language that applies.
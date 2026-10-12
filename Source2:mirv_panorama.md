This command is for modifying some panorama related things.

## Supported Games

Only Counter-Strike 2 is supported.
Requires HLAE 2.187.6 or newer.

## Usage

```
mirv_panorama panelStyle [...] - Set style for specific panorama panel.
```

When using `mirv_panorama panelStyle` at least 2 arguments are required: `panelId` or `panelClassName` and property to set. Currently it only allows setting opacity style property for panorama panels. Enter command without arguments to see help. 

## Examples:

### Hide TrueView telemetry text
```
mirv_panorama panelStyle panelId=trueview_row opacity=0
```

### Hide bomb planted alert
```
mirv_panorama panelStyle panelClassName=CSGOHudHintText opacity=0
```

### Hide scoreboard
```
mirv_panorama panelStyle panelId=Scoreboard opacity=0
```

### Hide end of match stats
```
mirv_panorama panelStyle panelId=EndOfMatch opacity=0
```

## Notes
- The scope is limited to panels defined in `panorama/layout/hud/hud.xml` and their children.
- Currently when matching panels by class name, the property is applied to all instances.
- When reloading a demo, the commands have to be re-applied.

This command is for modifying some panorama related things.

**Table of Contents**
* [Supported Games](#supported-games)
* [Command list reference](#command-list-reference)
* [Examples](#examples)
* [Notes](#notes)

## Supported Games

Only Counter-Strike 2 is supported.
Requires HLAE 2.187.6 or newer.

## Command list reference

**Since HLAE 2.194.0 this command was greatly improved, see below.**<br> 
Before that it only allowed setting `opacity` property and match panel only by `panelId` or `panelClassName`.

Available commands:
| Command | Description |
| --- | --- |
| `mirv_panorama` | Print available subcommands. |
| `mirv_panorama panelStyle <option> <option>...` | Set or reset styles for specific Panorama panels. |
| `mirv_panorama help` | Print available help subcommands. |
| `mirv_panorama help styles` | List available Panorama CSS properties. |
| `mirv_panorama help styles <property>` | Print the description of a specific CSS property. |
| `mirv_panorama help scopes` | List available window scopes. |
| `mirv_panorama help children <option>...` | Print children of matching panels. |

Available options:
| Option | Description |
| --- | --- |
| `scope=<str>` | Root window to search in. Default is `CSGOHud`. Use `all` to search all windows. See `mirv_panorama help scopes` for more. |
| `panelId=<str>` | Match panels by ID. |
| `panelClassName=<str>` | Match panels by client class name. |
| `panelCssClass=<str>` | Match panels by CSS class. |
| `panelCssClass=<str1>,<str2>,...` | Match panels containing all specified CSS classes. |
| `parentId=<str>` | Search within parent panels matching the specified ID. |
| `parentClassName=<str>` | Search within parent panels matching the specified client class name. |
| `parentCssClass=<str>` | Search within parent panels matching the specified CSS class. |
| `parentCssClass=<str1>,<str2>,...` | Search within parent panels containing all specified CSS classes. |
| `<property>=<value>` | Set any supported Panorama CSS property. Use the same values as in CSS files. |
| `reset` | Remove all styles set from code. |
| `reset=<property>` | Remove a specific style set from code. |
| `reset=<property1>,<property2>,...` | Remove multiple specified styles set from code. |

## Examples:

### Hide TrueView telemetry text
```
mirv_panorama panelStyle panelId=trueview_row opacity=0
```

### Hide "bomb planted" and others alerts
```
mirv_panorama panelStyle panelClassName=CSGOHudHintText opacity=0;
mirv_panorama panelStyle panelId=HudAlerts opacity=0;
```

### Hide scoreboard
```
mirv_panorama panelStyle panelId=Scoreboard opacity=0
```

### Hide PGL Singapore Major 2026 banner
```
mirv_panorama panelStyle scope=CSGOCustomHuds panelId=CustomHud opacity=0
```

### Apply gradient to demoui
```
mirv_panorama panelStyle parentId=HudDemoController panelId=Contents "background-color=gradient(linear, 0% 0%, 100% 100%, from(rgba(0, 50, 100, 0.5)), to(rgba(0, 10, 30, 1)))"
```

## Notes
- When matching panels by class name, the changes are applied to all instances.
- When reloading a demo, the commands have to be re-applied.
- Enclose the entire `property=value` argument in double quotes if the value contains spaces e.g. `"border=2px solid red"`
- Panel IDs and client class names, css classes are case-sensitive.
- Multiple filters can be combined.
- Multiple properties can be set in a single command.
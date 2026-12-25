**Table of Contents**
* [About](#about)
* [Features](#features)
* [Command list](#commands)
* [Tutorials](#tutorials)
* [Launching CS2](#launching-counter-strike-2)
* [Command line descriptions](#command-line-descriptions)
* [Old HLAE versions for specific CS2 versions](#old-HLAE-versions-for-specific-CS2-versions)

# About

One of the hooks for HLAE is AfxHookSource2, which is a small hook for Counter-Strike 2.

# Features

* [[Record game footage of any quality (without frame drops)|Source2:mirv_streams]]
* [Apply and record ReShade effects](https://github.com/advancedfx/ReShade_advancedfx)
* [[Create smooth camera paths|Source2:mirv_campath]]
* [[Move the camera freely when a demo is paused|Source:mirv_input]]
* [[Block specific deathnotices (and more)|Source2:mirv_deathmsg]]
* [[Manipulate the skybox|Source2:mirv_sky]]
* [[Adjust the viewmodel|Source2:mirv_viewmodel]]
* [Scripting system that lets users create their own features](https://github.com/advancedfx/advancedfx/tree/main/misc/mirv-script)
* [Recording path customization](https://github.com/advancedfx/advancedfx/wiki/HLAE-recording-path-reference)
* And more; see the command list below.

# Commands

The command reference / list for AfxHookSource2 can be found [[here|Source2:Commands]].

# Tutorials

You can find tutorials for Counter-Strike 2 [[here|Tutorials-(CS2)]].

# Launching Counter-Strike 2

## CS2 Launcher (recommended)

Start HLAE.exe.

Open the CS2  launcher: `HLAE -> Menu -> File -> Launch CS2`

* Game: select the cs2.exe in the `..\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64` folder.
* Moviemaking config parent folder: allows to select the parent folder where your `cfg` folder will be created / located. Click the `What's this?` button for more help.<br> 
This basically adds `-afxDisableSteamStorage` to command line to disable cloud sync and sets `USRLOCALCSGO` environment variable to specified path, and also adds it to game's search paths. It behaves the same as it was in CS:GO, so no need to set these parameters additionally.
* Graphic Resolution: allows to set resolution easily (this will just be added as command-line arguments to the game, so the actual results depend on the game).
* Custom command line options: allows to set custom command line options to be passed to the game

Click Launch.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Custom loader

Start HLAE.exe.

Open the custom loader: `HLAE -> Menu -> Tools -> Developer -> Custom Loader`

* HookDLL: select the `AfxHookSource2.dll` located in the `x64` sub-folder.
* ProgramPath: select the cs2.exe in the `..\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\` folder.
* CommandLine: `-steam -insecure +sv_lan 1 -console -sw -w 1920 -h 1080 -afxDisableSteamStorage`<br>
_See the section below for command line descriptions._
* Environment variables (optional): `USRLOCALCSGO=C:\path\to\your\mmcfg\folder` (adjust the path to your system / needs!)

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

Note: since HLAE 2.187.0 if `USRLOCALCSGO` is set, then it will also be added to game's search paths.

### Command line descriptions

* `-afxDisableSteamStorage`: Disables Steam cloud storage, to prevent your normal config settings getting overwritten when using a custom config folder for HLAE with the `USRLOCALCSGO` environment variable
* `-full`/`-fullscreen`: Starts the game in full-screen
* `-sw`: Starts the game in windowed mode

See https://developer.valvesoftware.com/wiki/Command_line_options_(Source_2) for more. 

### Other possible command line options
* `-afxFixNetCon`: https://github.com/ValveSoftware/csgo-osx-linux/issues/3603#issuecomment-2163695087

# [Old HLAE versions for specific CS2 versions](https://github.com/advancedfx/advancedfx/wiki/Old-HLAE-versions-for-specific-CS2-versions)
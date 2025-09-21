**Table of Contents**
* [About](#about)
* [Command list](#commands)
* [Launching CS2](#launching-counter-strike-2)
* [Command line descriptions](#command-line-descriptions)

# About

One of the hooks for HLAE is AfxHookSource2, which is a small hook for Counter-Strike 2.

# Commands

The command reference / list for AfxHookSource2 can be found [[here|Source2:Commands]].

# Launching Counter-Strike 2

## CS2 Launcher (recommended)

Start HLAE.exe.

Open the CS2  launcher: `HLAE -> Menu -> File -> Launch CS2`

* Game: select the cs2.exe in the `..\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64` folder here.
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

### Command line descriptions

* `-afxDisableSteamStorage`: Disables Steam cloud storage, to prevent your normal config settings getting overwritten when using a custom config folder for HLAE with the `USRLOCALCSGO` environment variable
* `-full`/`-fullscreen`: Starts the game in full-screen
* `-sw`: Starts the game in windowed mode

Note: since HLAE 2.187.0 if `USRLOCALCSGO` is set, then it will also be added to game's search paths.

### Other possible command line options
* `-afxFixNetCon`: https://github.com/ValveSoftware/csgo-osx-linux/issues/3603#issuecomment-2163695087

See https://developer.valvesoftware.com/wiki/Command_line_options#Source_2_Games for more. 
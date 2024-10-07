**Table of Contents**
* [About](#about)
* [Command list](#commands)
* [Launching CS2](#launching-counter-strike-2)
* [Command line descriptions](#command-line-descriptions)

# About

One of the hooks for HLAE is AfxHookSource2, which is a tiny hook for Counter-Strike 2. It doesn't have many features and we are not sure yet if we will pursue it.

# Commands

The command reference / list for AfxHookSource2 can be found [[here|Source2:Commands]].

## Launching Counter-Strike 2

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource2.dll</tt> located in the <tt>x64</tt> sub-folder.
* ProgramPath: select the cs2.exe in the `..\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\` folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -console -sw -w 1920 -h 1080 -afxDisableSteamStorage</tt><br>
_See the section below for command line descriptions._
* Environment variables (optional): <tt>USRLOCALCSGO=C:\path\to\your\mmcfg\folder</tt> (adjust the path to your system / needs!)

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

### Command line descriptions

* `-afxDisableSteamStorage`: Disables Steam cloud storage, to prevent your normal config settings getting overwritten when using a custom config folder for HLAE with the `USRLOCALCSGO` environment variable
* `-full`/`-fullscreen`: Starts the game in full-screen
* `-sw`: Starts the game in windowed mode

### Other possible command line options
* `-afxFixNetCon`: https://github.com/ValveSoftware/csgo-osx-linux/issues/3603#issuecomment-2163695087

See https://developer.valvesoftware.com/wiki/Command_line_options#Source_2_Games for more. 
**Table of Contents**
* [About](#about)
* [Command list](#commands)
* [Launching CS:GO](#launching-counter-strike-global-offensive)

# About

One of the hooks for HLAE is AfxHookSource2, which is a tiny hook for the Counter-Strike 2 (beta). It doesn't have many features and we are not sure yet if we will pursue it.

# [[Commands|Source:Commands]]

The command reference / list for AfxHookSource2.

## Launching Counter-Strike: Global Offensive

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Customloader</tt>

* HookDLL: select the <tt>AfxHookSource2.dll</tt> located in the <tt>x64</tt> sub-folder.
* ProgramPath: select the cs2.exe in the <tt>..\Steam\steamapps\common\Counter-Strike Global Offensive\game\bin\win64\</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -console -novid -sw -w 1920 -h 1080</tt>
* Environment variables (optional): <tt>USRLOCALCSGO=C:\path\to\your\mmcfg\folder</tt> (adjust the path to your system / needs!)

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.
[<img alt="AfxHookGoldSrc features image" src="https://user-images.githubusercontent.com/3610128/63039368-6ee65600-bec3-11e9-9fa0-ada88a9643e0.jpg" width="400" height="225">](https://user-images.githubusercontent.com/3610128/63039368-6ee65600-bec3-11e9-9fa0-ada88a9643e0.jpg)

**Table of Contents**
* [About](#about)
* [Features](#features)
* [Command list](#commands)
* [Tutorials](#tutorials)
* [Launching Alien Swarm](#launching-alien-swarm)
* [Launching Black Mesa](#launching-black-mesa-2024-version)
* [Launching CS:GO](#launching-counter-strike-global-offensive)
* [Launching CS:CO](#launching-classic-offensive)
* [Launching CS:S](#launching-counter-strike-source)
* [Launching CSSV84](#launching-cssv84)
* [Launching CSSV34](#launching-cssv34-old-counter-strike-source)
* [Launching DoD: Source](#launching-day-of-defeat-source)
* [Launching Garry's Mod](#launching-garrys-mod)
* [Launching Half-Life 2](#launching-half-life-2)
* [Launching Half-Life 2: Deathmatch](#launching-half-life-2-deathmatch)
* [Launching Insurgency](#launching-insurgency-stand-alone-game-32bit-version)
* [Launching Left 4 Dead 2](#launching-left-4-dead-2)
* [Launching Team Fortress 2](#launching-team-fortress-2)
* [Launching Team Fortress 2 (x64)](#launching-team-fortress-2-x64)

# About

One of the hooks for HLAE is AfxHookSource, which is targeted at Source (1) engine (mainly CS:GO) movie making. The supported Source engine games are listed on this page, however, you can try any Source engine game not listed here and tell us the results.

# Features

* [[Making smooth camera paths|Source:mirv_campath]]
* [[Moving around freely when a demo is paused|Source:mirv_input]]
* [[Blocking specific deathnotices and more|Source:mirv_deathmsg]]
* [[Advanced stream recording system|Source:mirv_streams]]
* [[Blocking specific sounds|Source:mirv_snd_filter]]
* [[Various demo fixes|Source:mirv_fix]]
* [Recording path customization](https://github.com/advancedfx/advancedfx/wiki/HLAE-recording-path-reference)
* And more: see the command list below.

# Commands

The command reference / list for AfxHookSource can be found [[here|Source:Commands]].

# Tutorials

* Recommended guide if you are new to HLAE:<br>
[[Your first recording in CS:GO]]
* You can find more tutorials on the [[Tutorials page|Tutorials]]


## Launching Alien Swarm

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **swarm.exe** in the <tt>..\Steam\steamapps\common\Alien Swarm</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -game swarm -w 1280 -h 720</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Black Mesa (2024 version)

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **bms.exe** in the <tt>..\Steam\steamapps\common\Black Mesa</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -console -game bms</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Counter-Strike: Global Offensive

This is also available as a YouTube tutorial by proutounz: <br>[https://youtu.be/NvOxxii8J88](https://youtu.be/NvOxxii8J88)<br/>
[![thumbnail](https://img.youtube.com/vi/NvOxxii8J88/mqdefault.jpg)](https://youtu.be/NvOxxii8J88)

Start HLAE.exe.

Open the CS:GO launcher: <tt>HLAE -&gt; Menu -&gt; File -&gt; Launch CS:GO</tt>

* Game: select the **csgo.exe** in the <tt>..\Steam\steamapps\common\Counter-Strike Global Offensive</tt> folder here.
* Movie making config parent folder: allows to select the parent folder where your <tt>cfg</tt> folder will be created / located. Click the <tt>What's this?</tt> button for more help.
* Graphics Resolution: allows to set resolution easily (this will just be added as command-line arguments to the game, so the actual results depend on the game).
* Custom command line options: allows to set custom command line options to be passed to the game

Click Launch.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Classic Offensive

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **csgo.exe** in the <tt>..\Steam\steamapps\common\Classic Offensive</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -console -game csco/csgo</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Counter-Strike: Source

**For the old CSSV34 version see [Loading CSSV34 (old Counter-Strike Source)](#launching-cssv34-old-counter-strike-source) below.**

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **cstrike.exe** in the <tt>..\Steam\steamapps\common\Counter-Strike Source</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -force32bit -window -console</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching CSSV84

Start HLAE.exe.

Open the custom loader: `HLAE -> Menu -> Tools -> Developer -> Custom Loader`

* HookDLL: select the `AfxHookSource.dll`
* ProgramPath: select the **hl2.exe** of CSSV84.
* CommandLine: `-steam -insecure +sv_lan 1 -window -console -game cstrike -afxGame css_v84`

Click okay.
If launching was successful you should see a console message by advancedfx.org.

## Launching CSSV34 (old Counter-Strike: Source)

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **hl2.exe** of CSSV34.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -console -game cstrike -afxV34</tt>

Attention: the -afxV34 parameter is case sensitive!

Click okay.
If launching was successful you should see a console message by advancedfx.org.

## Launching Day of Defeat: Source

Start HLAE.exe.

Open the custom loader: <tt>HLAE -&gt; Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **dod.exe** in the <tt>..\Steam\steamapps\common\Day of Defeat Source</tt> folder.
* CommandLine: <code><nowiki>-steam -insecure +sv_lan 1 -force32bit -afxGame dod -window -console</nowiki></code>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Garry's Mod

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **gmod.exe** in the <tt>..\Steam\steamapps\common\GarrysMod</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -console -game garrysmod</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Half-Life 2

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **hl2.exe** in the <tt>..\Steam\steamapps\common\Half-Life 2</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -console</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Half-Life 2: Deathmatch

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **hl2mp.exe** in the <tt>..\Steam\steamapps\common\Half-Life 2 Deathmatch</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -force32bit -window -w 1280 -h 720 -console</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Insurgency (stand-alone game) 32bit version

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **insurgency.exe** in the <tt>..\Steam\steamapps\common\insurgency2</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -w 1280 -h 720</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

**It is not known if -insecure is enough, SO DO NOT JOIN ANY SERVERS, also might be a good idea to turn off the Battle Eye client or even uninstall it first.**

## Launching Left 4 Dead 2

First make sure you launched the game at least once without HLAE.

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **left4dead2.exe** in the <tt>..\Steam\steamapps\common\Left 4 Dead 2</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -window -w 1280 -h 720 -console</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Team Fortress 2

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the <tt>AfxHookSource.dll</tt>
* ProgramPath: select the **tf.exe** in the <tt>..\Steam\steamapps\common\Team Fortress 2</tt> folder.
* CommandLine: <tt>-steam -insecure +sv_lan 1 -force32bit -window -console</tt>

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

## Launching Team Fortress 2 (x64)

HLAE 2.189.0 or newer is required.

Start HLAE.exe.

Open the custom loader: <tt>HLAE -> Menu -&gt; Tools -&gt; Developer -&gt; Custom Loader</tt>

* HookDLL: select the `AfxHookSource.dll` from the **x64 sub-folder**.
* ProgramPath: select the **tf_win64.exe** in the `..\Steam\steamapps\common\Team Fortress 2` folder.
* CommandLine: `-steam -insecure +sv_lan 1 -window -console`

Click okay.
If launching was successful you should see a console message by advancedfx.org.

Don't join any VAC protected servers, that might get you VAC banned.

### Alternative tools by others

- Melies: https://github.com/Mark-Prime/Melies
- Sparkly FX: https://github.com/cademtz/sparkly-fx
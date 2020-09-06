# [[General FAQ|FAQ]]

This FAQ is GoldSrc (Half-Life 1, Counter-Strike 1.6, ...) specific, the general [[FAQ can be found here|FAQ]].

**Table of Contents**
* [New user](#new-user)
* **Errors and problems**
  * [Random crashes with viewdemo / demoedit](#random-crashes-with-viewdemo--demoedit)
  * [Captured images messed up](#captured-images-messed-up)
  * [MDT WARNING: Could not install all OpenGL extensions](#mdt-warning-could-not-install-all-opengl-extensions)
  * [r_detailtextures missing](#r_detailtextures-missing)
  * [Game bug: CS 1.6 dynamic crosshair bug with viewdemo](#game-bug-cs-16-dynamic-crosshair-bug-with-viewdemo)
* **Frequently Asked Questions**
  * [How do I use HLAE with mod X?](#how-do-i-use-hlae-with-mod-x)
  * [Can I use HLAE with NOSTEAM or cracked version?](#can-i-use-hlae-with-nosteam-or-cracked-versions)
  * [How to use DemoEdit with HLAE?](#how-to-use-demoedit-with-hlae)
* **Team Fortress Classic**
  * [TFC: Stuck on blackscreen](#tfc---stuck-on-blackscreen)
  * [TFC: How to remove hud_centerid text ](#tfc-how-to-remove-hud_centerid-text-from-screen)
  * [TFC: Removing the prematch text + changing player names](#tfc-removing-the-prematch-text--changing-player-names)
* [Command list](#Command-list)

# New user

If you are new to AfxHookGoldSrc try to follow this tutorial first, it usually solves several questions and problems already: [[GoldSrc:First Steps]]

# Errors and problems

## Random crashes with viewdemo / demoedit

In case you are using [[-demoedit|GoldSrc:DemoEdit|]] the crash might be unrelated to HLAE and instead caused by viewdemo / -demoedit. DemoEdit may simply consume too much memory and also has some bugs, which probably is why it's hidden in the game by default.

The demo should also crash when using -demoedit without HLAE then and the solution would be to not use -demoedit with these demos.

## Captured images messed up

* HLAE is incompatible with several wallhacks and cannot be used at the same time with those. Even if you uninstall those they may leave modified DLL's i.e. OpenGL32.dll in the folder where the "hl.exe" of your game is located. Remove those files from this folder, but not from other folders of your system.
* If some areas of the record image are black, make sure that the whole game window is visible during recording. HLAE has functions that automatically take care of that, see [[GoldSrc:Render Settings]]

## MDT WARNING: Could not install all OpenGL extensions

**Symptom**:<br />
Console message: <tt>MDT WARNING: Could not install all OpenGL extensions. Some features might not work.</tt><br />Also r_detailtextures won't work.

**Cause**:<br />
You are probably using a non-standard graphic driver and or tool (i.e. Nhancer) which is probably forcing the wrong OpenGl version (3.0 is way to new for CS, you can check that using [[__mirv_info|GoldSrc:__mirv_info]])

**Solution**:<br />
* make sure you are not forcing any specific OpenGl version, CS 1.6 won't profit from anything newer than 1.3 anyway
* make sure that OpenGl extensions are not disabled (both CS 1.6 and HLAE use some extensions i.e. for multi-texturing)
* if nothing helps reinstall the official NVIDIA/ATI driver

## r_detailtextures missing

This problem is not caused by HLAE, but a wrong OpenGl configuration, see _MDT WARNING: Could not install all OpenGL extensions_ above.

## Game bug: CS 1.6 dynamic crosshair bug with viewdemo

_This is not a HLAE bug and not related to the HLAE crosshair (cooldown) fix._

Please use the workaround described below (4).

**CS 1.6 - crosshair bug for cl_dynamiccrosshair 1 in demo playback**

This bug is most visible on pistols:

1. If you don't play on a server before playing the demo the crosshair on pistols will be very huge. [Here is an example of how it looks (very obvious here)](https://www.youtube.com/watch?v=7iujfVm0Wmc).
2. If you do, then in the demo the last dynamic state (depends on your walking / jumping before you disconnect from the server) will be used in the demo.
3. In other words, despite cl_dynamiccrosshair 1 is supposed to represent the dynamic (movement based) state, it does only represent the last game state or if there is none the default state (maximum).
4. Only **workaround is cl_dynamiccrosshair 0** for movie making / demo playback.

The issue is tracked here: https://github.com/ValveSoftware/halflife/issues/1645

# Frequently Asked Questions

## How do I use HLAE with mod X?

Please read [[GoldSrc:First Steps]] in case you haven't done so already.

First find out the sub folder for your mod, i.e.
* **ag** for Adrenaline Gamer
* **dod** for Day Of Defeat
* **czero** for Condition-Zero
* **ns** for Natural Selection

Now select **Custom** from the modification drop-down of HLAE's launcher window, which will enable the box to the right of it. Enter the folder name into the newly enabled box.

Next you have to chose the correct hl.exe game file:
It's the one which is located in the folder where you found your mod's folder.

Now you should be ready to use your mod with HLAE, apart from mod specific features.

## Can I use HLAE with NOSTEAM or cracked versions?

HLAE is developed for and tested with genuine Steam versions only.
While you might find help on sites like http://www.movienations.com/
the HLAE team does not support NOSTEAM or cracked versions.

Instead we encourage you to use a genuine Steam version in [Offline Mode](https://support.steampowered.com/kb_article.php?ref=3160-AGCB-2555). Also for the purpose of movie making an old VAC banned account is more than enough.

## How to use DemoEdit with HLAE?

Just add <tt>-demoedit</tt> to the space separated list of commands in the HLAE custom launch options. For more information on this Valve tool see [[GoldSrc:DemoEdit]].
Please be aware that using DemoEdit may lead to decreased performance and crashes.

## TFC - Stuck on blackscreen

This is not a HLAE bug, it's a known TFC bug:<br>
In order to play in-eye demos (viewdemo) properly you need to either<br>
a) Create a server first and play a few seconds<br>
or b) Watch a HLTV demo first.

If you don't do this the demo will hang whether or not when using HLAE. When doing a) or b) first you can watch it fine with and without HLAE.

You can do a) with HLAE, it will ask when you join the server (CREATE SERVER) for security reasons, but since listenservers don't have VAC you can safely join it without getting banned (mean reply the HLAE window with Yes upon create server). Do not join an internet server though, this might get you VAC banned, use CREATE SERVER instead.

If you prefer b) you need a HLTV demo of course.

## TFC: How to remove hud_centerid text from screen

One way is using a high value for hud_centerid since its value is used to align it vertically (in number of lines from the center), i.e.
```
hud_centerid 100
```
should do.  
_(I.e. -12 would align it at the top for 640x480 with default fonts.)_

Another way is to use HLAE's hud separation feature ([[GoldSrc:mirv_movie_separate_hud]])


## TFC: Removing the prematch text / changing player names:

The easiest way without special tools / commands is probably using a hex editor and replacing that text in the demo file with spaces.

Same goes for player names, as long as you don't change their length.

I.e. XVI32 is a free hex editor:
http://www.google.com/search?hl=en&q=XVI32

For a cleaner way to change the player names (and thus their length), you'd probably need some tool to assist you with that, since you would need to update lengths and offsets in the file etc.

# [[Command list|GoldSrc:Commands]]

List of all the HLAE commands used in GoldSrc.
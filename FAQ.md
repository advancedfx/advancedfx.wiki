**Table of Contents**
* **Frequently Asked Questions**
  * [How to install / uninstall HLAE?](#how-to-install--uninstall-hlae)
  * [Does HLAE work on Windows Vista / 7?](#does-HLAE-work-on-windows-vista--windows-7)
  * [Can HLAE get me VAC banned?](#can-hlae-get-me-vac-banned)
  * [Do I have to keep HLAE updated?](#do-i-have-to-keep-hlae-updated)
  * [What is FFMPEG?](#what-is-ffmpeg)
  * [Can I speed up the recording process?](#can-i-speed-up-the-recording-process)
* **General problems**
  * [Error when starting HLAE.exe](#error-when-starting-hlaeexe)
  * [The game crashes / crashes upon recording / HLAE crashes / doesn't seem to hook](#the-game-crashes--crashes-upon-recording--hlae-crashes--doesnt-seem-to-hook-i-see-no-message-in-the-console)
  * [Image injection failed / Launch failed](#image-injection-failed--launch-failed)
* **Game (engine) specific problems**
  * **Source**
    * [New user](#new-user)
    * **Frequently Asked Questions**
      * [How to fix laggy demos?](#how-to-fix-laggy--stuttering-demos-especially-when-recording)
      * [How to remove flashes, smokes, or black molotov smoke?](#how-to-remove-flashes-smokes-or-black-molotov-smoke)
      * [Why can't I exec afx/wh or afx/updateWorkaround?](#why-cant-i-exec-afxwh-or-afxupdateworkaround)
      * [Why is my matte stream black?](#why-is-my-matte-stream-black)
      * [Is fov_cs_debug bugged with scopes?](#is-fov_cs_debug-bugged-with-scopes)
      * [How to make a campath / "cine" / "smooth"?](#how-to-make-a-campath)
      * [Why doesn't the fov changes on my campaths?](#why-doesnt-the-fov-changes-on-my-campaths)
      * [How to record the viewmodel only on a matte stream?](#how-to-record-the-viewmodel-only-on-a-matte-stream)
      * [How to do a static gun camera?](#how-to-do-a-static-gun-camera)
      * [Why do firstperson sounds not follow the player?](#why-do-firstperson-sounds-not-follow-the-player)
    * [HLAE command list for Source](#sourcecommands)
    * [Tutorials](#tutorials)
  * **GoldSrc**
* **Tips**
  * [Avoid getting game updates during movie production](#avoid-getting-game-updates-during-movie-production)
  * [Fixing broken .NET installations](#fixing-broken-net-installations)
* [Getting help if nothing on this page helps](#getting-help)

# Frequently Asked Questions

## How to install / uninstall HLAE?

There are two methods to install:

1. **Via installer (recommended)**<br>
[Download](https://github.com/advancedfx/advancedfx/releases/latest) the **HLAE_Setup.exe** file, which will run the installer for HLAE. Using the installer will help you avoid potential issues related to non-English characters in the file paths. This method can also install FFMPEG for you. To update an existing HLAE installation, simply run the latest HLAE_Setup.exe and install to the same location as your current HLAE version to update it. Settings won't be overwritten.

2. **Portable installation**<br>
[Download](https://github.com/advancedfx/advancedfx/releases/latest) the latest version as a **.zip** file and extract the contents to a folder of your choosing. It's recommended to extract to a folder somewhere close to the root, i.e. "C:\HLAE". This method doesn't actually install HLAE, and you can safely delete the folder whenever you no longer intend to use HLAE. Using HLAE this way allows for easier management of different HLAE versions, and is recommended for advanced users who want to avoid having their workflow interrupted by game updates. However, this method is more likely to result in issues (a common one being placing HLAE in a location that contains non-English characters) and also requires users to manually download and extract FFMPEG if they want to use that feature.

**Uninstalling HLAE**

See this guide: [[How-to-completely-uninstall-HLAE]]

## Does HLAE work on Windows Vista / Windows 7?

Yes, both 32bit and 64bit versions. Just make sure to run HLAE and Steam with the same user account and access rights!

Windows XP is the most recent OS that is no longer supported, however, older versions of HLAE could still work on XP.

## Can HLAE get me VAC banned?

HLAE will force `-insecure` when launching a game, which prevents you from joining VAC-protected servers. As long as you only watch demos with HLAE, you will **not** get banned.

## Do I have to keep HLAE updated?

That depends. If your current version is working as intended, and you don't need any specific feature(s) or fixes from a newer version, then you don't have to update. Sometimes a game update can break HLAE, however, and in such situations you either need to wait for a new HLAE update, or you could avoid it by not updating the game at all (see the [tip](#tips) below).

## What is FFMPEG?

FFMPEG is a video transcoding library used by HLAE for recording directly to video files. Without FFMPEG, you will need to assemble the resulting images into a video file using external software such as VirtualDub. More info on how to use it in HLAE:
* Source / CS:GO: [[mirv_streams|Source:mirv_streams#ffmpeg-image-stream-encoding-to-video]] (there is also a [[tutorial|How-to-use-FFMPEG-HLAE-to-record-with-ready-to-use-config-preseted]] for it).
* GoldSrc / CS 1.6: [[mirv_movie_ffmpeg|GoldSrc:mirv_movie_ffmpeg]]

For more information about FFMPEG, see https://ffmpeg.org/about.html

## Can I speed up the recording process?

A few factors to consider:
* A higher resolution will increase the time it takes to record
* A higher frame rate will increase the time it takes to record
* Multiple streams will increase the time it takes to record
* Recording with FFMPEG can drastically reduce the time it takes compared to recording an image sequence
* Recording to an SSD will generally be faster than a traditional HDD

# General problems

## Error when starting HLAE.exe

If you are using the portable/zip version of HLAE, make sure to extract the archive contents and then run HLAE.exe. Trying to launch HLAE.exe without decompressing the archive will not work.

## The game crashes / crashes upon recording / HLAE crashes / doesn't seem to hook (I see no message in the console)

* Updates to the game (when not in Steam's Offline mode) may break HLAE. Make sure you have the latest HLAE version and that your game is fully up to date
* _[zip version]_ Make sure that you have extracted all files from the download into a folder you like
* Start the game without HLAE once so that Steam has a chance to update the files, then try launching with HLAE again
* Make sure you are not signed into any beta: First, right-click the game in the Steam library, select Properties, and check the betas tab. Then do the same for any modification you have installed. Be sure to let Steam complete the updating of the game(s) in case you had to sign out of the beta(s)
* In Steam, verify that your game installation is not corrupted by clicking _Verify Integrity of Game Files_ under the _Local Files_ tab of the game's properties

## Image injection failed / Launch failed

This is usually caused by anti-cheats or sometimes anti-virus software.

The following programs are known to cause problems with HLAE:
- ChallengeMe.gg anti-cheat client
- Faceit anti-cheat
- ESEA Client anti-cheat
- Comodo Cloud anti-virus

Please try to add an exception for HLAE / temporarily disable or uninstall the anti-cheat(s).

# Game (engine) specific problems

## Source engine

## New user

If you are new to HLAE or the AfxHookSource hook, we recommend starting here:<br> [[AfxHookSource]]

# Frequently Asked Questions

## How to fix laggy / stuttering demos, especially when recording?

See the [[smoother demos|Source:Smoother-Demos]] guide.

## How to remove flashes, smokes, or black molotov smoke?

See the [[Tutorials#beginners-section]].

## Why can't I exec afx/wh or afx/updateWorkaround?

1. _[zip version]_ Make sure there are no special characters in the file path to HLAE
2. Make sure you use the latest HLAE version

## Why is my matte stream black?

See the question / answer above (special characters in the file path)

## Is fov_cs_debug bugged with scopes?

Use `mirv_fov` instead to adjust the fov and `mirv_fov handleZoom enabled 1` to fix scopes.

## How to make a campath?

See [[mirv_campath|Source:mirv_campath]] (there are also a few [[workflow examples|Source:mirv_campath#workflow-examples]] listed there.)

## Why doesn't the fov changes on my campaths?

If `mirv_fov` is set to a value, it will override the campath fov values. Enter `mirv_fov default` to reset it and then play the campath.

## How to record the viewmodel only on a matte stream?

See this tutorial: [[CS:GO POV weapon only stream|CS:GO-POV-weapon-only-stream]]

## How to do a static gun camera?

You are probably referring to [[mirv_calcs|Source:mirv_calcs]] (see example #2 on that page for a video example).

## Why do firstperson sounds not follow the player?

This is a rare bug that is not quite understood, but one known fix is to remove `-tools` from your launch options if you have it.

# [[Source:Commands]]

A list of commands unique to the AfxHookSource hook.

# [[Tutorials]]

A list of tutorials covering various workflows.

## GoldSrc engine

TBA

# Tips

## Avoid getting game updates during movie production

Since the offline mode seems to be broken in CS:GO as well, for movie production the only option is to set it to _"Only update this game when I launch it"_ in the Updates tab in the game properties and only launch using HLAE, since it should not trigger updates when launched from HLAE instead of Steam.

## Fixing broken .NET installations

### Windows 7 / Vista

1. Use Aaron Stebner's  [.NET cleanup tool](https://docs.microsoft.com/en-gb/archive/blogs/astebner/net-framework-cleanup-tool-users-guide) to remove the installation
2. The .NET framework is a system component, you need to first remove and then add it again (after reboot) from <tt>System Control -&gt; Programs and Functions (Software) -&gt; Windows components / features / functions</tt>

# Getting help

In case none of this helps, you can contact us on Discord or GitHub:<br> https://www.advancedfx.org/support/
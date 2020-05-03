# Getting help

In case nothing helps, you can contact us on Discord or Github: https://www.advancedfx.org/support/

# General problems

## Error when starting hlae.exe

Make sure you extracted _all_ files and folders from the latest HLAE download.

## The game crashes / crashes upon recording / HLAE crashes / doesn't seem too hook (I see no message in the console)

* Updates to the game (when not in Steam's Offline mode) may break HLAE. Make sure you have the latest HLAE version and that your game is fully up to date
* Make sure that you have extracted all files from the download into a folder you like (i.e. on your Desktop).
* start the game without HLAE once so that Steam has a chance to update the files, then try with HLAE again
* make sure you are not signed in any BETA: First right click the game in Steam library, select Properties and check the BETAS tab. Then do the same for any modification you have installed. Be sure to let Steam complete the updating of the game(s) in case you have to sign out of the BETA(s).

## Image injection failed / Launch failed

This is usually caused by anti-cheats or sometimes anti-virus software.

The following programs are known to cause problems with HLAE:
- ChallengeMe.gg anti-cheat client, see this link.
- Faceit anti-cheat
- Comodo Cloud anti-virus

Please try to add an exception for HLAE / temporary disable or uninstall the anti-cheat(s).

# Game (engine) specific problems

## [[Source engine|Source:FAQ]]

For Source engine games (i.e. Counter-Strike: Global-Offensive) see [[Source:FAQ]].

## [[GoldSrc engine|GoldSrc:FAQ]]

For GoldSrc engine games (i.e. Half-Life 1, Counter-Strike 1.6) see [[GoldSrc:FAQ]].

# Questions

## Does it work on Windows Vista / Windows 7?

Yes both, 32bit and 64bit OS versions:
Just make sure to run HLAE and Steam with the same user account and access rights!

# Tips

## Fixing broken .NET installations

### Windows XP

1.  Use Aaron Stebner's  [.NET cleanup tool](http://blogs.msdn.com/b/astebner/archive/2008/08/28/8904493.aspx) to remove the installation.
2. Install it again by obtaining a installer from http://www.microsoft.com/net/

### Windows 7 / Vista

1. Use Aaron Stebner's  [.NET cleanup tool](http://blogs.msdn.com/b/astebner/archive/2008/08/28/8904493.aspx) to remove the installation.
2. The .NET framework is a system component, you need to first remove and then add it again (after reboot) from <tt>System Control -&gt; Programs and Functions (Software) -&gt; Windows components / features / functions</tt>.

## Avoid getting updates during movie production

Since Offline-mode seems to be broken too in CS:GO by now, for movie production the only option is to set it to "Only update this game when I launch it" in Updates tab in game properties and only launch using HLAE, since it should not trigger updates when launched from HLAE instead of Steam.
# [[General FAQ|FAQ]]

This FAQ is Source Engine (i.e. CS:GO) specific, the general [[FAQ can be found here|FAQ]].

**Table of Contents**
* [New user](#new-user)
* **Errors and problems**
  * [Image injection failed / Launch failed](#image-injection-failed--launch-failed)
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
* [HLAE command list](#sourcecommands)
* [Tutorials](#tutorials)

# New user

If you are new to HLAE or the AfxHookSource hook, we recommend starting here:<br> [[AfxHookSource]]

# Errors and problems

## Image injection failed / Launch failed

This is usually caused by anti-cheats or sometimes anti-virus software.

The following programs are known to cause problems with HLAE:
- ChallengeMe.gg anti-cheat client
- Faceit Client (anti-cheat)
- ESEA Client (anti-cheat)

Please try to add an exception for HLAE / temporarily disable or uninstall the anti-cheat(s).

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
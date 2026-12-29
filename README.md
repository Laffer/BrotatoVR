# Brotato VR

![Brotato VR](promo.png)

A VR mod for **Brotato** on Epic Games and Steam, with a test version for [Pico 4 and Quest](#on-a-pico-4-or-quest-without-a-pc-test-version). The arena becomes a table in front of you, or as big as a room, and characters, aliens, weapons and shots are solid 3D models on it. Or step inside in first person, or float behind your potato in third person. Made by Laffer.

## You need
- Windows 10/11 and Brotato from Epic Games or Steam (made on version 1.2.0.8)
- A PC VR headset and SteamVR, or another OpenXR runtime. Tested with SteamVR and VDXR (Virtual Desktop)
- VR controllers, a gamepad, or keyboard and mouse
- Optional: bHaptics gear, with the bHaptics Player running

## Install
1. Download `BrotatoVR-1.0.0.zip` from the [latest release](https://github.com/Laffer/BrotatoVR/releases/latest) and unzip it anywhere.
2. Close the game, run **BrotatoVR.exe** and press **INSTALL**. It finds the game by itself, or lets you choose the folder.
3. Start SteamVR (or connect with Virtual Desktop if you use VDXR), put the headset on and press **PLAY IN VR**.

The exe is not signed, so Windows may show "Windows protected your PC". Choose **More info**, then **Run anyway**, if you downloaded it from this page.

**Update:** run the new version's exe and press **UPDATE**. Your settings are kept.
**Remove:** **MORE**, then **UNINSTALL** in the same exe. The game's own files are not changed.

## On a Pico 4 or Quest, without a PC (test version)
There is a test version that runs on the headset itself: **Brotato VR for Quest and Pico**, on the [Releases](https://github.com/Laffer/BrotatoVR/releases) page, marked *Pre-release*.

It uses your own PC copy of Brotato, from Epic Games or Steam. The download contains no game files: the installer copies the game from your PC to the headset. Nothing in the PC game is changed.

You need a Pico 4 or a Quest (2, Pro, 3 or 3S), Brotato installed on a Windows PC, and a USB cable.
1. Download `BrotatoVR-Quest-Pico-1.1.0.zip` from [version 1.1.0](https://github.com/Laffer/BrotatoVR/releases/tag/quest-pico-v1.1.0), unzip it and run **BrotatoVR-Headset-Setup.exe**. **HOW TO** in it shows how to switch on USB debugging on the headset.
2. Connect the headset and press **INSTALL**. After that the game starts on the headset, without the PC.

**Without the Windows installer:** there is also an [app that sets itself up on the headset](https://github.com/Laffer/BrotatoVR/releases/tag/quest-pico-v1.1.0-test2). You bring it `Brotato.pck` from your PC copy of the game. This way is new and has not been tried on a headset yet.

Good to know:
- Played on a Pico 4. It has not been tried on a Quest yet, and not with the Steam version of the game. The installer asks before it goes on there.
- DLC does not work on the headset, and your progress on the PC does not come along. The headset has its own save, which the installer can back up.
- If something goes wrong, please report it with the zip from **SAVE LOGS**.

## In the game
| | Gamepad | VR controllers | Keyboard |
|---|---|---|---|
| VR menu | View / Back | Left stick click | Insert |
| Next view: table, 1st person, 3rd person | Right stick click | Right stick click | F11 |
| Recentre | Hold right stick click | Hold right stick click | F9 |
| Turn in 1st and 3rd person | Right stick | Right stick | Q / E |
| Next table size | in the VR menu | Right grip + right stick | F10 |
| Pause | Start | Left menu button, or left grip + Y | Esc |

In 1st and 3rd person, VR controllers hold your weapons: point at an alien and they fire by themselves. You can also pull that hand's trigger, or swing blades and fists. To fire by trigger only, change "Weapons fire" on the launcher's **HANDS** page. All controls are under **MORE**, **CONTROLS** in the launcher.

3D characters, aliens and weapons can be switched off one by one in the VR menu, page **Picture**, or in the launcher.

## Problems
In the launcher, **MORE** and **LOG FILE** opens the log. Describe the problem under [Issues](https://github.com/Laffer/BrotatoVR/issues). The log can contain folder names from your PC, so look through it before you share it.

- After a mod error Brotato starts once without any mods, so it is flat. The launcher asks what to do then.
- Fog of war (Caveman, Nightmare) is not shown in VR, so you see the whole arena. The red edge when you are hurt shows on the panel only.
- Laser beams, trees and a few aliens stay flat pictures.
- OpenXR-MotionCompensation is left out for Brotato: it does not support this kind of game and crashes it.

## Support
The mod is free. If you enjoy it and feel like it, you can buy me a coffee on **[Ko-fi](https://ko-fi.com/laffer84178)**. No pressure.

---
This is an unofficial fan-made mod, not connected to Blobfish, the makers of Brotato. You need your own copy of the game.

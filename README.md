# The Unfinished Swan VR

Free, unofficial OpenXR mod for [The Unfinished Swan on Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **v0.2.9** · [Deutsch](README.de.md)

**[Download SwanVR-0.2.9.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.9/SwanVR-0.2.9.zip)** · [Release notes](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.9) · [Touch Controls](#touch-controls) · [Report a problem](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

I’ve played through all four chapters in VR.

## Features

- **Explore in stereo 3D.** Lean around the tower and look down into the canals with full head tracking. Set the resolution per eye independently of your monitor.
- **Throw paint with your right hand.** Aim independently of your gaze. Fire once per trigger press or switch to **On release** to throw with a hand motion. Toggle the aim dot in VR Settings.
- **Use the fire hose in Chapter 2.** Pick up the nozzle with **X**, point it with your right hand and hold the **right trigger** to spray water and grow vines.
- **Set your walking pace.** Adjust normal and fast walking separately, swap the grips for fast walking and pause, and choose a snap turn angle from 10° to 90°.
- **Read the storybook in VR.** Adjust the width of the screen for books and movies. Keep it in front of you or fix it in the room. Balloon hints appear on a shared plane for both eyes.
- **Change settings in the headset.** Press **Y** to adjust all nine options. Save with **A** to keep them for your next session.

## Updates

- **v0.2.9** · The first platform corner is visible even with the aim dot off.
- **v0.2.8** · Telescopes zoom automatically, platforms follow your hand and mirrors respect head tilt.

- **v0.2.7** · Vines stay visible in both eyes as you turn your head. Walk speed no longer limits jump distance.
- **v0.2.6** · The Chapter 2 fire hose follows your right hand and sprays while you hold the trigger.
- **v0.2.5** · VR Settings appear in German when the game is set to German and in English otherwise.
- **v0.2.4** · Holding the stick no longer causes automatic acceleration. A grip controls fast walking. Ladder movement stays aligned when you look around, and the camera limits sideways movement near detected walls.
- **v0.2.3** · Fixed the unresponsive **Continue** screen and uneven head tracking when the desktop window loses focus while VR input stays active.
- **v0.2.2** · Fixed a crash when rendering paint splashes near the Watchtower gate. The fix applies wherever the game uses the same paint renderer.
- **v0.2.1** · Aligned balloon messages and their backgrounds in both eyes so the text is easier to read.
- **v0.2.0** · Added the in-headset settings menu, adjustable per-eye resolution and two screen modes for the storybook and movies.

| Revealing the tower | The canals | VR settings |
|:---:|:---:|:---:|
| [![Black paint reveals a chandelier and balustrade](tower.png)](tower.png) | [![A canal and the road to the gate](canals.png)](canals.png) | [![Walking speed and grip options](settings.png)](settings.png) |

## Installation

You need the Windows x64 Steam game, an active PC OpenXR runtime and two controllers with the Oculus Touch input profile. This version targets **Steam build 5622411**, `TUS.exe` 1.0.0.1, Direct3D 11.

1. Close the game. In Steam, right-click **The Unfinished Swan → Manage → Browse local files**.
2. Download **[SwanVR-0.2.9.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.9/SwanVR-0.2.9.zip)** under **Assets**. GitHub’s automatic source archives contain only the guides and screenshots.
3. Extract the ZIP so that `dinput8.dll` and the `SwanVR` folder sit directly next to `TUS.exe`. The OpenXR loader is included. If another mod uses `dinput8.dll`, stop before overwriting it. When updating SwanVR, keep your own `SwanVR/SwanVR.ini`.
4. Connect your headset and controllers, then press **Play** in Steam. No launch options are needed. If the headset connects late, focus the game window and press **F9**.
5. Look straight ahead and click both sticks together. At the book, press **A** to confirm. The first room starts almost entirely white. Aim at a wall and squeeze the right trigger.

## Touch Controls

| Touch controller | Action |
|---|---|
| Left stick | Walk relative to your view or navigate menus |
| Right stick left / right | Snap turn, 30° by default. Return to center between turns |
| Right trigger | Throw once per press. With the hose, hold to spray and release to stop |
| X on the left controller | Pick up or put down the hose, or enter or leave a telescope |
| Right stick up / down | Take over the automatic telescope zoom. Release to hold the current view |
| Left grip, held | Move faster. Release to return to walking speed |
| Right grip | Pause or resume |
| A / B | Jump or confirm / go back |
| Y on the left controller | Open VR settings. F8 also works in the active game window |
| Both stick clicks together | Recenter |

**Building platforms in Chapter 3** · Point your right controller at a blue surface. The green **1** follows your hand. Press the right trigger to lock it in place, move **2** to the opposite corner on the same surface and press again. Aim at the side of the pink preview and press a third time to set the depth. This also works in **On release** mode.

## VR Settings

Press **Y** to open the menu. The game keeps running. Use the left stick ↑ ↓ to select a row and ← → to adjust it. **A** saves and **B** cancels.

**Walk speed** and **Fast walk speed** default to 1.6 and 3.2 m/s. **Grips** swaps the fast walk and pause buttons. For a motion throw, set **Throw** to **On release** and release the trigger during the throw. Keep hold of the controller.

## Back to the monitor

Close the game and set `Enabled=0` under `[VR]` in `SwanVR/SwanVR.ini`. To uninstall, remove only SwanVR’s `dinput8.dll` and `SwanVR` folder. Keep your INI if you want to reuse it.

This project is independent of the game's developers and publisher. The game is required and is not included. The package includes the Khronos OpenXR loader 1.0.10.2 and its license in `SwanVR/LICENSE-OpenXR.txt`.

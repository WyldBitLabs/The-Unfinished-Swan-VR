# The Unfinished Swan VR

Free, unofficial OpenXR mod for [The Unfinished Swan on Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **Beta v0.2.7** · [Deutsch](README.de.md)

**[Download SwanVR-0.2.7.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.7/SwanVR-0.2.7.zip)** · [Release notes](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.7) · [Touch Controls](#touch-controls) · [Report a problem](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

## Features

- **Explore in stereo 3D.** Lean around the tower and look down into the canals with full head tracking. Set the resolution per eye independently of your monitor.
- **Throw paint with your right hand.** Aim independently of your gaze. Fire once per trigger press or switch to **On release** to throw with a hand motion. Toggle the aim dot in VR Settings.
- **Use the fire hose in Chapter 2.** Pick up the nozzle with **X**, point it with your right hand and hold the **right trigger** to spray water and grow vines.
- **Set your walking pace.** Adjust normal and fast walking separately, swap the grips for fast walking and pause, and choose a snap turn angle from 10° to 90°.
- **Read the storybook in VR.** Adjust the width of the screen for books and movies. Keep it in front of you or fix it in the room. Balloon hints appear on a shared plane for both eyes.
- **Change settings in the headset.** Press **Y** to adjust all nine options. Save with **A** to keep them for your next session.

## Updates

**v0.2.7 · Stereo vines and jump distance**

- Bare stems and leaves now use the same visibility check for both eyes. This fixes entire groups vanishing from one eye or popping in and out when you turn your head.
- Walk speed no longer limits jump distance. To jump from a vine wall, look at your target, press **A** and hold the **left stick fully forward**. Your selected pace resumes when you land. The fast-walk grip is optional.

**v0.2.6 · Chapter 2 fire hose (included in v0.2.7)**

The nozzle now follows your right hand and sprays where you aim. Hold the trigger for a continuous stream, even with **On release** selected. If tracking drops out, the stream stops and the nozzle disappears. Release the trigger and press again once tracking returns.

**v0.2.5 · VR Settings now follow the game language**

Choose German in the game for a German menu. Every other language uses English. With automatic selection, the menu follows the game's Steam language. This covers all labels, values, button prompts, error messages and decimal separators.

**Earlier updates and bug fixes included in this release**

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
2. Download **[SwanVR-0.2.7.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.7/SwanVR-0.2.7.zip)** under **Assets**. GitHub’s automatic source archives contain only the guides and screenshots.
3. Extract the ZIP so that `dinput8.dll` and the `SwanVR` folder sit directly next to `TUS.exe`. The OpenXR loader is included. If another mod uses `dinput8.dll`, stop before overwriting it. When updating SwanVR, keep your own `SwanVR/SwanVR.ini`.
4. Connect your headset and controllers, then press **Play** in Steam. No launch options are needed. If the headset connects late, focus the game window and press **F9**.
5. Look straight ahead and click both sticks together. At the book, press **A** to confirm. The first room starts almost entirely white. Aim at a wall and squeeze the right trigger.

## Touch Controls

| Touch controller | Action |
|---|---|
| Left stick | Walk relative to your view or navigate menus |
| Right stick left / right | Snap turn, 30° by default. Return to center between turns |
| Right trigger | Throw once per press. With the hose, hold to spray and release to stop |
| X on the left controller | Pick up the nozzle at the reel or put it back |
| Left grip, held | Move faster. Release to return to walking speed |
| Right grip | Pause or resume |
| A / B | Jump or confirm / go back |
| Y on the left controller | Open VR settings. F8 also works in the active game window |
| Both stick clicks together | Recenter |

## VR Settings

Press **Y** to open the menu. The game keeps running. Use the left stick ↑ ↓ to select a row and ← → to adjust it. **A** saves and **B** cancels.

**Walk speed** and **Fast walk speed** default to 1.6 and 3.2 m/s. **Grips** swaps the fast walk and pause buttons. For a motion throw, set **Throw** to **On release** and release the trigger during the throw. Keep hold of the controller.

## Back to the monitor

Close the game and set `Enabled=0` under `[VR]` in `SwanVR/SwanVR.ini`. To uninstall, remove only SwanVR’s `dinput8.dll` and `SwanVR` folder. Keep your INI if you want to reuse it.

This project is independent of the game's developers and publisher. The game is required and is not included. The package includes the Khronos OpenXR loader 1.0.10.2 and its license in `SwanVR/LICENSE-OpenXR.txt`.

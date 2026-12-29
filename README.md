# The Unfinished Swan VR

Free, unofficial OpenXR mod for [The Unfinished Swan on Steam](https://store.steampowered.com/app/1206430/The_Unfinished_Swan/) · **Public beta v0.2.4** · [Deutsch](README.de.md)

**[Download SwanVR-0.2.4.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.4/SwanVR-0.2.4.zip)** · [Release notes](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/tag/v0.2.4) · [Controls](#controls) · [Report a problem](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/issues)

Throw paint with your right hand while looking around the room. Each eye gets its own view of the world, with six degrees of head tracking. The storybook and movies appear on a virtual screen. Balloon messages sit just below the center of your view.

| Revealing the tower | The canals | VR settings |
|:---:|:---:|:---:|
| [![Black paint reveals a chandelier and balustrade](tower.png)](tower.png) | [![A canal and the road to the gate](canals.png)](canals.png) | [![Walking speed and grip options](settings.png)](settings.png) |

*In-game captures with simulated tracking. The first two show one eye from development builds 0.2.2 and 0.2.3. The settings panel is from 0.2.4.*

## Installation

You need the Windows x64 Steam game, an active PC OpenXR runtime and two controllers with the Oculus Touch input profile. This version targets **Steam build 5622411**, `TUS.exe` 1.0.0.1, Direct3D 11.

1. Close the game. In Steam, right-click **The Unfinished Swan → Manage → Browse local files**.
2. Download **[SwanVR-0.2.4.zip](https://github.com/WyldBitLabs/The-Unfinished-Swan-VR/releases/download/v0.2.4/SwanVR-0.2.4.zip)** under **Assets**. GitHub’s automatic source archives contain only the guides and screenshots.
3. Extract the ZIP so that `dinput8.dll` and the `SwanVR` folder sit directly next to `TUS.exe`. The OpenXR loader is included. If another mod uses `dinput8.dll`, stop before overwriting it. When updating SwanVR, keep your own `SwanVR/SwanVR.ini`.
4. Connect your headset and controllers, then press **Play** in Steam. No launch options are needed. If the headset connects late, focus the game window and press **F9**.
5. Look straight ahead and click both sticks together. At the book, press **A** to confirm. The first room starts almost entirely white. Aim at a wall and squeeze the right trigger.

## Controls

| Touch controller | Action |
|---|---|
| Left stick | Walk relative to your view or navigate menus |
| Right stick left / right | Snap turn, 30° by default. Return to center between turns |
| Right trigger | Aim with your right hand and throw once per press |
| Left grip, held | Move faster. Release to return to walking speed |
| Right grip | Pause or resume |
| A / B | Jump or confirm / go back |
| Y on the left controller | Open VR settings. F8 also works in the active game window |
| Both stick clicks together | Recenter |

## VR settings

The VR panel is in German. **Y** opens it without pausing the game. Move the left stick up or down to select a row and left or right to adjust it. **A** saves, **B** cancels. Release held controls before continuing.

- **Gehtempo / Schnellgehen** set normal and fast movement separately. From the first row, move up three times to reach walking speed. Defaults are 1.6 and 3.2 m/s on level ground at full stick travel. Holding the stick no longer triggers automatic acceleration. **Griffe** swaps the fast and pause grips.
- **Spielwelt pro Auge** starts at 2160 × 2160 per eye. Lower it if frame times are uneven. **Buch und Filme** switches between a screen that follows your view and one anchored in the room. **Breite der Leinwand** changes its width.
- **Drehschritt** changes the turn angle. **Zielpunkt** toggles the aiming dot. For a motion-based throw, set **Werfen** to **Beim Loslassen**, hold the trigger and release it during the throw. Keep hold of the controller and use the wrist strap.

## Playing tips and beta limits

- Face the middle of a ladder and hold the left stick forward. If a rail blocks you, back up and line up between the rails. At the Chapter 2 canal exit, a small move to the left near the top can help clear the lip.
- If a narrow passage feels off-center, recenter in your normal playing position. Horizontal head travel relative to the character is limited to 38 cm and shortened near detected walls. Very close surfaces may still clip.
- The latest movement and ladder changes were tested in the Steam game with simulated OpenXR poses and inputs. A full headset playthrough is still pending. If you encounter a problem, include the chapter, headset, runtime and steps to reproduce it. Remove personal details before sharing log excerpts.

## Back to the monitor

Close the game and set `Enabled=0` under `[VR]` in `SwanVR/SwanVR.ini`. To uninstall, remove only SwanVR’s `dinput8.dll` and `SwanVR` folder. Keep your INI if you want to reuse it.

This project is independent of the game's developers and publisher. The game is required and is not included. The package includes the Khronos OpenXR loader 1.0.10.2 and its license in `SwanVR/LICENSE-OpenXR.txt`.

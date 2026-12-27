# WipEout Pulse PC port

Native port of WipEout Pulse (PSP) for PC.

It follows the porting methodology established by [ITC-Recomp](https://github.com/Spooky098529/ITC-Recomp) and has similar end goals to that project.

Testing so far has been limited to my Linux system, which has an AMD GPU.

## Features

  - Resolutions up to 8K
  - Unlocked frame rate in races
  - VR support (OpenXR)
  - Supports custom music (MP3s only for now)
  - Gamepad and keyboard support


## Setup

1. Download the latest [release](../../releases) and extract it.
2. Extract your ISO (US release) and put the `PSP_GAME` folder next to `pulse`.
3. Run `pulse`.

## Settings

Edit `settings.ini`, which is created the first time you run the game. Resolution, fullscreen, frame rate and keyboard controls are all in there.

For VR, set `headset = true` and start SteamVR before the game. You'll need a gamepad or keyboard to play.

To use your own music, put MP3s in a folder named `music` next to `pulse`.

In VR, press F2 to open a settings panel

## Not supported

Multiplayer, DLC.

---

Not affiliated with Sony. Library licenses are in the `licenses` folder.

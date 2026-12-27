# WipEout Pulse PC port

Native port of WipEout Pulse (PSP) for Linux. Supports high resolutions, high frame rates and VR.

It follows the porting methodology established by [ITC-Recomp](https://github.com/Spooky098529/ITC-Recomp) and has similar end goals to that project.

No game files are included. You need your own ISO of the US version.

## Setup

1. Download the latest [release](../../releases) and extract it.
2. Extract your ISO and put the `PSP_GAME` folder next to `pulse`.
3. Run `pulse`.

On Steam Deck, do this in desktop mode, then add `pulse` to Steam as a non-Steam game.

## Settings

Edit `settings.ini`, which is created the first time you run the game. Resolution, fullscreen, frame rate and keyboard controls are all in there.

For VR, set `headset = true` and start SteamVR before the game. You'll need a gamepad or keyboard to play.

To use your own music, put MP3s in a folder named `music` next to `pulse`.

## Not supported

Multiplayer, DLC and Windows (yet).

---

Not affiliated with Sony. Library licenses are in the `licenses` folder.

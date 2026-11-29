[![Join our Discord](https://img.shields.io/badge/Discord-join%20our%20server-5865F2?logo=discord&logoColor=white)](https://yassin.app/discord) **Help, news and requests: [join our Discord](https://yassin.app/discord).**

![BO1 Recompiled: an original drawing of the app's emblem, no game art](docs/images/readme/bo1-preview.svg)

# BO1 Recompiled: Call of Duty: Black Ops on Android

A native Android port of *Call of Duty: Black Ops* (2010), recompiled from
**your own Xbox 360 disc**: the campaign, Zombies and the multiplayer with
bots in one app. It is not an emulator and nothing is streamed: the console's
code is translated ahead of time by [XenonRecomp](https://github.com/hedge-dev/XenonRecomp)
and compiled for your device, with a small runtime standing in for the console
(Vulkan graphics, audio, controllers). It is a first release and little
played: **read [Known limits](#known-limits) before you start**.

> **Unofficial fan project.** Not affiliated with or endorsed by Activision,
> Treyarch or Microsoft. This repository contains no game data, no executables
> and no code made from them. You bring your own disc image; everything built
> from it stays on your own devices. **Never upload or share the game code
> package, the extracted files or the generated code**: they contain the game.

Other games: [Modern Warfare 3](https://github.com/yassinsolim/mw3-recomp)
(also builds for Windows) · [Modern Warfare 2](https://github.com/yassinsolim/mw2-recomp) ·
[Call of Duty 4](https://github.com/yassinsolim/cod4-recomp) ·
[Advanced Warfare](https://github.com/yassinsolim/aw-recomp)

## Quick start

You need your own *Black Ops* disc as an `.iso` file (7.8 GB), on the device
(the Downloads folder is fine) or on its SD card.

1. **Install the app** from [Releases](https://github.com/yassinsolim/bo1-recomp/releases/latest)
   and open it. It opens on **Set up the game**.
2. **Pick your disc image.** An `.iso` in Downloads or on the SD card is
   usually found by itself: tap **USE THIS FILE**. Otherwise tap **CHOOSE THE
   .ISO FILE** and tap it. The app checks that it is the right game, and only
   reads it.
3. **Build the game.** Tap **BUILD THE GAME** and wait. The campaign (with
   Zombies) and the multiplayer are built together. The first time, Android
   asks to allow notifications and to install the app's build tools: the
   screen says what to tap. Keep the charger in; you can leave the app.
   *How long this takes on a phone has not been measured for this game yet;
   see Known limits.*
4. **Play.** Tap **CONTINUE WITHOUT DLC** (this port plays the disc's own
   content), then **PLAY**. The game's first start asks for the brightness,
   the sound and the screen margins before its menu: that is the game.

The app updates itself from this repository's releases. The game plays from
the `.iso` where it is: keep it there.

## Official downloads

- The only official APKs are on this project's [GitHub releases page](https://github.com/yassinsolim/bo1-recomp/releases).
- APKs re-uploaded elsewhere (file hosts, Reddit, Discord mirrors) are not ours. They may be modified or out of date, so we can't help with problems they cause.
- The game is never provided. Build it from your own disc image, dumped from a disc you own. We don't link to download sites, and we can't help with downloaded copies.
- Reporting a problem: [open an issue](https://github.com/yassinsolim/bo1-recomp/issues/new/choose) and attach the log (LOG -> SHARE in the app).
- Help, news and requests: our Discord [yassin.app/discord](https://yassin.app/discord). For bugs, attach your log (LOG -> SHARE).
- Privacy: nothing about you or your phone is sent anywhere. This game's app sends no performance reports at all yet ([PRIVACY.md](PRIVACY.md) says what the other ports' opt-in reports hold).

## FAQ

**Where's my .iso?** The app contains no game and downloads none. The `.iso`
is the copy you made of your own Xbox 360 disc. Put it on the device, in
Downloads or on the SD card, and keep it there: the game reads it every time
you play. If the app says a file is another game or a version it does not
support, it is not the disc this app is for (see [What you need](#what-you-need)).

**Is multiplayer included?** Yes: one build makes the campaign and the
multiplayer. **PLAY** starts the campaign; **ZOMBIES**, **MULTIPLAYER** and
**BOTS** are under *Play options*.

**Where are the Zombies maps?** Tap **ZOMBIES** and pick one: Kino der Toten,
"Five" or Dead Ops Arcade, the three on the disc. A console unlocks the last
two as you play; here all three are offered. The later maps were downloads
and are not supported.

**It's slow, or the screen is black.** Open the app, tap **LOG**, then
**SHARE**, and choose **Share the log file**. Then tap **REPORT A PROBLEM**
(or [open an issue](https://github.com/yassinsolim/bo1-recomp/issues/new/choose))
and attach that file.

## What you need

- **Your own *Call of Duty: Black Ops* Xbox 360 disc as an `.iso`**: the
  USA/Europe release of 2010 as it is on the disc (no title update),
  7,838,695,424 bytes. Normal PC disc drives can't read Xbox 360 discs, so
  the dump has to come from a drive that can. Any other disc is refused
  rather than built wrong.
- **An Android 10 or newer device with a Snapdragon 865 or better**, 8 GB of
  RAM recommended. Tested: AYN Thor (Snapdragon 8 Gen 2) and Retroid Pocket
  Flip 2 (Snapdragon 865). Mali GPUs are untested with this game.
- **The `.iso` stays on the device or its SD card**: the game plays straight
  from it and copies nothing but its two executables.
- **Languages.** The app follows the phone's language (fourteen languages);
  the game is English.

## Supported devices and what to expect

| Device | Tested? | Measured in Black Ops |
|---|---|---|
| Retroid Pocket Flip 2 (Snapdragon 865, Adreno 650, 60 Hz) | **yes** | With sound: U.S.D.D. to its end 58.6 FPS over 480 s (slowest two seconds 36.7); Kino der Toten 59.6 over 145 s (56.5). Before the sound fix: Operation 40 57.9, Nuketown with six bots 59.3 |
| AYN Thor (Snapdragon 8 Gen 2, Adreno 740, 120 Hz) | **yes, but not since the sound fix** | Without sound: Operation 40 109.5 FPS, Kino der Toten 116.0, Nuketown with six bots 113.7. Not measured again with sound |
| Any other Snapdragon (Adreno 6xx, 7xx, 8xx) | no | Unknown |
| Mali, Xclipse, PowerVR | no | Unknown |

## What works

Measured on 28 November 2026 with the app's defaults, a test build of this
version set up from the disc image on each phone, driven by a scripted
controller. "PC" is the same code built for Windows.

| | | Seen |
|---|---|---|
| Sound | ✅ | Flip 2: a frame of sound for every one asked for (112,519 in 600 s, 30 dropped). Earlier builds of this port were silent |
| Campaign: the menus, New Game, Operation 40 | ✅ | Thor and Flip 2 (before the sound fix) |
| Campaign: a level's end into the next | ✅ | Flip 2 and PC: U.S.D.D. played to its end, Executive Order loaded by itself and played |
| Saves, Resume Game | ✅ | PC only: the save written, Resume Game loads it |
| Zombies: Kino der Toten | ✅ | Flip 2: 500 to 1,860 points at 59.6 FPS. PC: a wall weapon bought, round 6 |
| Zombies: "Five" | ⚠️ | PC only: 500 to 3,520 points with a test command that kept the player alive |
| Zombies: Dead Ops Arcade | ⚠️ | PC only: the first round completed |
| Multiplayer with bots (the game's own, from **BOTS**) | ✅ | Thor and Flip 2 (before the sound fix): Team Deathmatch on Nuketown with six bots |
| Split Screen, System Link | ⚠️ | PC only: a Split Screen match and a System Link match start and play |
| Setting up from the disc image in the app | ⚠️ | Thor and Flip 2: the disc found and accepted, "Ready to play", with game code built on a PC. The app's own build on the phone was not run |

## Known limits

This is a first release. What has **not** been shown:

- **The app's own build of the game on a phone was never run for this
  game.** Every test so far used game code built on a PC by `setup`. The
  same build works for the other four ports; for this one it is unproven,
  and its time is unknown.
- **The AYN Thor was not run again since sound works**, and the project's
  visual checks (flicker, missing ground, black frames) were not run on
  either phone.
- **No level was played from start to finish by a person.** One short level
  was played to its end by a script; most of the fifteen were never opened.
- **"Five" and Dead Ops Arcade were only played on a PC**, never on a phone.
- **The game's opening movie plays for about a minute** before Zombies or a
  bots match starts from the app's entries; press Start to skip it.
- **A level started over an existing save asks "Save Device Selected"**:
  choose Retry Save.
- **No Xbox LIVE, no title update, no map packs or later Zombies maps.**
  Online play between two devices was not tried.
- **No performance reports** from this game yet, opt-in or otherwise.
- **Only two devices have run it.** Anything that is not a Snapdragon with an
  Adreno GPU may not start at all.

What has been checked and what is open, in detail:
[docs/BO1-BRINGUP.md](docs/BO1-BRINGUP.md).

## Graphics settings and touch controls

**Settings → Graphics** has the same five presets as the other ports
(Automatic, Battery saver, Balanced, Best looking, Custom) and an
**Advanced…** page; in a game, **Menu → Graphics** has the same. No
controller is needed: the stick at the bottom left moves, dragging on the
right half of the screen looks, and **Menu → Edit controls** moves, resizes
or hides any button ([docs/android.md](docs/android.md#looking-by-touch)).
The touch controls were not tried in this game.

## Troubleshooting

| Problem | What to do |
|---|---|
| "This is …, but not a version of the disc this app supports" | The `.iso` is not the USA/Europe disc this port was made for |
| "Your .iso file is not where it was" | The SD card is out, or the `.iso` was moved: put it back, or tap the large button and pick it again |
| The build stopped or failed | Tap **Retry**: what was done is kept. If it fails again, tap **Share log** and attach the file to an issue |
| Black screen | Within half a minute the app says why: try the other driver it offers and send **Share log** |

<details>
<summary><b>For developers</b></summary>

This is the same code as [mw3-recomp](https://github.com/yassinsolim/mw3-recomp);
the repositories differ only in which app their releases carry.

- How it works: [docs/BO1-BRINGUP.md](docs/BO1-BRINGUP.md),
  [docs/ANDROID-ARCHITECTURE.md](docs/ANDROID-ARCHITECTURE.md),
  [docs/runtime.md](docs/runtime.md), [docs/rendering.md](docs/rendering.md).
- Building on a PC: `setup\setup.cmd -Game bo1` (Windows, 4 min 16 s with
  the recompiled code there) or `bash setup/setup.sh --game bo1` (Linux;
  5 min 26 s from a fresh clone under WSL). `-Build pc` was not tried.
- The app and the game code are two packages, checked against each other when
  the game starts: [docs/game-library.md](docs/game-library.md). The app
  carries no game code; `tools/check_runtime_apk.py` refuses one that does.
- Releasing: [docs/android-releases.md](docs/android-releases.md). Changes:
  [CHANGELOG.md](CHANGELOG.md).
- `tools/check_no_game_files.py` refuses commits that carry game data. Never
  commit or publish anything from `bo1/`, `ppc_*/`, `out/` or a build folder.

</details>

## Credits

The same as [mw3-recomp's](https://github.com/yassinsolim/mw3-recomp#credits):
[mw2-recompiled](https://github.com/PaulCombal/mw2-recompiled),
mw2-android and [flavinxs0/mw2-android](https://github.com/flavinxs0/mw2-android),
[XenonRecomp](https://github.com/hedge-dev/XenonRecomp),
[Xenia](https://github.com/xenia-project/xenia), [LLVM](https://github.com/llvm/llvm-project),
[libadrenotools](https://github.com/bylaws/libadrenotools) and
[Mesa Turnip](https://gitlab.freedesktop.org/mesa/mesa). A Windows
recompilation of this game exists,
[LucioXerus/bo1-recomp](https://github.com/LucioXerus/bo1-recomp); its README
was read for facts and no code was copied. Licences: [THIRD_PARTY.md](THIRD_PARTY.md).

## Licence

The code in this repository is licensed under the
[GNU General Public License v3.0 only](LICENSE), as the projects it derives
from are. Third-party components keep their own licences
([THIRD_PARTY.md](THIRD_PARTY.md)).

## Disclaimer

This is an unofficial fan project. It is not affiliated with, endorsed by or
sponsored by Activision, Treyarch or Microsoft. *Call of Duty* and *Call of
Duty: Black Ops* are trademarks of Activision Publishing, Inc.; *Xbox 360*
and *Xbox LIVE* are trademarks of Microsoft. No game content is distributed
here: you need your own legally obtained copy of the game, and what you build
from it is for your own use only.

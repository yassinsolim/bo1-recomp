# Call of Duty: Black Ops: bring-up

Treyarch's game of 2010, the engine after World at War's
([WAW-BRINGUP.md](WAW-BRINGUP.md)). This is the log of what was found, what
was done and what has been seen to work. A statement is **verified** (run,
with what was seen), **derived** (read out of the executable, not run) or
**open**. On Windows the campaign saves, continues and loads a second level,
and Kino der Toten is played from the launcher's level to its third round;
the multiplayer plays a Split Screen and a System Link match and one with the
title's own bots. The app was built by setup and ran on the AYN Thor before
the multiplayer's fixes, and has not been built since; the Retroid Pocket
Flip 2 was not reached.

Nothing from the disc is in the repository: `bo1/`, `ppc_bo1/`, `ppc_bo1_mp/`
and the switch tables are git-ignored (`tools/check_no_game_files.py`).
Evidence is in `C:\Users\solim\mw3-android-work\private-captures\bo1\`.

## The disc

`Call of Duty - Black Ops (USA, Europe).iso`, 7,838,695,424 bytes (SHA-256
`fd59bc11...a95479`, as `SHA256SUMS.txt` beside it has it; not hashed again
here), read with `tools/xdvdfs.py` and never written to. The XDVDFS
partition starts at `0xFD90000`; the root directory is at sector 7631.

| | |
|---|---|
| Files | 98 in 7.27 GB, all in the root but the two of `$SystemUpdate` |
| Fastfiles (`.ff`) | 48, 2.61 GB: `code_post_gfx`, `common`, `frontend`, `ui_mp` and their kin; 15 campaign levels (`cuba`, `vorkuta`, `pentagon`, `flashpoint`, `khe_sanh`, `hue_city`, `kowloon`, `creek_1`, `river`, `wmd_sr71`, `wmd`, `pow`, `fullahead`, `rebirth`, `int_escape`, `underwaterbase`, with `outro`); **`zombie_theater`** (Kino der Toten), **`zombie_pentagon`** ("Five") and `zombietron` (Dead Ops Arcade); 14 multiplayer maps (`mp_array` to `mp_villa`) |
| Image packs | `images.pak` (2.35 GB) and `images_low.pak`: the streamed textures |
| Sound | `snd.all.pak`, `snd.english.pak` (1.11 GB) |
| Movies | 39 `.bik`, 1.11 GB |
| Executables | `default.xex` (8,245,248 bytes) and `default_mp.xex` (8,802,304 bytes) |

| | `default.xex` | `default_mp.xex` |
|---|---|---|
| Original name | `CoD.exe` | `CoDMP.exe` |
| SHA-256 | `6027bd4fa4edc750fc60f544ef51feca766290f8a2785e91ebdda6368f281851` | `b76de77a5b29994579f01d8bfd1f14bc902505dff366ced150851a0c8a7b17f5` |
| Title id | `41560855` | `41560855` |
| Media id | `cfd2e6184386829ec2e590870aeb2159` | the same |
| Version, base version | `00000003`, `00000003` | the same |
| Image base, size | `82000000`, `2070000` | `82000000`, `25F0000` |
| Entry point | `824DBDB8` | `82536390` |
| `.text` | `82120000`, `4F2CC0` bytes | `82130000`, `555340` bytes |
| Compression, encryption | raw blocks, retail key | the same |
| Static libraries (XDK 2.0.11626.64) | XMP, D3D9, D3DX9, XGRAPHC, XPARTY, XAPILIB, XBOXKRNL, XHV2, XAPOBA, XAUDIO2, XAUD, XMCORE, XNET, XONLINE, LIBCPMT | the same with D3D9LTCG and THASH |
| Imports | `xam.xex`, `xboxkrnl.exe`: 255 functions | 265 |

It is the disc's own build, no title update. The campaign, Kino der Toten,
"Five", Dead Ops Arcade and fourteen multiplayer maps are on the disc and
need no update to start (the first three **verified** to load or start
below; "Five", Dead Ops Arcade and the multiplayer's maps **derived** from
the listing). The later zombie maps (Ascension, Call of the Dead, Shangri-La,
Moon, the Rezurrection maps) and the map packs came as downloads that need a
title update. **Open**: none of that was looked at.

A public Windows recompilation exists, LucioXerus/bo1-recomp
(<https://github.com/LucioXerus/bo1-recomp>, MIT, ReXGlue). Its README was
read for facts and nothing of it was copied: it recompiles the executables
as **title update 11** makes them (19,554 functions for the campaign and
Zombies, 21,820 for the multiplayer), where this bring-up uses the disc's.

## Recompiling

XenonRecomp at the pinned commit `ddd128bc` with `patches/xenonrecomp-mw2.patch`
(the checkout World at War's bring-up built: the patch applies to it in
reverse cleanly), `config/BO1.toml` and `config/BO1MP.toml`,
`MW2_TITLE=bo1` / `bo1mp` (`tools/title.py`), executables in `bo1/tu0/`.
**Verified** on this PC:

| | campaign and Zombies | multiplayer |
|---|---|---|
| Jump tables | 190 (189 from XenonAnalyse, 1 from `tools/intext_switch_tables.py`) | 207 (206 and 1) |
| Source files written | 116 | 125 |
| Switch-case errors, first run | 561 at 28 sites | 570 at 28 sites |
| Leaf-function extents (`tools/fixbounds.py`) | 28, and 1 from `tools/ctr_branch_extents.py` | 28 |
| Switch-case errors now | 0 | 0 |
| Instructions stepped over (`tools/extra_instructions.py`) | 8: `lvehx` 4, `bdnzt` 2, `vaddsws` 2 | the same 8 |
| Kernel imports left as logging stubs | 35 of 255 | 44 of 265 |

- The eight register helpers, `setjmp` and `longjmp` were found by
  `tools/port_hooks.py --version tu0` from MW2's disc executable: each
  matches once with MW2's size.
- The two words in front of a function with an exception handler are data
  (`invalid_instructions`, as World at War's configuration has them).
- The three kinds of instruction the recompiler has no case for are ones the
  runtime already has functions for (`runtime/recomp/ppc_extra_instructions.cpp`,
  now compiled for this title too).
- The campaign has one leaf function whose counting branches reach past its
  first `blr` (sub_82417118): without its extent the tree did not compile.

Both link for Windows (llvm-mingw): `bo1.exe` and `bo1mp.exe`.

## The title blocks (`runtime/title.h`, `BO1_TITLE`, `BO1_TITLE_MP`)

Built as World at War is: `MW3_TITLE` beside `BO1_TITLE` (`CMakeLists.txt`,
`MW2_IS_BO1`). Each entry was found in these executables and the comments
there say how: `T_Com_Error`, `T_Cbuf_AddText`, `T_D3D_Present`,
`T_D3D_ArenaWait`, the device offsets (the present interval at 13808, the
progress block at 10896) and the three kernel data imports. No `Com_Printf`
was found: nothing in either executable has its shape and callers.

What the runtime needed beside the table:

- **`getCompTexLOD`** (`runtime/gpu/vulkan/shader_translator.cpp`, every
  title): fetch opcode 17, the level of detail a texture's coordinates pick,
  now `OpImageQueryLod`'s unclamped level in a pixel shader and 0 in a vertex
  shader. Eight of the campaign's pixel shaders use it; untranslated, their
  draws were skipped (1,880,843 in a 130 s run) and Operation 40 was black
  with a few props. **Verified** for this title. For the others: the three
  changed places are reached by fetch opcode 17 alone, and the translator
  before and after (built side by side, every device mode of each shader)
  wrote the same SPIR-V, word for word, for every shader at hand:
  Advanced Warfare's campaign 280 shaders (5,304 translations), Call of
  Duty 4's multiplayer 176 (2,328), Modern Warfare 2's multiplayer menu 9
  (96) and World at War's start 8 (88), from `MW2_DUMP_SHADERS`. No log of
  another title kept here names opcode 17 (Advanced Warfare's name `depth
  export 61` only). **Open**: Modern Warfare 3 and Black Ops III had no
  game folder on this PC and were not dumped; no title's frames were
  compared.
- **Reservations at multiples of 64 KB** (`runtime/kernel/memory.cpp`,
  `NtAllocateVirtualMemory`, this title only): see the first fault below.
- **The streamed images' moves** (`runtime/image_move.cpp`,
  `T_Image_FlushMoveQueue`): this engine queues its GPU memory-export copies,
  twelve bytes each in a ring of 2048, and one function draws all that wait.
  The hook reads the queue and has each copy made at its draw, as the other
  titles' are. Without it the frontend's walls and a level's models were
  coloured noise; with it a 150 s run of Kino der Toten moved 1,382 blocks,
  every one at its own draw.
- The kernel's variables, the link that reads as up for the multiplayer and
  the heap at `86000000` are taken from the earlier titles' settings
  (**derived**: none was tried without).

## What has been seen to work

### Windows (`bo1.exe game\default.xex game`, RTX 5080)

| | State | Evidence |
|---|---|---|
| Starts on the first run; the Treyarch and Activision movies | **verified** | `pc-first-boot-intro-sheet.png`, `pc-first-boot.log` |
| The first-run screens (brightness, sound, safe area, graphic content), the main menu (Campaign, Multiplayer, Zombies, Options), Campaign's New Game, Mission Select, Intel; 58 to 60 presents a second | **verified** | `pc-main-menu-sheet.png`, `pc-main-menu.png`, `pc-main-menu.log` |
| Resume Game from the menu loads the save and Operation 40 (`cuba`): the briefing movie, then the bar scene drawn right | **verified** | `pc-cuba-resume-bar-sheet.png` |
| Resume Game (the continue) after the fix below: Operation 40's bar, then in play five minutes in (the pad walks), no stall; from there the console's `devmap vorkuta` loads the second level ("Escape Vorkuta, Step 1: Secure the keys", the fight drawn right) and its save is written; 60 presents a second | **verified**; the level's own end into the next was not played (`changelevel` is no console command here) | `pc-cuba-continue-after-fix-sheet.png`, `pc-cuba-play-5min-after-fix-sheet.png`, `pc-vorkuta-from-cuba-sheet.png`, `pc-save-continue-vorkuta.log` |
| A new save from `devmap cuba`, 420 s | **verified**: no stall, 58 to 60 presents a second (before the fix four runs of six stalled, between 90 and 300 s) |
| Zombies, Kino der Toten from the launcher's level (`MW2_CONTENT_LEVEL=zombie_theater`): the title starts the map by itself 23 s in. With `god` sent once the player has spawned ("godmode ON"; sent while the level loads it does nothing, which is why it "did not help" before) and the knife (`rthumb`), rounds 1, 2 and 3 were played: the round marks read II, then III, the points 500, 1290, 1430, 2130, 2190 (a barrier rebuilt) | **verified**: rounds 2 and 3. **Open**: no purchase (Quick Revive stands lit in the lobby at 500; the run that walked to it was ended by the test harness); the level is far darker than it should be, frames were read brightened three times | `pc-zombies-kino-round3-god-sheet.png`, `pc-zombies-kino-rounds.log` |
| Zombies from the main menu's entry, "Five", Dead Ops Arcade | **open**: not run |
| Multiplayer: the menu (Xbox LIVE, Local, Options, Main Menu), Local's Split Screen and System Link, the notice before System Link and its list of matches; Split Screen's Start Match loads Array (Team Deathmatch) and the player spawns; from System Link's screen `devmap mp_nuked` loads Nuketown: Choose a Team, a class, the player spawns, walks, turns and fires (30/90 to 9/90), the scoreboard; 58 to 60 presents a second | **verified**. What was missing: the console never starts this executable first, the campaign's `startMultiplayer` does, leaving 992 bytes of launch data (a 9 first, a 1 last; read out of a campaign run, `MW2_LAUNCH_DATA`). Without them the title takes no controller for its player (the menu's entries could not be chosen, `XBOXLIVE_MUSTLOGIN` from sub_82255C10). A start without launch data is now given them (`XamLoaderGetLaunchData`, `runtime/kernel/misc.cpp`). Then Nuketown ended in "Out of memory" and a restart of the title: its 422 MB pool (sub_823EAEE8) asks `MmQueryAddressProtect` as Call of Duty 4's does and is now answered the same way (`runtime/kernel/memory.cpp`) | `pc-mp-nuketown-systemlink-bots-sheet.png`, `pc-mp-nuketown-systemlink-bots.log` |
| Multiplayer bots: the title's own (Combat Training's), `MW2_BOTS=<n>` (`runtime/bo1_bots.cpp`, with `MW2_BOT_SKILL`, `MW2_BOT_TEAMS`, the level from `MW2_CONTENT_LEVEL` or Nuketown): the match is started from the console's lines as the title starts (`xblive_basictraining 1`, `bot_friends`, `bot_enemies`, `bot_difficulty`, `systemlink 1`, `makeLocalClientActive`, `map`). `MW2_BOTS=7`: Nuketown, three bots with the player and four against ([3arc] names), they move and kill (a killcam of the player's death, the scoreboard 300 to 100) | **verified** on Windows. A match from Split Screen's menu has no bots whatever the dvars say. The app's Bots entry is switched on for this title (`Title.hasBots`), **not built or run** | `pc-mp-bots-launcher-sheet.png`, `pc-mp-bots-launcher.log` |
| Sound | **open**: this PC had no playback device |

### Known faults, in order of weight

1. **The campaign stalled after a save: fixed.** The job queue's free nodes
   come from an 8 MB bump heap ("TL_MemAlloc support", sub_82342230), whose
   header lies at the start of the memory the title reserves. Half a second
   into the start the header's first word, the kind of heap (0), was 3:
   every later allocation went to another kind's function and came back
   empty, and the first time the queue's 160 free nodes ran out (90 to 300 s
   into a level) its threads span in sub_82546210 for ever. The reservation
   was at a multiple of 4 KB (`862A4000`); at a multiple of 64 KB, as the
   console makes them, the word stays 0 (`runtime/kernel/memory.cpp`, for
   this title only). **Verified**: the rows above. **Open**: what wrote the
   3 was not found (not the job system's start, sub_823A1348, nor the
   functions after the 3.6 MB block is handed to sub_82549910).
   **Root cause, verified** with a write watch on the word (the reservation put
   back at 4 KB, the page read-only, each write single-stepped;
   `pc-heap-header-watchpoint.txt`): the writers are the console library's own
   heap, sub_824D2E68 and sub_824D2530, called under the title's allocator
   sub_8239D790 on the main thread. That heap's 512 KB reservation at
   `86224000` ended at `862A4000`, exactly where the job heap's began, and it
   wrote its blocks' headers there (FB, E2, 9F, 05 at `862A4002`). It counts
   on the kernel's 64 KB: the fault was this runtime's answer, and the 64 KB
   is the fix, not a way round. **Open**: the other titles still reserve at
   4 KB, with the same library heap in them; none was examined.
2. **Fetch opcodes 25 and 26** (setGradientH, setGradientV: the gradients a
   later fetch uses) are translated (`shader_translator.cpp`: two variables
   in a program that has either, and `Grad` on the fetches that ask for the
   registers'). Old and new translators, every device mode, on every shader
   the fastfiles hold (`tools/extract_shaders.py`'s search): Modern Warfare
   2, 48,736 shaders (736,792 translations), 2 differ; Call of Duty 4, 7,441
   (108,776), none differs; World at War, 8,666 (122,400), 11 differ; Black
   Ops' 453 from a Kino run, none. Every one that differs failed before
   with "fetch opcode 25" or 26 and translates now; no other line changed.
   Black Ops' logs named opcode 25 at the menu, in Nuketown and in the
   campaign before, and the bots' Nuketown run after names none. **Open**:
   Modern Warfare 3's fastfiles did not open with that search (no zlib
   stream where the others have one) and Advanced Warfare and Black Ops III
   were not dumped again; no frame was compared side by side; the new
   modules were not put through spirv-val or a driver beyond the run above.
3. **A level started with `devmap` over an existing profile asks "Save Device
   Selected: Retry Save / Resume without saving / Quit without saving"**
   after a notice that saves overwrite. Not seen on the menu's Resume Game.
4. **One run of Kino der Toten ended without a word.** Seen twice more here
   and explained for those two: the test's shell ended, and took the game it
   had started with it. The same lines with the game as the shell's own job
   ran to their end.

### `setup\setup.cmd -Game bo1`, `setup/setup.sh --game bo1`

**Verified** for Windows' PowerShell: `setup\setup.ps1 -Game bo1 -Iso ...
-Build android -Dev -Suffix .bo1` checks both executables, recompiles (116
and 125 files, 190 and 207 jump tables, 8 errors each as expected), builds
both game libraries and the app, and with `-Install -PushIso -Device`
installs them and copies the disc image (4 min 30 s the first time, 2 min
41 s of it the copy). **Open**: `setup.sh` and `-Build pc` were not run.

### Android (`com.bo1.recomp`, the `bo1` flavour)

Built: the flavour, its resources in fourteen languages, the kit's entry,
both libraries; `config/abi/bo1` and `bo1mp` are recorded (bo1
`0f43188b5e31`, bo1mp `0922943fb3ce`). The launcher's Zombies entry starts
Kino der Toten (`zombie_theater`) through the campaign's executable; there
are no Bots.

| | AYN Thor | Retroid Pocket Flip 2 |
|---|---|---|
| The first-run screens and the campaign's menu | **verified** (`thor-menu-sheet.png`) | not run |
| Operation 40 (`devmap cuba`): the bar, then in play | **verified**: 110.3 frames a second over 130 s of play, the slowest two seconds 76.9 (`thor-cuba-sheet.png`, `thor-cuba.log`) | not run |
| Kino der Toten from the launcher's level | **verified**: 115.6 frames a second over 74 s of play, the slowest two seconds 93.6; the zombies killed the player (Game Over) (`thor-kino-sheet.png`, `thor-kino.log`) | not run |

The Thor's runs were started as the visual checks start one (the two
executables and the preferences put there, the image in Download), not
through the app's own setup screens. The Flip 2 was held by the release
gate until this bring-up stopped.

## Open, in order

1. The app: build it with these changes (`setup.ps1 -Game bo1 -Build
   android`; the ABI records may want making again), then both phones through
   the app's own setup, a System Link match and the Bots entry there.
2. Zombies: a purchase (Quick Revive in the lobby), "Five", Dead Ops Arcade;
   why Kino is so dark.
3. Modern Warfare 3's, Advanced Warfare's and Black Ops III's shaders through
   both translators; the gradient fetches' frames beside the console's.
4. Xbox LIVE's menu (a profile on Live, `MW2_LIVE`), two machines on System
   Link, hosting from the title's own menus with bots.
5. `T_R_VideoSizes` (this engine keeps the sizes in a global, 16-bit) for the
   phones' frame sizes; Bink's three; the title update and the downloads.

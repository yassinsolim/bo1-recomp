# Call of Duty: Black Ops: bring-up

Treyarch's game of 2010, the engine after World at War's
([WAW-BRINGUP.md](WAW-BRINGUP.md)). This is the log of what was found, what
was done and what has been seen to work. A statement is **verified** (run,
with what was seen), **derived** (read out of the executable, not run) or
**open**. On Windows the campaign saves, continues and loads a second level,
and Kino der Toten is played from the launcher's level; the app is built by
setup and ran on the AYN Thor. The multiplayer stops at its menu, and the
Retroid Pocket Flip 2 was not reached.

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
| Zombies, Kino der Toten from the launcher's level (`MW2_CONTENT_LEVEL=zombie_theater`, no pad): the title starts the map by itself 23 s in. Zombies come, hit and kill the player (Game Over, "You Survived 1 Round", the game starts again); with the knife and a turning pad the points went 500, 890, 1020 with bodies on the floor and an Insta-Kill picked up | **verified**: kills. **Open**: a second round and a purchase were not reached (`god` and `demigod` did not keep the player alive) | `pc-zombies-kino-kills-sheet.png`, `pc-zombies-kino-launcher-level.log` |
| Zombies from the main menu's entry, "Five", Dead Ops Arcade | **open**: not run |
| Multiplayer alone: the menu at 58 to 60 presents a second (Xbox LIVE, Local, Options, Main Menu) | **verified** that far. **Open**: Xbox LIVE and Local cannot be chosen (the cursor passes over them), and `devmap mp_nuked` ends in `Com_Error: XBOXLIVE_MUSTLOGIN` from sub_82255C10: the local client's entry in the table at `830F2E00` has not its first bit (sub_8234A698); `xsigninlocal` did not set it. The dvars `bot_enemies`, `bot_friends`, `bot_difficulty` and the test client's connect line are in the image, untried | `pc-mp-menu-sheet.png` |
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
2. **Pixel shaders with fetch opcode 25** (the horizontal gradients for a
   later fetch) are not translated: the campaign's and Kino's logs name it
   (24 lines in the logs kept), and those shaders' draws are skipped. **Open**.
3. **A level started with `devmap` over an existing profile asks "Save Device
   Selected: Retry Save / Resume without saving / Quit without saving"**
   after a notice that saves overwrite. Not seen on the menu's Resume Game.
4. **One run of Kino der Toten ended without a word** as the pad began to
   move, the log file's last lines lost with it; the same script with the
   log on the console ran its 150 s. Not reproduced.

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

1. The multiplayer's local client (above): what marks it signed in, then a
   System Link match and the title's own bots (`bot_enemies`).
2. The Retroid Pocket Flip 2 (the image on its memory card), and the app's
   own setup on both phones.
3. Zombies: a second round and a purchase, "Five", Dead Ops Arcade.
4. Fetch opcode 25; what wrote the heap's header.
5. Modern Warfare 3's and Black Ops III's shaders through both translators.
6. `T_R_VideoSizes` (this engine keeps the sizes in a global, 16-bit) for the
   phones' frame sizes; Bink's three; the title update and the downloads.

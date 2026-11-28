# Call of Duty: Black Ops: bring-up

Treyarch's game of 2010, the engine after World at War's
([WAW-BRINGUP.md](WAW-BRINGUP.md)). This is the log of what was found, what
was done and what has been seen to work. A statement is **verified** (run,
with what was seen), **derived** (read out of the executable, not run) or
**open**. The bring-up stopped early: the Windows campaign and Zombies start
and draw, and most of the rest is open.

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
  with a few props. **Verified** for this title only; the other titles'
  shaders that used it were not drawn before either, and none was run again.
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
| Operation 40 past its opening | **open**: see the stall below; the pad's walking and firing in it was not seen |
| Zombies, Kino der Toten (`MW2_CONSOLE="30:devmap zombie_theater"`): the loading screen, the teleport, Round 1, 500 points, the pistol at 8/32; a 150 s run with a scripted pad held 59 to 60 presents a second in the map, with one stub reached (`XCustomSetAction`) and no fault | **verified** as far as that: no zombie was seen killed and the points did not change | `pc-zombies-kino-start-sheet.png`, `pc-zombies-kino.log` |
| Zombies from the main menu's entry, "Five", Dead Ops Arcade | **open**: not run |
| Multiplayer | **open**: `bo1mp.exe` was run once, while a campaign run had the screen: it swapped 154 frames in 40 s and none reached its window. Not run again alone, so nothing is known of it |
| Sound | **open**: this PC had no playback device |

### Known faults, in order of weight

1. **The campaign stalls after a save.** Seen three times: the title stops
   swapping frames, with every guest thread in its job queue's allocation
   (sub_82546210 from sub_82546470, the queue's add) and the allocator's
   failure print (sub_825431F8): the job queue's 8 MB heap ("TL_MemAlloc
   support", sub_82342230) has run out. The queue normally adds about a
   million jobs a second, re-queued render jobs, without growing. The three:
   after `devmap cuba` wrote a new save; after Resume Game, 45 s into the
   level; after "Retry Save" on the dialog below, where the process was gone
   rather than stalled. With "Resume without saving" a 200 s run of the
   level never stalled. Not explained (`pc-cuba-resume-stall.log`,
   `pc-cuba-stall-backtraces.txt`).
2. **A level started with `devmap` over an existing profile asks "Save Device
   Selected: Retry Save / Resume without saving / Quit without saving"**
   after a notice that saves overwrite. Not seen on the menu's Resume Game.
3. **One run of Kino der Toten ended without a word** as the pad began to
   move, the log file's last lines lost with it; the same script with the
   log on the console ran its 150 s. Not reproduced.

### `setup\setup.cmd -Game bo1`, `setup/setup.sh --game bo1`

Both have the game's entries (the counts above). **Open**: neither was run;
the builds here were made by hand with the same commands.

### Android (`com.bo1.recomp`, the `bo1` flavour)

Written and **not built**: the flavour, its resources in fourteen languages,
the kit's entry (`kitGames`, the two hashes above), the multiplayer's
library in `cmake/android.cmake`. The launcher has no Zombies entry and no
Bots for it. `config/abi/bo1` and `bo1mp` are **not recorded** (the Android
configure records them), so the app's build fails until they are. No phone
was asked for and nothing was run on one.

## Open, in order

1. The stall after a save (above): which job fills the queue's heap.
2. The multiplayer alone: first frames, a System Link match, bots (IW's test
   clients: two of the multiplayer's entries match Modern Warfare 3's).
3. The campaign played: Operation 40 past the bar, a second level.
4. Zombies played (kills, points, a door), "Five", and the launcher's entry
   (`MW2_CONTENT_LEVEL`, as `runtime/waw_zombies.cpp` does for World at War).
5. `setup.ps1 -Game bo1`, the ABI records, the app, then the Retroid Pocket
   Flip 2 and the AYN Thor.
6. `T_R_VideoSizes` (this engine keeps the sizes in a global, 16-bit) for the
   phones' frame sizes; Bink's three; the title update and the downloads.

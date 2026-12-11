# Engine breakdown: Ultima IV (MS-DOS, AVATAR.EXE, TITLE.EXE and CGA.DRV)

How the PC version of Ultima IV works as a piece of software: the build and the three binaries,
boot, the loops and their timing, memory, the world and its maps, the graphics drivers, keyboard,
sound, files, talk, monster movement and the random numbers. The source is ergonomy_joe's
decompilation, made readable on this branch: Microsoft C 4.00 and MASM in `SRC/` (the game,
`AVATAR.EXE`), `SRC-TITLE/` (the title and character creation, `TITLE.EXE`) and `SRC-DRV/` (the
CGA driver, `CGA.DRV`). All three rebuild byte for byte ([../README.md](../README.md)).

The rules of the game (formulas, odds, prices, quests) are in [MECHANICS.md](MECHANICS.md) and are
linked, not repeated. The probable bugs are in [../FINDINGS.md](../FINDINGS.md), what the readable
pass taught in [LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md), and the CGA driver and the
unreversed EGA and Tandy drivers in [../SRC-DRV/README.md](../SRC-DRV/README.md).

**Nothing in this document was checked in the running game.** The repository's docs report no
play either: what was run is the build, in a headless DOSBox, compared by SHA-1 with
`tools/build.sha1` and, with `--gog`, with the GOG files ([../README.md](../README.md) "Checking that
nothing changed"; [LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md) section 1). MECHANICS.md is
also read from the code, "not from the manual or from play". Everything below is read from the
source.

Conventions:
- A citation is `FILE` `Function` with the original address the source writes in front of every
  definition (`U4_MAIN.C` `main` C_191E). C addresses are offsets in the program's code segment;
  `D_xxxx` are DS offsets. Addresses in `SRC-DRV/` are offsets in CGA.DRV, and addresses in
  `SRC-TITLE/` belong to TITLE.EXE. `tools/rename_map.json` maps old placeholder names to the new
  ones.
- **(inferred)** marks a conclusion drawn from the code but not stated in it or in the repository's
  docs. **(outside knowledge)** marks a claim that rests on facts outside this repository, mostly
  what a BIOS or DOS service does; it is rare.
- Hex numbers are written as in the source (`0x1f` in C, `1Fh` in assembly).
- `GraphicsType` is 1 for CGA, 2 for EGA, 3 for Tandy, -1 for none (`U4_INIT.C` `GameInit`).

---

## 1. Program structure & build

### Three binaries and a launcher

| file | built from | role |
|---|---|---|
| `TITLE.EXE` | `SRC-TITLE/` | title sequence, menu, "Initiate New Game" (story, gypsy, party creation); exits with a code |
| `AVATAR.EXE` | `SRC/` | the game itself |
| `CGA.DRV` | `SRC-DRV/CGA_DRV.ASM` | AVATAR's graphics routines for CGA, loaded at run time |
| `EGA.DRV`, `TANDY.DRV` | not reversed | the same hooks for EGA and Tandy (`SRC-DRV/README.md`) |

TITLE.EXE links all three graphics versions of its own routines; only AVATAR.EXE loads a driver
(`SRC-DRV/README.md`). The two programs pass control through exit codes and a command line:
TITLE's `main` (C_0EAA) exits with `'0'` or `'1'` (one or two drives) on "Journey Onward", and
`NewGame` (C_3030) exits with the player drive's letter after writing the new party. AVATAR's
`GameInit` (C_C51C) reads a command line such as `C 1` from the PSP (graphics letter, then `0`, `1`
or a drive letter `A`-`P`) and, when no party was formed, asks for the PROGRAM disk with
`TITLE.EXE` on it and exits with code 4. The program that turns those exit codes into AVATAR's
command line and runs TITLE again is not in the repository **(inferred:** a batch file or loader
on the game disk; see section 18**)**.

### Build chain

| step | tool | what it does | evidence |
|---|---|---|---|
| compile | Microsoft C 4.00, `/Ox /Zp /Gc`, plus `/J` (unsigned char) for some files | one object per C file | `SRC/MAKEFILE`, `SRC-TITLE/DOIT.BAT` |
| assemble | MASM 3.00 `/Mx` | the `.ASM` modules | same |
| link | LINK 3.51 (from MSC 4.00) | AVATAR from `SRC/U4.RSP`; TITLE from the LINK line of `DOIT.BAT` with the library's `binmode` | LESSONS section 1, `DOIT.BAT` |
| post-link | `tools/postlink.py` | drops the all-zero `C_COMMON` from the image, EXEPACK (reimplemented), GOG's stub for AVATAR, UNP header and the `AskForDisk` patch for TITLE | `tools/postlink.py` docstring |
| driver | MASM 3.00, LINK, EXE2BIN-style header strip | `CGA.DRV`, identical to the shipped file | `SRC-DRV/README.md` |
| check | `tools/dosbuild.py` | headless DOSBox build, SHA-1 against `tools/build.sha1` (before EXEPACK), or against the GOG files with `--gog` | `tools/dosbuild.py` docstring |

Functions use the pascal calling convention unless declared `cdecl` (`U4.H` comment "pascal
functions restore the stack by themselves"; `u_delay`, `dalloc`, the `Gra_*` hooks that take
arguments are `cdecl`); that `/Gc` is the switch that makes pascal the default is **outside
knowledge**. The
original recipes are kept: `SRC/MAKEFILE` (run through Turbo C 2.0's MAKE by `SRC/DOIT.BAT`)
packs with EXEPACK and unpacks with UNP, then compares with `fc /b`. The Microsoft C library is
linked from the compiler's own files and is not in the repository (`tools/progress.py`
docstring).

What the matched build constrains (all in [LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md)):
local variable names decide stack slots (11 hash buckets), uninitialised statics keep address
names behind `#define` aliases (`U4_TALK.C` `TalkStrings` for `D_8CCE`), MASM 3.00 cannot emit
the short `83h` forms that the driver uses, so five instructions are `db` (`SRC-DRV/README.md`),
and the sources stay CRLF and ASCII.

### AVATAR.EXE modules, in link order

Address ranges are from the first function of each module to the next one (`SRC/U4.RSP`, the
`/*C_xxxx*/` markers).

| # | module | code | role |
|---|---|---|---|
| 1 | `ERRMSG.C` | (data) | the two critical-error messages, `D_0036`, `D_005E` |
| 2 | `LOW.ASM` | 0010-01E0 | start-up: equipment word, video mode, Tandy block, seeds, speed calibration, adapter detection |
| 3 | `U4_USE.C` | 01E1-0811 | U)se: stones, keys, bell, book, candle, horn, wheel, skull |
| 4 | `U4_FILE.C` | 0812-095D | `Console`, `Load`, `Save` |
| 5 | `U4_UTIL.C` | 095E-16CC | text output, status area, prompts, karma, food, MP, party death |
| 6 | `UTIL2.ASM` | 16CD-191D | `u_delay`, the two random generators, keyboard, drives, copy check, INT 24h handler |
| 7 | `U4_MAIN.C` | 191E-1D46 | `main` (the world loop), `EndOfTurn`, the karma cheat |
| 8 | `U4_SOUND.ASM` | 1D47-1FF3 | `sound` and the 13 effects |
| 9 | `U4_MAIN2.C` | (data) | `TurnDone`, `pKarmas`, direction steps, moongates, town, dungeon and location tables |
| 10 | `U4_DOS.ASM` | 1FF4-20C0 | `dalloc`, `dfree`, `dopen`, `dlseek`, `dread`, `dwrite`, `dclose` over INT 21h |
| 11 | `U4_GRAPH.ASM` | 20C1-2398 | driver loading, the 25 `Gra_*` hook stubs, EGA interleaving |
| 12 | `U4_MAP.C` | 2399-2F7D | world map chunks and window, scrolling, moving on the map, moongates |
| 13 | `U4_END.C` | 2F7E-34E9 | the Abyss questions and the ending |
| 14 | `U4_ANIM.C` | 34EA-3E2F | `RefreshView` and everything it drives: views, line of sight, moons, wind, animation |
| 15 | `U4_EXPLO.C` | 3E30-45B4 | entering and leaving places, vehicles, doors, ladders |
| 16 | `U4_Z.C` | 45B5-4E93 | Z)tats screens |
| 17 | `U4_CSTES.C` | (data) | `Names[]` and the monster, weapon and armour tables |
| 18 | `U4_NPC.C` | 4E94-59D4 | NPC and monster movement in towns and outdoors, pirate ships, spawning |
| 19 | `U4_COMBA.C` | 59D5-636C | `COM_main`, the party's attacks, missiles |
| 20 | `U4_SPELL.C` | 636D-6F28 | the 26 spells and C)ast |
| 21 | `U4_Q_N_V.C` | 6F29-70CD | Q)uit & save, N)ew order, V)olume |
| 22 | `U4_GET.C` | 70CE-755D | chests, F)ire, I)gnite |
| 23 | `U4_LOCAT.C` | 755E-7820 | L)ocate, R)eady, W)ear |
| 24 | `U4_COMBB.C` | 7821-7C24 | whirlpool and twister, moving and exiting in combat, room triggers |
| 25 | `U4_COMBC.C` | 7C25-84D1 | starting and ending combats, combat maps, dungeon rooms, spoils |
| 26 | `U4_DNG.C` | 84D2-8A59 | `DNG_main` (the dungeon loop), dungeon end of turn and moves |
| 27 | `U4_HOLE.C` | 8A5A-8C07 | H)ole up & camp, ambush |
| 28 | `U4_MIX.C` | 8C08-8D4A | M)ix |
| 29 | `U4_SRCH.C` | 8D4B-9199 | S)earch outdoors and in towns |
| 30 | `U4_EVT.C` | 919A-93A4 | tile effects under the party |
| 31 | `U4_AI.C` | 93A5-A162 | dungeon monsters, the foes' turn in combat |
| 32 | `U4_TALK.C` | A163-A7F1 | conversation with citizens, shop dispatch, T)alk |
| 33 | `U4_3D.C` | A7F2-B72F | the dungeon's 3D view |
| 34 | `U4_SRCH2.C` | B730-B9EE | dungeon search: fountains, orbs, stones |
| 35 | `U4_PEER.C` | B9EF-C444 | gem and View maps, P)eer |
| 36 | `U4_INIT.C` | C445-C921 | `AskForDisk`, `GameInit` |
| 37 | `U4_SHOPS.C` | C922-E1FB | Hawkwind and the shops |
| 38 | `U4_LB.C` | E1FC-E6DE | Lord British |
| 39 | `U4_SHRIN.C` | E6DF- | shrines and visions |
| 40 | `U4_VAR.ASM` | (BSS) | the communal variables, `c_common`, D_9140-D_9772 |

The first address in the sources is `TimerTicks` at C_0010 in `LOW.ASM`; what lies before it,
and the C library code, is not in the repository. Three empty functions, `Unused1`-`Unused3`
(C_C445-C_C44F, `U4_INIT.C`), are never called.

### TITLE.EXE modules

Link order (`SRC-TITLE/DOIT.BAT`): `TITLE_X.C` (two animation counters), `FILE.C` (`Console`,
`Load` through a near `malloc` buffer, `Save`; C_0010-), `TITLE_0.C` (title sequence, animated
view, menu, `main`; C_019A-), `GRAPH.ASM` (all graphics routines for the three adapters behind
one dispatch, C_1186-), `BEEP.ASM`, `INFLATE.ASM` (the LZW decoder, C_21E5-), `LOW.ASM` (the same
start-up module as AVATAR's), `TITLE_1.C` (text, story, gypsy, party creation, disk prompts;
C_261D-), `UTIL2.ASM`, `VAR.ASM`, the library's `binmode`, `DATA.ASM` (the view script and
texts) and `ERRMSG.ASM`. `DATA.C` and `ERRMSG.C` are C versions of the last two, commented out
of the build in `DOIT.BAT`.

### The source as a readable listing

Every renamed definition keeps its old address in a comment (`/*C_2F7E*/WaitKeyOrTimeout()`),
so the source can be matched with a disassembly. Branches: `original` holds ergonomy_joe's
sources unchanged, `master` the readable rewrite (same bytes), `portable` a native SDL2 port
with its own docs ([../README.md](../README.md); `docs/port/PORT.md` and
`docs/port/LESSONS-PORT.md` on that branch). `forVS/` on this branch is ergonomy_joe's 2018
experiment: the game's C built by Visual Studio for Win32, with the assembly rewritten in C and a
small window wrapper; its own readme calls it experimental and slow (`forVS/readme.txt`). The
`#ifdef WIN32` blocks in `SRC/` serve it (`U4.H`, `U4_TALK.C` `TLK_Say`, the combat map loads).

---

## 2. Boot & initialization

### `LOW.ASM` `low_init` (C_0012)

| step | code | what it does |
|---|---|---|
| 1 | `INT 11h` | saves the BIOS equipment word in `equip_flags` (bits 6-7 give the floppy count, `GameInit`) |
| 2 | `INT 10h` AH=0Fh | saves the video mode in `OldVideoMode` |
| 3 | `__psp` | builds `far_psp`, a far pointer to the PSP, for the command line |
| 4 | three `INT 21h` 48h, one 49h | asks for all memory (fails, giving the largest block), takes that minus 401h paragraphs, then takes 400h paragraphs (16 KB) into `patch_tandy`, stores its segment at 0050:0010, and frees the first block. The 16 KB block therefore sits at the top of free memory **(inferred)** |
| 5 | `INT 21h` 35h | saves the INT 24h vector |
| 6 | `INT 21h` 2Ch, 2Ah | DOS time (CX, DX) and date (CX, DX) written twice into the 16-byte `seed_128` (section 14) |
| 7 | speed test | hooks INT 1Ch with a handler that counts `TimerTicks`, waits for a tick, then counts loop passes until the next one (stops at 8000h), restores INT 1Ch; `speed_info = passes / 1000`, at least 1 |

The calibration loop body does three memory reads and a 20-step `RCR`; it runs once per program
start.

### `U4_INIT.C` `GameInit` (C_C51C)

1. Reads the command line from the PSP tail: argument 1 is `C`, `E` or `T`, else `low_gra`
   detects the adapter (section 15); argument 2 is `0` or `1` drives, or a drive letter, else the
   equipment word decides.
2. Allocates `pShapes` (4000h bytes on CGA, 8000h otherwise) and `pCharset` (800h or 1000h) with
   `dalloc`, and loads `CHARSET.CGA`/`.EGA` and, on CGA, `SHAPES.CGA`.
3. Frees the Tandy block on CGA and EGA, loads `CGA.DRV`, `EGA.DRV` or `TANDY.DRV`
   (`LoadGraphicsDriver`), or prints "I can't find a color graphics card." and exits with 2.
4. Calls `u_diskcheck` and ignores the result (section 15).
5. `Gra_Init(&pShapes, &pCharset, exit)`: the driver sets the video mode and keeps the two buffer
   addresses and the exit callback. On EGA, `InterleaveCharset`.
6. Installs the INT 24h handler (`u_setint24`). On CGA, `speed_info++`.
7. Asks for the PLAYER disk until `WORLD.MAP` is found (`AskForDisk`).
8. Loads `SHAPES.EGA` (EGA and Tandy; interleaved on EGA), `PARTY.SAV` (502 bytes) and, if
   `Party._members` is 0, prints "No party formed!", asks for the PROGRAM disk and exits with 4.
9. Loads `MONSTERS.SAV` into `Area._npc`, opens `WORLD.MAP` and keeps its handle in `File_MAP`.
10. Sets the open moongate, draws the frame picture (`DrawGameFrame`: `start.pic` or `start.ega`),
    resets the spell effect, the line-of-sight flag (`LineOfSight = !Party._fly_light`), gallop,
    `CurMode = MOD_OUTDOORS`, wind north, sound on, draws the status and loads the world window
    around the party (`LoadWorldWindow`).

### `U4_MAIN.C` `main` (C_191E)

After `low_init` and `GameInit`, a game saved in a dungeon (`Party._loc` from `LOC_DUNGEONS` to
`LOC_ABYSS`) loads `DNGMAP.SAV`, opens the `.DNG` file for its rooms and runs `DNG_main` under a
`setjmp`; when the party climbs out, or for any other location, the world loop starts. A game
saved anywhere else restarts on the world map: `Party._loc` is set to 0 (Q)uit refuses to save
in towns, castles and shrines, `U4_Q_N_V.C` `CMD_Quit`).

### TITLE.EXE `main` (C_0EAA)

The same `low_init` and command-line reading, then `_fmalloc` (not DOS 48h) for the charset,
shapes and title picture. On EGA and Tandy the shapes come from `SHAPES.EGZ`, LZW-compressed
(`GRAPH.ASM` `LoadCompressed` C_217E), while AVATAR reads the uncompressed `SHAPES.EGA`. Then
`TitleSequence`, the animated view (`ShowView`) and the menu: R)eturn to the view, I)nitiate a new
game (`NewGame`, then `RedrawTitle`), J)ourney onward (free, `low_clean`, exit with the drive
count).

---

## 3. Main loop & timing

### Three command loops

| loop | file | runs | per pass |
|---|---|---|---|
| `main` | `U4_MAIN.C` C_191E | world, towns, castles | `setjmp(GameLoopJmp)`, `RefreshView`, `TileEffects`, prompt, command, `EndOfTurn` |
| `DNG_main` | `U4_DNG.C` C_84D2 | dungeons, until `Party._z < 0` | `TileEffects`, prompt, `RefreshView`, command, `DNG_LookAround`, `DNG_EndOfTurn` |
| `COM_main` | `U4_COMBA.C` C_5A6B | a combat, until it ends | one command per conscious member, then `COM_FoesTurn` |

Each reads a key the same way: `u_delay(25, 1)` waits up to about 25 seconds of wall-clock time
or until a key; with no key the command is Space ("Pass"). Upper-case letters are lowered by
replacing the character byte of the scan code. A command sets `TurnDone = 0` when it took no
time; the loop then only redraws. Combat sub-loops are entered from commands (`CombatBegin`,
`DungeonCombat`, `EnterDungeonRoom`) and return to the calling loop; `RunCombat` saves `CurMode`
in `SavedMode` and restores it (`U4_COMBC.C` C_7FD7). Dungeons are entered the same way, from
`CMD_Enter` (`U4_EXPLO.C` `StartDungeon` C_3EE4 calls `DNG_main`). What a turn costs and what
happens at its end is in [MECHANICS.md](MECHANICS.md) sections 1.2-1.3.

### Non-local exits

`PartyDeath` (`U4_UTIL.C` C_0EB1) runs the "All is Dark" sequence, moves the party to Lord
British's castle and ends with `longjmp(GameLoopJmp, -1)`: back to the top of the world loop from
any depth (dungeon, combat, a spell). `CheckPartyAlive` calls it when no member is alive.
`EndGame` reaches the same `GameLoopJmp` when the party is expelled (MECHANICS 3.5). The ending
itself, `U4_END.C` `Victory` (C_3025), finishes in `while(1);`: AVATAR.EXE has no normal exit to
DOS. Q)uit saves and goes on playing (`CMD_Quit` comment); every `exit` call is an error path
(codes 1, 2, 3, 2Dh from `dalloc`, 49h from the driver loader) or the "No party formed!" exit
with 4.

### What drives time: turns and redraws

Game time advances only through commands (turns). Real time drives everything that is drawn:
`RefreshView` (`U4_ANIM.C` C_3DC8) is called

- by `u_kbhit` (`UTIL2.ASM` C_17C5) whenever it finds no key waiting,
- by `u_delay` (C_16CD) on every pass of its wait loop, so a waiting `u_delay(.., 1)` redraws
  twice per pass (once inside `u_kbhit`, once directly) **(inferred)**,
- and directly by the loops and by many commands.

`RefreshView` dispatches on `CurMode`:

| `CurMode` | value | what `RefreshView` does |
|---|---|---|
| `MOD_VISION` | 0 | nothing but `cursor_delay = 233`: used while a picture, map or text page owns the screen |
| `MOD_OUTDOORS` | 1 | balloon drift (when flying), wind, `DrawOutdoors` (NPC animation, moons, view) |
| `MOD_BUILDING` | 2 | `DrawTown` (NPC animation, view, wind) |
| `MOD_DUNGEON` | 3 | direction and level, tile animation, `DNG_Render`, `RenderSprites3D` |
| `MOD_COMBAT`, `MOD_COM_CAMP`, `MOD_COM_ROOM`, `MOD_SHRINE` | 4-7 | `DrawCombat` |

Because the moons, the moongate, the wind and the balloon are advanced inside these drawing
functions, they move with real time and not with turns ([MECHANICS.md](MECHANICS.md) 1.1, 1.5,
1.6). There is no frame limit: the redraw runs as often as the polling loop allows **(inferred)**.

### Speed scaling

`speed_info` (1 to 32, plus 1 on CGA) scales the redraw-driven counters so that they run at a
roughly constant real-time rate:

| counter | function | period in calls |
|---|---|---|
| `FlowCounter` | `AnimateTiles` C_34EA | water, lava and fields flow every `speed_info` calls; the campfire every call |
| `WindCounter` | `UpdateWind` C_35C7 | one 1-in-64 wind check every `speed_info` calls |
| `MoonTick` | `UpdateMoons` C_3A80 | one moon sub-step every `speed_info / 2 + 1` calls |
| `BalloonTick` | `DriftBalloon` C_3C08 | one drift every `speed_info + 1` calls |
| `NpcAnimChance` | `AnimateNpcs` C_3605 | frame change chance 192/256 at speed 1 down to 8/256 at 7, 255 above |
| `CombatAnimMask` | `DrawCombat` C_3C54 | random mask 1 to 15 by speed |
| cursor | `u_delay` | cursor frame every `(cursor_delay + 1) * speed_info` passes |

Busy waits are scaled the same way: the dungeon sprites wait `1000`-`3000 * speed_info` loop
passes after each draw (`U4_3D.C` `DrawSprite3D` C_AC23), and most sound effects multiply their
delays by `speed_info` (section 8). TITLE.EXE has `DelayUnlessKey(count)`, `count * speed_info`
passes (`TITLE_0.C` C_02A3).

Real-time waits that do not depend on the CPU use the DOS clock: `u_delay(seconds, allow)`
reads the seconds field of `INT 21h` 2Ch and loops until it reaches start + seconds (mod 60). Its
resolution is one second, so `u_delay(25, 1)` lasts between 24 and 25 seconds **(inferred)**.
`u_kbread` calls `u_delay(8081h, 8081h)`, a target that the seconds field never reaches, so it
waits for a key with the cursor blinking.

### The cursor

When `allow` is set, `u_delay` blinks a cursor at the text position by drawing characters 1Ch-1Fh
in turn (`cursor_state`), and erases it with a space at the end. `cursor_delay` sets its speed:
233 in `MOD_VISION`, 0 on the map, 13 or 1 in a dungeon with or without light (`DNG_Render`), 0
after a sprite (`DrawSprite3D`), and adjusted for fields by `Special3D`.

---

## 4. Core data structures & memory layout

### DGROUP

One data segment (DGROUP) for initialised data, BSS and the communal block:

| range | what | source |
|---|---|---|
| D_0036-D_0078 | critical-error messages | `ERRMSG.C` |
| D_0078 | `far_psp`, then the `"andy"` string for the Tandy test | `LOW.ASM` |
| D_0672-D_0676 | cursor variables | `UTIL2.ASM` |
| D_06A6 | `SoundFlag`, then the sound jump table | `U4_SOUND.ASM` |
| D_06C2-D_08A3 | file name strings, turn flag, karma pointers, direction steps, moongates, locations | `U4_MAIN2.C` |
| D_1E98 | `Names[]`, all game names | `U4_CSTES.C` |
| D_8720-D_872F | saved vectors and video mode, `speed_info`, `equip_flags`, `patch_tandy` | `LOW.ASM` BSS |
| D_8732 | `seed_128`, 16 bytes | `UTIL2.ASM` BSS |
| D_8742 | `Area`, 500h bytes: the current map and NPC table | `UTIL2.ASM` BSS |
| D_8C46 | `pGraphicsDriver`, then the 80h-byte `InterleaveBuf` | `U4_GRAPH.ASM` BSS |
| D_8CCE-D_913A | module statics (`TalkStrings`, `TalkNpc`, the gem map's flood fill, `TwoDrives`) | `U4_TALK.C`, `U4_PEER.C`, `U4_INIT.C` |
| D_9140-D_9772 | `c_common`: `Party`, `MapChunks`, `Combat`, `Fighters`, `ViewTiles`, modes, file handles, text cursor | `U4_VAR.ASM` |

`U4_VAR.ASM` notes that `c_common` should have been COMDEF records; it holds the communal
variables of the original link, which the shipped image leaves out because they are all zero
(`tools/postlink.py` docstring, step 1). Global variables are spread over many modules
(`U4.H` lists them by address).

### The party: `struct tParty` (1F6h bytes, `PARTY.SAV`)

Declared in `U4.H`. Fields of note for the engine:

| offset | field | engine use |
|---|---|---|
| +000 | `_tick` | 32-bit counter incremented by every `u_kbhit` poll; nothing in the C reads it |
| +004 | `_moves` | turns; also used `>> 4` as a 16-move timestamp (`_lastTalk`) |
| +008 | `chara[8]` | 27h bytes each: HP, max HP, XP, stats, MP, weapon, armour, name[16], sex, class, status letter `G`/`P`/`S`/`D` |
| +146 | eight virtues | reached through `pKarmas[]` (`U4_MAIN2.C`), in virtue order |
| +1D2 | `mItems` | item bits, `ST_*` in `U4.H` |
| +1D4 | `_x`, `_y` | position in the current map (world: 0-255; town: 0-31; dungeon: 0-7) |
| +1DC | `_fly_light` | flying the balloon outdoors, light turns left in a dungeon |
| +1DE | `_trammel`, `_felucca` | written by `UpdateMoons`, never read back on load (MECHANICS 1.5) |
| +1EE | `out_x`, `out_y` | world position while inside a place |
| +1F0 | `_dir`, `_z` | facing and level in a dungeon |
| +1F4 | `_loc` | 0 outdoors, 1-10h buildings, 11h-18h dungeons, 19h-20h shrines (`U4_LOC.H`) |

### NPCs: `struct tNPC` (100h bytes)

Eight arrays of 32 bytes, structure of arrays: `_gtile` (the drawn frame), `_x`, `_y`, `_tile`
(the base tile, 0 for a free slot), `_old_x`, `_old_y`, `_var` and `_tlkidx`. `_var` is the town
behaviour (0 still, positive wanders, negative follows, FFh hostile; `MoveTownNpcs` C_5293) and,
in a dungeon, the monster's level. `_tlkidx` is the 1-based record in the town's `.TLK` file.
Outdoors, slots 0-7 are monsters (`MoveWorldNpcs`, `SpawnDaemons`, `SpawnPirates`); slot 31 is
special in towns (the companion, `TLK_join`) and outdoors (the balloon after Hythloth,
`LeaveTown`).

### The current area: `struct tArea` (500h bytes)

```
union { tMap8x8x8 x8x8x8; tMap32x32 x32x32; } _map;   /* 400h */
struct tNPC _npc;                                      /* 100h */
```

The same 1 KB buffer holds the world window, a town map or a dungeon's eight 8x8 levels (200h of
it), so a town's `.ULT` file (500h) loads straight into `Area` and a `.DNG` file's first 200h
into `Area._map`. Only one area exists at a time; the outdoor monsters are parked in
`OUTMONST.SAV` while the party is inside a place (section 9).

### Combat: `struct tCombat` (C0h bytes) and `struct tFighters`

`tCombat` is the layout of a `.CON` file: foe x[16], y[16], character x[8], y[8], 16 bytes of
padding, an 11x11 map (79h bytes) and 7 bytes of padding. `tFighters` (68h bytes) holds the run-time
state of the 16 foes: x, y, HP, tile, drawn frame, sleeping, and the 8 characters' tiles. The
11x11 `Combat._map` is also the scratch buffer from which every non-dungeon view is built
(`DrawOutdoors`, `DrawTown`), and `ViewTiles` (121 bytes) is what is drawn.

### Far memory

Allocated with DOS 48h (`U4_DOS.ASM` `dalloc` C_1FF4, which exits with 2Dh on failure):

| block | size | owner |
|---|---|---|
| `pShapes` | 4000h (CGA) or 8000h | 256 tiles of 16x16 pixels |
| `pCharset` | 800h (CGA) or 1000h | 128 characters of 8x8 |
| `pGraphicsDriver` | the driver file's size | `LoadGraphicsDriver` |
| one world-map chunk | 400h | `LoadMapChunk` |
| the Tandy block | 400h paragraphs | `low_init`, kept only on Tandy |
| picture buffer | 1F40h, temporary | the driver's `_pic_inflate` |

`MapChunks` is an 8x8 table of far pointers, but `LoadMapChunk` frees the previous chunk first,
so at most one is ever allocated (FINDINGS "LoadMapChunk").

---

## 5. World representation

### The world map

`WORLD.MAP` is 256x256 tiles stored as 8x8 chunks of 32x32 bytes (64 KB), one byte per tile
(`U4_MAP.C` comment). The game keeps a 32x32 window in `Area._map.x32x32`, made of four 16x16
blocks: `WinBlock` is the north-west block in block units (0-15, wrapping), `WinPos` the party's
position inside the window. `LoadWorldWindow` (C_26B6) places the party in the middle area;
`ScrollNorth` and its three siblings (C_2839-C_2941) move the party one tile and, when it comes
within 5 tiles of the window's edge, move half of the window over and load two new blocks
(`LoadWindowNW` etc.). Each block load goes through `LoadMapChunk`, which seeks to the chunk and
reads 1 KB (one disk read per block, even for the same chunk, FINDINGS) **(inferred)**.

Monsters outside the window vanish (`NpcOffWindow` C_56D3), and new ones are placed only inside it
(`SpawnMonsters`). Coordinates are bytes, so the world wraps at 256 and the window's blocks wrap
with `& 15` **(inferred** for the party's position**)**.

### Places

| kind | `_loc` | file | in memory |
|---|---|---|---|
| castles, towns, villages | 01h-10h | `TownFiles[]`: 32x32 map + 32 NPCs, 500h bytes | `Area` |
| | | `TalkFiles[]`: 120h-byte talk records | `File_TLK` kept open |
| dungeons | 11h-18h | `DungeonFiles[]`: 8x8x8 map, then 100h-byte rooms | `Area._map`, `File_DNG` kept open |
| shrines | 19h-20h | `SHRINE.CON` (an 11x11 map only) | `Combat._map` |

Their world coordinates are `LocationX`/`LocationY` in `U4_MAIN2.C`. Lord British's castle has two
floors, `LCB_1.ULT` and `LCB_2.ULT` (`U4_EXPLO.C` `CMD_Klimb`, `CMD_Descend`). `LoadTown` (C_3E30)
takes the map from its parameter but the talk file from `Party._loc` (FINDINGS). Outside a town's
32x32 map the view shows grass (`DrawTown`).

### Dungeons

A dungeon level is 8x8 and wraps (`DNG_X_p` and friends, `& 7`, `U4.H`). Each byte is a kind in
the high nibble and a parameter in the low nibble (`LESSONS-DECOMPILATION.md` section 9 lists the
kinds: 10h-30h ladders, 40h chest, 80h trap, A0h field, C0h door, D0h room, E0h secret door, F0h
wall). For most kinds a non-zero low nibble is a monster, `TIL_RAT + (n - 1) * 4`
(`U4_DNG.C` `DNG_CheckEncounter` C_8743); for traps, fountains, fields, rooms and walls it means
something else. The monsters are also in `Area._npc` with their level in `_var`; level z uses NPC
slots 4z and 4z+1 for new ones (`DNG_SpawnMonsters`).

A room tile's low nibble selects a 100h-byte room record after the 200h-byte map:
`EnterDungeonRoom` (C_7FFD) seeks to 200h + room * 100h, and in the Abyss to 200h +
(z >> 1) * 1000h + room * 100h, so each pair of Abyss levels has its own 16 rooms. A record holds
the four triggers, 16 foe tiles and positions, the eight characters' start positions for each
entry side, and the 11x11 room map. Room 15 outside the Abyss is an altar room.

### Combat maps

Outdoor and town combats load one of the 14 `CombatMapFiles` (`GRASS.CON` ... `CAMP.CON`) chosen
from the ground and the vehicles (`LoadCombatMap` C_7C65); corridor fights load `DNG0.CON`-`DNG6.CON`
by the tile kind under the party (`DungeonCombat` C_7D50); `INN.CON`, `CAMP.CON` and `CAMP.DNG`
serve the inn ambush and camping. Each is a `tCombat`, C0h bytes.

---

## 6. Rendering

### The driver interface

AVATAR.EXE draws only through 25 hooks. `U4_GRAPH.ASM` has one tiny stub per hook that loads the
hook number times two into DX and jumps to `CallDriver` (C_2255). `CallDriver` pops the near
return address, pushes CS and that address (a far return), takes the word at
`pGraphicsDriver + DX`, adds the driver's base offset and `RETF`s into it. The driver file is a
flat binary loaded whole into a `dalloc` block (`LoadGraphicsDriver` C_20C1); it starts with the
26-word hook table (slot 7 is 0), followed by its data and procedures, all `FAR` and addressing
their data through CS (`SRC-DRV/CGA_DRV.ASM`). `SRC-DRV/README.md` calls it "some kind of
extra-simple DLL".

Some stubs add arguments before jumping: `Gra_ShiftUp`/`Gra_ShiftDown` push `SoundFlag`,
`Gra_RevealCodex` pushes `"rune_5.pic"` or `"rune_5.ega"`, `Gra_VirtueGlyph` pushes `&pKarmas`,
`Gra_PutChar` pushes `txt_X` and `txt_Y`. The driver has its own copies of the DOS helpers and its
own random seed (`CGA_DRV.ASM` C_0036) for its effects; it calls the game's `exit` through the
callback given to `Gra_Init`.

| hooks | what they do |
|---|---|
| `Gra_Init`, `Gra_ClearScreen`, `Gra_ClearView`, `Gra_ClearStatus` | mode set, clears |
| `Gra_DrawTiles`, `Gra_FillTiles`, `Gra_ZoomTileRow` | tiles from `pShapes`: grid, repeated, one zoomed row |
| `Gra_PutChar`, `Gra_CR` | an 8x8 character; scroll the text window |
| `Gra_Dot`, `Gra_DotOr`, `Gra_DotXor`, `Gra_DrawQuad` | pixels and filled quadrilaterals (dungeon walls) |
| `Gra_InvertView`, `Gra_InvertStatusLine`, `Gra_InvertChar` (uncalled), `Gra_ActiveBox` | flashes and the active-character box |
| `Gra_ShiftUp`, `Gra_ShiftDown` | the screen shake, with speaker clicks |
| `Gra_LoadPicture`, `Gra_RevealCodex`, `Gra_VirtueGlyph`, `Gra_AnimCampfire`, `Gra_AnimFlow`, `Gra_AnimFlags` | pictures and the special animations |

`Gra_Line` (C_215A) stays in the game: horizontal and vertical lines are runs of `Gra_DotOr`, and
other lines go to the C Bresenham `DrawLine` in `U4_3D.C` (C_A842).

### Screen layout (CGA driver)

The CGA driver sets BIOS mode 4 and calls INT 10h AH=0Bh twice (background 0, palette 1;
**outside knowledge** of these BIOS calls) (`CGA_Init` C_09C6), and addresses video memory at
B800 through a table of 200 line offsets (even lines at 0, odd at 2000h). Read from its arithmetic
**(inferred** where it is only arithmetic**)**:

| area | position | evidence |
|---|---|---|
| map or combat view | 11x11 tiles of 16x16 at pixel (8, 8) | `DrawView` passes offset `4*80+2` to `Gra_DrawTiles` |
| status: party | text rows 1-8, columns 24-39 | `dspl_Stats` |
| food, effect, gold or hull | text row 10 | `dspl_Stats` |
| messages | text rows 12-23, columns 24-39, scrolling | `Gra_CR` sets row 23, column 24; `CGA_CR` moves 88 lines from offset 0F30h and clears 8 |
| moons, dungeon level | row 0, columns 11-12 | `UpdateMoons`, `ShowDirection` |
| wind or facing | row 23, from column 7 | `ShowDirection` |

The frame around these areas is the picture `start.pic`/`start.ega` (`DrawGameFrame` C_213B).
Text uses a 40x25 grid of 8x8 characters; `txt_X`/`txt_Y` are the cursor.

### The tile views

Outdoors and in towns the view is built in three steps (`U4_ANIM.C`): copy the 11x11 squares
around the party into `Combat._map` (`DrawOutdoors` C_3B35 from the window, `DrawTown` C_3B83 from
the town map); `FinishView` (C_39BA) adds the NPCs within 5 squares and the open moongate, notes
the five tiles around the party (`tile_cur`, `tile_north` ...), and puts the party's tile in the
centre; then either copies the map to `ViewTiles` or applies line of sight, and `DrawView` (C_36C7)
draws, with `hit_tile` overlaid at (`hit_x`, `hit_y`) and the blinking box around the active
character in combat (shown 4 frames, hidden 9). Everything is redrawn on every call; there is no
dirty-rectangle logic for the tile view **(inferred)**.

Line of sight (`ComputeVisibility` C_38BB, `CastRay` C_376F) fills `ViewTiles` with black and casts
eight recursive rays from the centre. A straight ray spawns two diagonal rays at each step; a
diagonal ray also lights the two squares beside each step. Forest, mountains, black, secret door
and wall stop a ray. It is on whenever the party is not flying (`LineOfSight`).

Combat (`DrawCombat` C_3C54) copies `Combat._map` and draws the foes and characters with random
frame changes; a mimic still disguised stays a chest; in a shrine (`MOD_SHRINE`) nobody is drawn.

NPC frames: two-frame creatures toggle bit 0 of `_gtile`, four-frame monsters (`TIL_RAT` and up)
count the low two bits, and pirate ships keep their heading (`AnimateNpcs` C_3605). The water,
lava and field tiles flow by changing the shapes themselves: `CGA_AnimFlow` (C_0B1A) rotates the
16 rows of the tile's bitmap in `pShapes` by one row, so every copy of the tile on screen moves at
the next draw. The flags wave through `Gra_AnimFlags`.

### The dungeon view

`DNG_Render` (`U4_3D.C` C_B677) redraws only when something visible changed: position, facing,
light, the tile underfoot or one of the three tiles ahead up to the first that blocks the view
(the third comparison is broken, FINDINGS "DNG_Render"). `Render3DNow` (C_B61C) records the state,
clears the view and, with light, calls `Render3D` (C_B4DF): from the party's square to 3 ahead it
draws side walls, doors, ladders and holes with `Gra_DrawQuad` and lines, stopping at the first
door, room, field or wall, then the wall 4 ahead. The geometry is in tables per depth
(`Wall_x0`, `Wall_y0` ...). `DrawFrontWall` passes `(Party._dir & 1) + 1` to `Gra_DrawQuad`, so
walls look different facing north-south and east-west **(inferred:** a colour argument**)**.

Sprites are separate: `RenderSprites3D` (C_ADEF) runs on every `RefreshView` and draws the
monsters, chests and fields of the four squares ahead, nearest first, scaled by depth with
`Gra_ZoomTileRow` (x3, x2, x1, shrunk) or `Gra_FillTiles`, each followed by a busy wait
(`DrawSprite3D`). A field is drawn across the near edge of its square (`DrawField3D`). Traps
sometimes flicker as a hole (`Special3D` comment).

### Maps and pictures

P)eer, the gem and the View spell draw a 32x32 map as 4x4-dot patterns per tile with `Gra_Dot`
(`U4_PEER.C` `ShowAreaMap` C_B9EF, pattern table `GemMapStyle`); the dungeon map is a flood fill
over the level that prints one character per tile kind (`ShowDungeonMap`, `DngMapChars`). Both
switch to `MOD_VISION` while shown.

Full-screen pictures (`start`, the shrine visions, the ending, `key7`, `stoncrcl`) go through the
driver's `Gra_LoadPicture`. The CGA version, `_pic_inflate`, reads a PCPaint-style file: an
11h-byte header checked for marker 1234h, 320x200, 2 bits per pixel, palette data, then
run-length blocks with a per-block marker byte, written bottom line first and ORed into the
destination (video memory when the segment argument is 0) (`CGA_DRV.ASM`; field names from its
comments and from `forVS/u4_forWin.c` `DrawGameFrame`). TITLE.EXE's pictures go through LZW
instead (`GRAPH.ASM` `GR_INFLATE_CGA` and its siblings, which call `INFLATE.ASM` `_Inflate`;
on CGA the decoded data starts after a 7-byte BSAVE header). The LZW decoder uses fixed 12-bit
codes and a hashed dictionary (`INFLATE.ASM` comments, which give the corresponding xu4 function
names, and `forVS/lzw.c`).

### EGA data

On EGA, `InterleaveShapes` and `InterleaveCharset` (C_22CF, C_2341) rewrite the loaded tiles and
characters in place: each pixel's four bits are spread into four separate bit rows
**(inferred:** the planar layout the EGA driver writes through port DX, `SRC-DRV/README.md`**)**.
Tandy uses the file as loaded.

### TITLE.EXE graphics

All of TITLE's graphics routines exist three times in `GRAPH.ASM`; one dispatcher (C_11C5) jumps
to `DriverTable[routine * 3 + GraphicsType - 1]`. The title's view is driven by a byte script
(`TITLE_0.C` `StepViewScript` C_041A, data in `DATA.ASM`/`DATA.C`): place, remove, end frame with
a hold count, restart. The two creatures in the top corners animate from `u_delay` and `u_kbhit`
(`AnimateMonsters` C_019A), the TITLE counterpart of AVATAR's `RefreshView` hook.

---

## 7. Input

| routine | what it does |
|---|---|
| `u_kbhit` (C_17C5) | advances `u_rand_a`, increments `Party._tick`, polls BIOS INT 16h AH=1; Ctrl-C (2E03h) and a zero code are read and discarded; with no key it calls `RefreshView` and returns 0 |
| `u_kbread` (C_17F4) | waits with the blinking cursor (`u_delay(8081h, 8081h)`), then INT 16h AH=0: returns scan code and character as one word |
| `u_kbflush` (C_1804) | reads keys until none is waiting, with a short `STI`/`CLI` window |
| `u4_gets` (`U4_UTIL.C` C_1445) | line input with backspace: talk, Lord British, shops, the Abyss questions |
| `AskDir`, `AskLetter`, `AskChara`, `AskY_N`, `AskInt` | the prompts (`U4_UTIL.C`) |

Commands compare full key words (`U4_SCAN.H`): `KBD_A` is 1E61h and so on. Each arrow key has a
second accepted code (`KBD_UP_` 487Eh, `KBD_DOWN_` 5060h, `KBD_LEFT_` 4B7Ch, `KBD_RIGHT_` F400h);
the repository does not say where they come from. Alt-Z followed by Ctrl-S prints the eight karma
values in all three loops (`CheatShowKarma` C_1C21). In combat the previous key is updated once per
round, not per command (`COM_main` `last_key`) **(inferred)**.

Long texts pause every 13 lines for a key (`u4_puts` C_0B38, `LB_Speak`). Keys typed ahead stay
in the BIOS buffer until a loop reads them **(inferred)**, except where `u_kbflush` empties it,
which about 30 places do: on entering `main`'s loop, `DNG_main` and `COM_main`, in `LeaveTown`,
`CombatCleanup`, `PartyDeath`, the shrines, the shops, Lord British and the maps.

---

## 8. Sound

All sound is the PC speaker driven directly through port 61h (`U4_SOUND.ASM`): each effect saves
the port, toggles bit 1 in timed loops and restores it. The timer chip is never programmed (no
`OUT` to ports 40h-43h in any of the sources). `sound(n, a, b)` (C_1D47) does nothing when
`SoundFlag` is 0 or `n >= 13`, else calls `SoundTable[n]`; the effects are the `SND_*` constants of
`U4.H` (step, beep, bad command, shoot, attack, foe attack, hit, hurt, fail, magic, cast,
whirlpool, twister). `Snd_Unused` (C_1ED8) is not in the table.

Most effects scale their delay loops by `speed_info` (`Snd_Blocked` and `Snd_Error` multiply by
it, `Snd_Magic` halves it first, `Snd_Shoot` and others load it as a count), so that pitch and
length stay roughly the same on any CPU **(inferred)**; `Snd_Step` uses a fixed count. `Snd_Hurt`, `Snd_Hit` and `Snd_Cast` call `u_rand_a`. Since `sound` returns before
calling the effect when sound is off, turning sound off with V)olume (`U4_Q_N_V.C` `CMD_Volume`)
changes how many random numbers are drawn, and therefore every later random outcome
**(inferred)**.

The driver's screen shake clicks the speaker too, at random, when its `SoundFlag` argument is set
(`CGA_ShiftDown` C_02EE). TITLE.EXE has its own beep (`BEEP.ASM`).

---

## 9. File I/O, data formats & saving

### DOS handle I/O

`U4_DOS.ASM` wraps INT 21h: `dopen` (3Dh), `dlseek` (42h from the start), `dread` (3Fh into a far
buffer), `dwrite` (40h), `dclose` (3Eh), `dalloc`/`dfree` (48h/49h). `U4_FILE.C` builds `Load`
(open, read exactly `size` bytes, close; -1 with a message on any failure, the file left open on
a failed read) and `Save` (opens an existing file for writing, mode 1; a failed or short write
exits with 1). `Save` never creates a file, so every `.SAV` file must already exist on the PLAYER
disk **(inferred;** that DOS 3Dh fails on a missing file is **outside knowledge)**. File names
are relative: the current drive is the disk the player was asked to insert.

### The files

| file | size | read by | written by |
|---|---|---|---|
| `PARTY.SAV` | 1F6h | `GameInit` | `CMD_Quit`; TITLE `WritePlayerDisk` |
| `PARTY.NEW` | 1F6h | TITLE `CreateParty` | |
| `MONSTERS.SAV` | 100h | `GameInit` | `CMD_Quit` (outdoors or dungeon); TITLE |
| `OUTMONST.SAV` | 100h | `LeaveTown` | `LoadTown`, `EnterDungeon`, `PartyDeath` (outdoors) |
| `DNGMAP.SAV` | 200h | `main` (game saved in a dungeon) | `CMD_Quit` in a dungeon |
| `WORLD.MAP` | 64 KB | `LoadMapChunk`, 1 KB at a time | |
| `*.ULT` | 500h, or its first 400h | `LoadTown`, `PartyDeath`, `CMD_Klimb`/`CMD_Descend`; `UseTelescope` (`U4_SRCH.C` C_8FB1) loads another town's map, then the current one again | |
| `*.TLK` | 120h per record | `TalkToCitizen`, by seek | |
| `*.DNG` | 200h map, then 100h rooms | `LoadDungeon`, `EnterDungeonRoom` | |
| `*.CON`, `CAMP.DNG` | C0h | `LoadCombatMap`, `DungeonCombat`, `InnCombat`, `CMD_HoleUp` | |
| `SHRINE.CON` | 79h | `EnterShrine` | |
| `CHARSET.*`, `SHAPES.*` | see section 4 | `GameInit`; TITLE `main` (`SHAPES.EGZ`) | |
| `*.DRV` | file size | `LoadGraphicsDriver` | |
| `*.pic`, `*.ega` | pictures | the driver's `Gra_LoadPicture` | |

The game state on disk is only `PARTY.SAV`, `MONSTERS.SAV` and, in a dungeon, `DNGMAP.SAV`; a
town's NPC table is not saved, and saving is refused in towns and shrines (`CMD_Quit`). The
`.SAV` files are raw memory images of `tParty`, `tNPC` and `tMap8x8x8`, little-endian, packed
(`/Zp`).

### Error handling

`AskForDisk` (`U4_INIT.C` C_C454) loops until the file it looks for exists on the drive whose letter
was pressed. The INT 24h handler (`UTIL2.ASM` `u_setint24` C_18A2) prints "Disk error. Press any key
to try again." on row 24 for disk errors, waits for a key, blanks the line and returns 1; for
other errors it prints "DOS: Fatal System Error!" and returns 2 (retry and abort, **outside
knowledge** of the DOS convention).

---

## 10. Conversation

Citizens' words come from the town's `.TLK` file. `TalkToCitizen` (`U4_TALK.C` C_A4B4) seeks to
record `_tlkidx - 1` (120h bytes each) and reads it into `TalkData`. The record starts with three
bytes (the keyword index after which the yes/no question is asked, whether the question tests
humility, the turn-away chance) and then 12 zero-terminated strings that `TLK_Parse` (C_A443)
points `TalkStrings[]` at: name, pronoun, look, job, health, two personal answers, the question,
the yes and no answers, the two personal keywords.

Keyword matching is a table walk (`TalkKeywords`): `bye`, `name`, `look`, `job`, `health`, the two
personal keywords (patched into entries 5 and 6 per citizen, trailing spaces trimmed), `join`,
`give`, compared on their first 4 letters with `strnicmp`. Each entry has a handler or none
(`bye`). A random roll against the turn-away byte happens before every topic. The rules are in
[MECHANICS.md](MECHANICS.md) section 2.

Everything else that talks is code with its texts in the EXE: Lord British (`U4_LB.C`, its own
keyword table `LBKeywords` and `LB_FindKeyword`), Hawkwind and the shops (`U4_SHOPS.C`). Shops are
reached by talking across a counter: a letter tile between the party and a merchant, and the
counter's row picks the shop from `ShopRows[location][shop]` (`EnterShop` C_A686), with two
hard-coded exceptions (the Paws horse seller and Hawkwind, both marked "patch!"). The vision
texts, end questions and story are also strings in the programs (`U4_END.C`; TITLE `Texts[]` in
`TITLE_1.C`).

---

## 11. Monster movement / AI

| where | code | how |
|---|---|---|
| outdoors | `U4_NPC.C` `MoveWorldNpcs` C_5712 | slots 0-7: attack when adjacent, pirate ships fight within 3 squares, fire-breathers shoot within 4, wanderers move at random, the rest step toward the party one axis at a time (`NpcStepOutdoors`) |
| towns | `MoveTownNpcs` C_5293 | by `_var`: still, wander, follow, or attack when adjacent (`NpcStepInTown`) |
| ships | `ShipSteer`, `ShipMove`, `ShipAttack` | turn to face the party, sail with the wind (`WindAllows`), broadside when abeam |
| spawning | `SpawnMonsters` C_5851 | 1 in 16 per turn, slots 0-3, at least 6 squares away on both axes, kind by terrain and `Party._moves` |
| dungeons | `U4_AI.C` `DNG_MoveMonsters` C_9414 | random moves only, up to 8 tries; the monster number is in the map tile's low nibble |
| combat | `COM_FoesTurn` C_9F7B, `FoeAct` C_9CBC | each awake foe acts against its nearest character: shoot, cast sleep, flee below 24 HP, else close in or attack |

There is no pathfinding: every mover takes one greedy step toward or away from its target along
one axis, with random retries when blocked (`NpcStepOutdoors`, `NpcStepInTown`, `FoeAct`).
Blocking rules are per creature class (`NpcCanMoveTo` C_4E94, `FoeCanMoveTo` C_98E4,
`DNG_MonsterCanMove` C_93A5), and stepping back to the previous square is allowed only some of the
time (`_old_x`/`_old_y`). There are no schedules. Odds and details: [MECHANICS.md](MECHANICS.md)
1.7, 5.6.

---

## 12. Rules-engine implementation

- **Commands are functions.** Each letter maps to a `CMD_*` function in a `switch` (`main`), with
  dungeon and combat variants (`DNG_Klimb`, `COM_Attack`, ...). State lives in globals: `CurMode`,
  `SavedMode`, `Party`, `Area`, `Combat`, `Fighters`, the `tile_*` neighbours that `FinishView` and
  `DNG_LookAround` refresh, `spell_effect` and `spell_turns`.
- **Tile numbers are the type system.** Ranges of tile values decide what is water, walkable,
  slow, a creature or a monster (`IsWalkable`, `IsSlowTerrain`, `IsSailable` in `U4_MAP.C`;
  `MonsterIndex` C_7C25 turns a tile into a table index). `Names[]` is indexed by groups
  (`NAME_*` in `U4.H`).
- **Tables in data.** `MonsterMaxHP`, `WeaponDamage`, `ArmorDefense`, `WeaponIsRanged` and the
  name groups (`U4_CSTES.C`), the moongates and locations (`U4_MAIN2.C`), the shop rows
  (`U4_TALK.C`), the combat map lists (`U4_COMBC.C`).
- **Random helpers.** Four macros over two generators, and the difference matters: `U4_RND1(m)`
  is a bit mask, `U4_RND3(n)` a modulo, `U4_RND4(n)` a safe modulo, `U4_RND2(m)` the second
  generator (`U4.H`; MECHANICS conventions).
- **Karma** goes through `pKarmas[]` and `karma_inc`/`karma_dec`, with the 16-move rate limit kept
  in `Party._lastTalk` and similar fields.
- **Types cause bugs.** Most of FINDINGS' families come from 16-bit unsigned arithmetic and C
  slips: unsigned tests that cannot be true, `||` for `&&`, precedence, 16-bit overflow
  ([LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md) section 8). `/J` on some files makes plain
  `char` unsigned in those files only (`SRC/MAKEFILE`).

---

## 13. Memory management & overlays

There are no overlays. The game is split instead:

- **Two programs.** TITLE.EXE (title, story, gypsy, creation) and AVATAR.EXE (the game) never run
  together; they share data only through `PARTY.SAV` and `MONSTERS.SAV` and the launcher's command
  line.
- **A loaded driver.** Only one adapter's graphics code is in memory (`GameInit`).
- **One area at a time.** Towns, dungeons and the world window share the 1 KB `Area._map`;
  outdoor monsters are swapped to `OUTMONST.SAV`; the world map is paged in 1 KB chunks
  (section 5).
- **Talk and rooms on demand.** One 120h-byte talk record and one 100h-byte room are read when
  needed, from files kept open (`File_TLK`, `File_DNG`).

The Tandy block is the one piece of manual memory placement: `low_init` reserves 16 KB at the top
of free memory and stores its segment at 0050:0010 before the driver is chosen; `GameInit` frees
it unless the adapter is Tandy. What the Tandy driver uses it for is not known, since TANDY.DRV
was not reversed **(inferred:** video memory for the Tandy graphics mode**)**. `low_clean` frees it
again; on that path it skips restoring the INT 24h vector when the free succeeds (`LOW.ASM`
C_0115, `JNB C_013E`).

---

## 14. Random number generator

Two generators share the 16-byte `seed_128` (`UTIL2.ASM`), seeded from the DOS time and date by
`low_init`:

- **`u_rand_a`** (C_1771): a running sum with carry from byte 0Fh down to byte 0 (each byte
  becomes itself plus the new value of the byte after it), then a 16-byte increment from byte
  0Fh upward until a byte does not wrap; returns `seed_128[0]` (0-255), with the flags of a
  `TEST` on it, so the carry is clear.
- **`u_rand_b`** (C_17A2): a short mix of bytes 0-3 of the same array (add with carry, XOR, rotate);
  it starts with `ADC` without clearing the carry, so its result depends on the carry flag the
  caller left **(inferred**; the port's notes on branch `portable` add a `RND2_CARRY` macro for
  it**)**. Because it writes bytes 0-3, it also changes the next `u_rand_a` results
  **(inferred)**.

`u_rand_a` is called on every `u_kbhit` poll, so the random sequence depends on how long the
player waits between keys and how fast the machine polls (MECHANICS 1.1). The sound effects draw
from it too (section 8). The driver and TITLE.EXE have their own small generators (`CGA_DRV.ASM`
`random`, `GRAPH.ASM` `random` C_208A).

---

## 15. Copy protection & platform specifics

### The disk check

`u_diskcheck` (`UTIL2.ASM` C_184F, commented "piracy check function ?") reads sectors 10h down to 1
of track 9, head 0, of drive A or B (or A when the current drive is a hard disk) with BIOS INT 13h
into C000:0000, four tries per sector, and returns 0 or FFh. `GameInit` stores the result in
`copyCheck` and never uses it: the check runs but cannot fail the game. TITLE.EXE's `AskForDisk`
(C_2F07) is patched in the shipped file to return at once (`%%% hacked %%%`; README). AVATAR.EXE's
`AskForDisk` is not patched and only asks when the file is missing.

### Hardware detection (`LOW.ASM` `low_gra` C_0147)

1. Machine byte at F000:FFFE: FDh goes to the CGA test; FFh searches F000:A000 onward for
   `"Tandy"` and returns 3 when found.
2. Otherwise `INT 10h` AH=12h, BL=10h: when it answers, bit 0 of BH picks colour (returns 2, EGA)
   or mono (returns -1); when it does not, the CGA test.
3. The CGA test writes 5555h, AAAAh and D221h to B800:0000 and reads them back: 1 if RAM is there,
   else -1.

The meaning of the machine byte and of INT 10h 12h is **outside knowledge**; the code comments
only say "cga?", "ega?", "Tandy?". The command line overrides detection.

### Floppies and drives

The number of floppy drives comes from the equipment word or the command line (`TwoDrives`);
`AskForDisk` refuses B: with one drive and maps a letter to a drive number with `& 0xf`, so P:
becomes drive 0 and can never match (FINDINGS). The game expects a PROGRAM disk (TITLE.EXE,
AVATAR.EXE) and a PLAYER disk (WORLD.MAP and the saves) and prompts for each.

### Other PC specifics

- The PSP's command tail is read directly through `far_psp` (`U4.H` `struct tPSP`).
- Interrupt vectors touched: 1Ch (during calibration only), 24h (critical errors).
- On exit through `low_clean` the video mode is restored; the error exits do not call it.
- The EGA and Tandy paths exist only in the unreversed drivers and in TITLE's `GRAPH.ASM`.

---

## 16. Lineage

What the repository's docs and comments support:

- **The PC port of Ultima IV**, "ported by James Van Artsdalen", built with Microsoft C 4.00,
  which ergonomy_joe judged "certainly the version that was used" ([../README.md](../README.md)).
  The source headers say "(c) Copyright 1987 Lord British" and "reverse-coded by Ergonomy Joe in
  2012".
- **Traces of an older version.** `FoeHitsChara`'s damage goes through a broken BCD conversion,
  which the comment there reads as "a leftover of a BCD version" (`U4_AI.C` C_96B9, FINDINGS). The
  repository holds no other version to compare.
- **Shared code between the two programs.** `LOW.ASM` and `UTIL2.ASM` are the same code in
  `SRC/` and `SRC-TITLE/`, apart from addresses and TITLE's `AnimateMonsters` in place of
  `RefreshView`; the interleaving routines carry both programs' addresses in their comments
  (`U4_GRAPH.ASM`: "TITLE.EXE:_C_210C/AVATAR.EXE:C_22CF"); the CGA driver's hooks match TITLE's
  `GRAPH.ASM` routines closely (`SRC-DRV/README.md` survey).
- **Other projects named in the repository.** `INFLATE.ASM` gives xu4's names for the LZW
  routines; `forVS/lzw.c` is a GPL decoder by Marc Winterrowd; the tools came from the same work
  on Ultima VI ([LESSONS-DECOMPILATION.md](LESSONS-DECOMPILATION.md) section 10).
- **Later work in this repository.** ergonomy_joe's Win32 experiment (`forVS/`, 2018), this
  readable branch, and the SDL2 port on branch `portable`.
- **Ultima III.** The differences from the PC Ultima III, read from the u3-decompiled repository,
  are in section 17.

---

## 17. Changes since Ultima III

How the software differs from the PC Ultima III, read from both decompilations. **U3 n** is a
section of u3-decompiled `docs/ENGINE.md`; its routines are cited as `MODULE.ASM` `Routine` @addr,
in its `src/` (library routines in `src/LIB.INC`, BOOTUP numbering). Plain section numbers and
`FILE` `Function` C_xxxx are this document and this repository. The rules side of the comparison
is in [MECHANICS.md](MECHANICS.md#6-changes-since-ultima-iii) section 6. Both PC versions name
James Van Artsdalen as the porter (U3 title and 16; section 16 here).

**Platform and toolchain**
- **Changed: the language.** U3 is hand-written 8086 assembly, MASM and LINK 3.05 (U3 1, 16); U4
  is Microsoft C 4.00 with MASM 3.00 modules, LINK 3.51 and EXEPACK (section 1).
- **Kept: the target.** A real-mode DOS PC with BIOS keyboard, PC speaker and floppies in both
  (U3 7, 8, 15; sections 7, 8, 15).

**Program structure and size**
- **Changed: the chain of programs.** U3 runs ULTIMA.COM, BOOTUP.BIN and EXODUS.BIN, each read
  over the last by a planted FCB read, plus the DUNGEON.DAT overlay (U3 2, `INTRO.ASM`
  `StartUp_ChainLoad` @5E18, `TITLE.ASM` `JourneyOnward` @1437). U4 has two EXE programs that
  exit with a code, a launcher outside the repository, and a graphics driver file (section 1).
- **Changed: size.** EXODUS.BIN is 44234 bytes from 19 modules (U3 1); AVATAR.EXE has 40 modules
  whose code runs from C_0010 past C_E6DF, about 58 KB, not counting the C library
  **(inferred** from the module table in section 1**)**.
- **Kept: one shared low-level library.** U3's `LIB.INC` is assembled into all three programs
  (U3 1); U4's `LOW.ASM` and `UTIL2.ASM` are the same code in AVATAR and TITLE (section 16).

**Memory and overlays**
- **Changed: memory model.** U3 programs are COM-style images in one 64 KB segment and never ask
  DOS for memory (U3 4, 13); U4 has a DGROUP and takes far blocks with DOS 48h for tiles,
  characters, the driver and a map chunk (`U4_DOS.ASM` `dalloc` C_1FF4; sections 4, 13).
- **Changed: what is swapped.** U3 loads DUNGEON.DAT code over the map buffer and reuses its
  start-up code as buffers (U3 13); U4 has no overlays, keeps the 3D view in AVATAR (`U4_3D.C`)
  and loads one graphics driver instead (section 13).
- **Kept: one area in memory at a time.** U3's `MapBuf` holds Sosaria, a town or the dungeon
  overlay (U3 4); U4's 1 KB `Area._map` holds the world window, a town or a dungeon (section 4).

**Data files and formats**
- **Changed: numbers.** U3 keeps every visible number in packed BCD (U3 12); U4 uses 16-bit
  binary fields (`U4.H` `struct tParty`), and the one BCD-like step left, in `U4_AI.C`
  `FoeHitsChara` C_96B9, matches its comment's "leftover of a BCD version" **(inferred:** a trace
  of U3-style code**)**.
- **Changed: file access.** U3 uses DOS FCB calls and reads each file whole in one record (U3 9,
  `LIB.INC` `LoadFile` @4A30); U4 uses handle calls (3Dh-42h) and reads parts by seek: a 1 KB map
  chunk, one talk record, one room (section 9).
- **Changed: tiles.** U3 has 80 shapes, and a map byte is the shape times 4 (U3 conventions, 4);
  U4 has 256 tiles, one byte each (sections 4, 5).
- **Kept: dungeon cell codes.** Ladders at 10h/20h/30h and a chest at 40h in both, walls and doors
  in the high values (U3 5; section 5) **(inferred:** carried over from U3's format**)**.

**World and map representation**
- **Changed: the world map.** U3 holds all of Sosaria (64 x 64, 1000h bytes) in memory (U3 5,
  `VIEW.ASM` `MapCellAddr` @28DF); U4 pages a 256 x 256 map in 1 KB chunks into a 32 x 32 window
  (`U4_MAP.C` `LoadMapChunk` C_2399; section 5).
- **Changed: where creatures live.** U3 writes each creature into the map bytes, so the map shows
  them without an overlay (U3 4, "Creature slots"); U4 keeps NPCs in a separate `struct tNPC` and
  draws them over the view (`U4_ANIM.C` `FinishView` C_39BA). The 32 creature slots are **kept**
  (U3 4; section 4).
- **Changed: map state.** U3's moons, moon gate, Dawn and whirlpool are bytes of SOSARIA.ULT,
  changed in the map itself (U3 5); U4's moon phases and open gate are run-time variables, and
  the gate is drawn over the view (section 4, `FinishView`).
- **Changed: combat files.** U3's CNFLCT maps (0B0h bytes) hold 8 foes and 4 players (U3 4); U4's
  `.CON` files (C0h) hold 16 foes and 8 characters (section 4). Both are 11 x 11.

**Rendering and video modes**
- **Changed: adapters.** U3 draws only in CGA mode 4, straight to B800 (U3 6, `INTRO.ASM`
  `SetGraphicsMode` @607E); U4 detects CGA, EGA or Tandy (`LOW.ASM` `low_gra` C_0147) and draws
  through 25 hooks of a loaded driver (`U4_GRAPH.ASM` `LoadGraphicsDriver` C_20C1; section 6).
- **Kept: the screen.** An 11 x 11 view of 16 x 16 tiles at pixel (8, 8), a 40 x 25 grid of 8 x 8
  characters, party status top right, messages bottom right, moons on row 0 and the wind on row
  23 (U3 6 "Screen layout"; section 6 "Screen layout").
- **Kept: animation by editing the tiles.** Water and fields move by rotating rows of the tile
  bitmap in place (U3 6, `LIB.INC` `ScrollTile` @463A; `CGA.DRV` `CGA_AnimFlow` C_0B1A).
- **Changed: line of sight.** U3 hides cells by fixed step tables (U3 6, `VIEW.ASM` `BuildView`
  @27CD); U4 casts eight recursive rays (`U4_ANIM.C` `CastRay` C_376F).
- **Changed: the 3D view.** U3 ORs white wireframe lines from its overlay (U3 6, `DUNGEON.ASM`
  `DrawDungeonView`); U4 draws filled quadrilaterals and scaled monster sprites (`U4_3D.C`
  `Render3D` C_B4DF, `RenderSprites3D` C_ADEF). Both draw only with light (U3 6; section 6).
- **Changed: pictures.** U3 copies raw screen images and shows 11 x 11 tile pictures (U3 5, 6);
  U4 decodes run-length pictures in the driver and LZW pictures in TITLE (section 6).

**Input and timing**
- **Kept: input.** BIOS INT 16h, whole key words (scan code and character) compared with tables
  of commands, and the idle poll running the animation (U3 7, `LIB.INC` `KeyReady` @47EA;
  `UTIL2.ASM` `u_kbhit` C_17C5).
- **Changed: the idle timeout.** Both count DOS clock seconds to a target; U3 waits 5 seconds
  (U3 3, `EXDATA.ASM` `ReadCommand` @1B77), U4 25 (`UTIL2.ASM` `u_delay` C_16CD; section 3).
- **New: speed calibration.** U3 counts polls and instructions, so it runs faster on a faster PC
  (U3 3 "CPU-speed dependencies"); U4 times a loop against INT 1Ch at start and scales its
  counters and sound loops by `speed_info` (`LOW.ASM` `low_init` C_0012; section 3).

**Sound**
- **Kept: the speaker through port 61h, with the timer chip untouched** (U3 8, `LIB.INC` `Sound`
  @4B99; section 8). U3 has 12 effects, U4 13 (`U4_SOUND.ASM` `sound` C_1D47).

**Save format**
- **Changed: what is saved.** U3 writes PARTY.ULT and the whole SOSARIA.ULT with its creatures,
  and always saves Location 0, so a game restarts on the surface (U3 9, `WORLD.ASM` `SaveSosaria`
  @207D, `PARTY.ASM` `SaveGame` @6B91). U4 writes PARTY.SAV, MONSTERS.SAV and, in a dungeon,
  DNGMAP.SAV, and resumes in the dungeon (section 9, `U4_MAIN.C` `main` C_191E).
- **Gone: the roster.** U3 keeps 20 characters in ROSTER.ULT (U3 9); U4 has one party file and a
  template, PARTY.NEW (section 9).
- **Kept: towns are never saved, and Quit goes on playing** (U3 9; section 9, `U4_Q_N_V.C`
  `CMD_Quit` C_6F29).

**Conversation, AI and rules code**
- **Changed: conversation.** U3 prints speech n of the town's text table, picked by the
  creature's talk byte (U3 10, `EQUIP.ASM` `CmdTransact` @7FC6); U4 reads a 120h-byte record from
  a `.TLK` file and matches keywords (`U4_TALK.C` `TalkToCitizen` C_A4B4; section 10). Shops by
  counter position are **kept** (U3 10; section 10).
- **Changed: movement.** U3 creatures try a diagonal, then a vertical, then a horizontal step
  (U3 11, `WORLD.ASM` `MoveMonsters` @23A5); U4 movers take one greedy step along one axis
  (section 11). The four town movement types are **kept** (U3 11; `MoveTownNpcs` C_5293).
- **New: dungeon monsters on the map**, with slots and random moves (`U4_AI.C`
  `DNG_MoveMonsters` C_9414); U3 dungeon monsters exist only in fights (U3 11 "In dungeons").
- **Kept: commands as jump targets and tables in data**, now a C `switch` and C arrays
  (U3 3 "Command dispatch", 12; section 12).

**RNG**
- **Kept: the generator.** Both use a 16-byte state, add to each byte from 0Eh down to 0 the new
  value of the byte after it with carry, then increment the whole number, and seed it from the
  DOS time and date written twice (U3 14, `LIB.INC` `Random` @4601; `UTIL2.ASM` `u_rand_a`
  C_1771, section 14) **(inferred:** the same algorithm, carried over**)**.
- **Changed: how it is used.** U3 returns the top byte modulo n and draws only when something needs
  a number (U3 14); U4 returns the raw byte, adds masks and a second generator `u_rand_b`, and
  advances on every keyboard poll (section 14).

**Copy protection and platform**
- **Kept: the same disk check.** Both read sectors 10h down to 1 of track 9 with INT 13h into
  C000:0000 (U3 15, `LIB.INC` `DiskCheckStub` @44B0; `UTIL2.ASM` `u_diskcheck` C_184F). U3's
  copy is patched to return at once; U4's runs and its result is ignored (section 15).
- **Changed: interrupts.** U3 writes the INT 23h and 24h vectors straight into low memory and
  answers "retry" (U3 2); U4 sets INT 24h through DOS and prints a disk error prompt (section 9).
- **Kept: the end.** U3 stops in `Hang` (U3 13, `PARTY.ASM` `Hang` @7252); U4 in `while(1);`
  (`U4_END.C` `Victory` C_3025).

**How much carried over**
- U3 is assembly and U4 is mostly C, so no U3 bytes can be reused in U4's C modules
  **(inferred)**. What the code shows carrying over is design: the RNG algorithm, the disk check,
  the screen layout, the dungeon cell codes, 32 creature slots, 11 x 11 combat maps, poll-driven
  animation, speaker sound and the BCD trace above. The old assembly library has no direct copy
  in this repository to compare byte by byte.

---

## 18. Open questions / unverified

1. **Who writes AVATAR's command line.** `GameInit`'s comment says the command line is "written by
   TITLE.EXE", but TITLE's `main` and `NewGame` only `exit` with a code (`'0'`/`'1'` or the
   player drive's letter) and write `PARTY.SAV`/`MONSTERS.SAV`; neither builds a command line.
   Some launcher outside the repository must turn the exit code into AVATAR's second argument and
   run TITLE again after AVATAR's exit code 4. Not determined.
2. **The open moongate at start-up.** `GameInit` sets `OpenGateX = MoongateX[Party._trammel]` but
   `OpenGateY = MoongateY[Party._felucca]` (`U4_INIT.C` C_C51C), while `UpdateOpenGate` uses
   Trammel's phase for both (`U4_ANIM.C` C_3A4F). The moon counters restart at 0 and
   `MoongateTile` is 0 at start, and the first moon sub-step calls `UpdateOpenGate`, so the mixed
   value is probably never seen **(inferred)**. Not listed in FINDINGS or MECHANICS.
3. **"Every keyboard poll".** MECHANICS 1.1 says `RefreshView` "runs on every keyboard poll". In
   `u_kbhit` it runs only when no key is waiting, and a waiting `u_delay(.., 1)` calls it twice per
   pass (section 3). The redraw-driven rates in MECHANICS are therefore per call, and a call is not
   a fixed amount of time.
4. **`Party._tick`.** Incremented on every poll and saved in `PARTY.SAV`, but read nowhere in the
   C sources of either program. Whether anything else (the launcher, another tool) reads it is
   unknown.
5. **The Tandy block.** What TANDY.DRV does with the 16 KB block whose segment `low_init` stores at
   0050:0010, and why `low_clean` skips restoring INT 24h after freeing it, are unknown until
   TANDY.DRV is reversed (`SRC-DRV/README.md` "not reversed yet").
6. **The alternate arrow codes** (`KBD_UP_` 487Eh, `KBD_DOWN_` 5060h, `KBD_LEFT_` 4B7Ch,
   `KBD_RIGHT_` F400h, `U4_SCAN.H`): which keyboard or BIOS produces them is not documented.
7. **Screen layout on EGA and Tandy.** Section 6's layout is read from the CGA driver. The EGA and
   Tandy drivers take the same hook arguments (`DrawView`'s offset `4*80+2`, for instance), but how
   they interpret them was not read.
8. **The disk check's purpose.** The sector reads of track 9 are presumably a copy-protection test
   of the original floppy; the result is ignored in this binary. Whether an earlier release used
   it is not in the repository.
9. **Doc wording on byte differences.** ergonomy_joe's README text says the rebuilt programs differ
   by "maybe 10 bytes", and `tools/progress.py` repeats "a few bytes of difference"; the rest of
   the README says the post-link step now gives files identical to the GOG release. Both can be
   true (the 10 bytes were ergonomy_joe's own build without the post-link step), but the
   docstring reads as current.
10. **Timing on real hardware.** All CPU-scaled rates rest on one calibration at start-up
    (section 3). How close they stay across machines, and how the game felt on the PCs of 1987,
    was not measured; nothing was run except the build.

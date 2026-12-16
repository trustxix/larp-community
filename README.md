# larp community build: trustxix-custom (unofficial)

An unofficial Windows / NVIDIA build of [LarpCity](https://github.com/larpcity/larp) v1.3.1 with community
fixes and optimizations merged, and a mod manager. It is **not** a LarpCity release: don't report its problems to the
LarpCity project. Official builds: https://github.com/larpcity/larp/releases

**No game files are included.** You need your own copy of the game (the folder with `game_scarlett_master.exe`).

## Install (one file)

1. Open the [latest release](../../releases/latest) and download **`trustxix-custom.exe`**.
2. Put it anywhere (Desktop is fine) and double-click it. Windows may say "Windows protected your PC": click
   **More info** > **Run anyway** (the exe is not code-signed).
3. It finds the game (`game_scarlett_master.exe`), AmericasLauncher and any install already there by itself. Tick the
   mods you want, then press **Apply**. It downloads this build and the mods, checks every file (SHA-256), and says
   **Done. Everything is installed and checked.**
4. Press **Play** (Series X, or Series S for cards with 12 GB or less). Or use AmericasLauncher: Apply puts
   **trustxix-custom** on its Launch page (close the launcher before you press Apply); pick it there, choose Series X
   or Series S and press **Launch Game**. The first start builds the shader cache (30-60 minutes); let it finish once.

**Game settings** (beside Play) has the same settings as AmericasLauncher's Larpcity page: picture, upscaling, frames,
memory budgets, HDR10, the NVIDIA shader heap, the F10 menu, controls and key bindings. Most also change in the game
with F10.

**Keybinds** (beside Game settings) shows every key of the game, the game build and the mods you have installed,
and changes them: type a key or press **Record** and then the key, then **Save**. Game keys follow the Classic /
Modern / Custom profile like AmericasLauncher's Controls tab; each mod's key is written the way that mod reads it.
While you play, game keys saved there apply at once (build 1.3.1.13 on) and the key prompts follow;
a mod that reads its keys only at start says so (change those in the mod's own in-game menu).

The build has its own folder (`%LOCALAPPDATA%\trustxix-custom\build`); AmericasLauncher's Larpcity (Community)
entry stays the official LarpCity build. If an older version of the manager put this build in that entry's folder,
the manager offers to move it out (saves, settings and shader cache move with it).

Open the manager again at any time to turn mods on or off or to update; with **Update automatically** on, it installs
new versions of the build and your mods when it opens. A copy of it is in every install folder.

**Experimental updates** (top right, off by default) also gets test builds, marked *Pre-release* on the releases
page, as soon as they are out. They can have new bugs. Leave it off to get only builds that have been played first.

It never changes your saves or your settings. Files it replaces are kept in `manager\backup`.

### Mods it can install

| Mod | By | Notes |
|---|---|---|
| [Kerosene](https://github.com/ACDevkit/Kerosene) | ACDevkit | trainer, F4; brings ViceHook |
| [Menyoo DX12](https://github.com/joeplenty/menyoo-dx12) | joeplenty | trainer, F7 (larp's first-person key: the manager offers to move it) |
| [WorldSmith Trainer VI](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI) | worldsmithh | trainer, F8 (larp's auto-centre key: the manager offers to move it) |
| [GTA6 Custom Radio](https://github.com/kunaiss/GTA-6-Custom-Radio-Station) | kunaiss | your own radio station; brings [VISE](https://github.com/letilav0/VISE) |
| [VISE Menu, file overrides, mouse and keyboard](https://github.com/letilav0/VISE) | letilav0 | VISE parts, each on its own |
| [SumoNoir Achievements](https://github.com/Sumo1433/SumoNoir-Achievements) | SumoNoir | achievement pop-ups and list, F11 |
| [MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker) | dashdogy | frame generation past 2x on RTX 20/30/40 |
| [ViceMenu, Garage](https://github.com/0x000NULL/vicehook) | 0x000NULL | ViceHook menu and garage |
| [Heavy Weight](https://github.com/sweetbellly/heavy-weight-kerosene) | sweetbellly | needs Kerosene |
| [IMZ Map Editor](https://github.com/TheImZguy/IMZMapEditor) | TheImZguy | map editor, F1 |
| [Sprint Indoors & Hotel Fast Travel](https://gitlab.com/Derksniff/gta6-sprint-indoors-hotel-fast-travel) | Derksniff | J / K |
| [x3GPS](https://github.com/Alexr03/x3GPS) | Alexr03 | GPS, Home |
| [Open All Interiors](https://github.com/AvixWinner/open-all-interiors) | AvixWinner | VISE Luau script |
| [Palmshift](https://github.com/Piixell/Palmshift) | Piixell | VISE Luau script |

Only one mod per job is installed: one trainer, one object placer (map editor or a trainer's spooner) and one
car garage. Ticking one turns off the one it replaces and tells you why. The same key used twice is shown with a
one-click fix, but never stops an install.

Each mod comes from its author's own release (checked against their checksum list where they publish one). Every mod
above except Menyoo and the radio is also inside the exe for when the author's site is down; Menyoo and the radio are
always downloaded from their authors (their licences don't allow copies). Report a mod's own problems to its author.

Needs: Windows 10/11 64-bit, an NVIDIA RTX card, a current driver, 32 GB RAM advised (the game commits about
27-34 GB of RAM + page file). `Larp\README.txt` in the full zip has the details and the steps without the manager.

## What is in it

LarpCity main (`462460c0`, which holds everything in the official v1.3.1 release) plus:

- PR #4059 (SSR pre-passes on wave32) and PR #3096 (RT local shadow atlas): fix the blocky shadow/reflection squares
- 67 approved community fix PRs
- LarpCeption ports: CPU rework / lighting split, denormal flush, async Opus audio (libopus 1.5.2), NoxVI texture
  heap; recompilation, heap-ahead and in-place are included but **off** by default in the launcher
- The VODKA optimizations merge: larpcity performance PRs, CPU work, shader translator passes and their fixes
  (passes that broke ped clothing in testing stay off by default)
- The VODKA v0.6.2 port: larpcity PRs #5693 (tiled alias pool copies), #5479 (GPU detiling of large BC mips), #4910,
  #5400, #5691 (texture heap compaction) and #5692 (geometry chunk heaps)
- The explosion crash fix (larpcity PR #2187: no "device removed" when a drug lab or other big effect blows up)
- VODKA v0.6.3/v0.7.0 items: #844, #889, #765, #939, #384, #905, #857, #909, #737, #677; Tequila's mip heap index
- Vehicle controls: left click shoots and right click aims (weapon out) in every vehicle; planes and helicopters
  fly with W/A/S/D, Shift/Ctrl throttle and Q/E rudder
- Constant tables read through root SRVs (larpcity #3458), cheaper console multiplies, VODKA #641 #402 #758 #861
- Keyboard/mouse controls and F10 settings additions
- Frame generation past 2x: MFG Unlocker on by default (built-in unlocker on RTX 40 for 3x-6x; RTX 50 native);
  for RTX 20/30, AmericasLauncher's MFG Unlocker install (`mods\`) is loaded before the device with the NVIDIA
  Streamline 2.14.16 DLLs shipped in `bin\streamline`. In game: F10 > Upscaling: DLSS; F10 > Frames: Frame
  generator DLSS, Frame generation 3x
- A fix for the D3D12 memory allocator shim (texture heaps could grow past the VRAM budget)
- The shader translator is exact by default: no optimization in this build changes the picture (the two inexact float
  modes are opt-in)
- F10: classic menu by default, key picker fix for media keys, right mouse button in vehicles fixed
- Mouse pointer on the game's own menus, phone, laptop and keypads (from the Ferreira fork, GPL-3.0): **off** by
  default (`LARP_MENU_MAPPINGS=1` + `LARP_MENU_CURSOR=1`), still being finished
- `trustxix-custom.exe`: installer, updater and mod manager (replaces INSTALL.cmd / VERIFY.cmd)

The exe is built for any x86-64 CPU (no CPU-specific code generation; AVX2/AVX-512 paths are chosen at run time).

## Known issue

Wheelchair mission (Lucia pushes the wheelchair): the mouse buttons don't shoot, only W. Workaround: F10 > Controls >
Keyboard driving **off**, and back on afterwards for cars.

## Source and license

GPL-3.0-or-later, like LarpCity (`LICENSE`). The complete source of the exact build is attached to each release as
`trustxix-custom-v<version>-source.zip`.

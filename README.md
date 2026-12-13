# LarpCity community build (unofficial)

An unofficial Windows / NVIDIA build of [LarpCity](https://github.com/larpcity/larp) v1.3.1 with community
fixes and optimizations merged. It is **not** a LarpCity release: don't report its problems to the LarpCity project.
Official builds: https://github.com/larpcity/larp/releases

**No game files are included.** You need your own copy of the game (the folder with `game_scarlett_master.exe`).

## Install (AmericasLauncher)

1. Click the [latest release](../../releases/latest) and download `larp-community-e717334a-windows-nvidia.zip`.
2. Right-click the zip > **Extract All...** > **Extract**.
3. Open `READ ME FIRST.txt` in the new folder and follow it. In short: double-click `INSTALL.cmd`, do what the black
   window says (close the launcher, click **Yes** on the Windows box), and wait for the green
   **DONE! YOUR GAME IS READY.**
4. In AmericasLauncher: **Launch > CNF > Larpcity (Community)**, pick **Series X** or **Series S** (12 GB cards or
   less), then **Play**. The first start loads for 30-60 minutes (shader cache); let it finish once.

`INSTALL.cmd` checks every file of the download against `Larp\MANIFEST.sha256` (SHA-256) before it installs, puts the
build into the launcher's **Larpcity (Community)** folder (`%LOCALAPPDATA%\CNF-Larp-Community`, or the folder set in
the launcher; old files backed up to `_backup\<date>`; saves, settings and shader cache kept), takes the game folder
from the launcher's settings, sets the NVIDIA shader heap, selects Larpcity (Community) in the launcher, and then
checks every installed file again. `VERIFY.cmd` repeats that last check at any time (changes nothing): **YES** = this
exact build is installed where the launcher looks.

Don't press Install / Update on the launcher's Larpcity (Community) page afterwards: that downloads the official build
over this one (run `INSTALL.cmd` again to come back).

Needs: Windows 10/11 64-bit, an NVIDIA RTX card, a current driver, 32 GB RAM advised (the game commits about
27-34 GB of RAM + page file). `Larp\README.txt` in the zip has the details and the steps without the launcher.

## What is in it

LarpCity main (`6bf24d1f`, which holds everything in the official v1.3.1 release) plus:

- PR #4059 (SSR pre-passes on wave32) and PR #3096 (RT local shadow atlas): fix the blocky shadow/reflection squares
- 67 approved community fix PRs
- LarpCeption ports: CPU rework / lighting split, denormal flush, async Opus audio (libopus 1.5.2), NoxVI texture
  heap; recompilation, heap-ahead and in-place are included but **off** by default in the launcher
- The VODKA optimizations merge: larpcity performance PRs, CPU work, shader translator passes and their fixes
  (passes that broke ped clothing in testing stay off by default)
- The VODKA v0.6.2 port: larpcity PRs #5693 (tiled alias pool copies), #5479 (GPU detiling of large BC mips), #4910,
  #5400, #5691 (texture heap compaction) and #5692 (geometry chunk heaps)
- Keyboard/mouse controls and F10 settings additions
- Frame generation past 2x: MFG Unlocker on by default (built-in unlocker on RTX 40 for 3x-6x; RTX 50 native);
  for RTX 20/30, AmericasLauncher's MFG Unlocker install (`mods\`) is loaded before the device with the NVIDIA
  Streamline 2.14.16 DLLs shipped in `bin\streamline`. In game: F10 > Upscaling: DLSS; F10 > Frames: Frame
  generator DLSS, Frame generation 3x
- A fix for the D3D12 memory allocator shim (texture heaps could grow past the VRAM budget)

The exe is built for any x86-64 CPU (no CPU-specific code generation; AVX2/AVX-512 paths are chosen at run time).

## Known issue

Wheelchair mission (Lucia pushes the wheelchair): the mouse buttons don't shoot, only W. Workaround: F10 > Controls >
Keyboard driving **off**, and back on afterwards for cars.

## Source and license

GPL-3.0-or-later, like LarpCity (`LICENSE`). The complete source of the exact build is attached to each release as
`larp-community-<commit>-source.zip`.

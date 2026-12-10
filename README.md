# LarpCity community build (unofficial)

An unofficial Windows / NVIDIA build of [LarpCity](https://github.com/larpcity/larp) v1.3.1-rc.2 with community
fixes and optimizations merged. It is **not** a LarpCity release: don't report its problems to the LarpCity project.
Official builds: https://github.com/larpcity/larp/releases

**No game files are included.** You need your own copy of the game (the folder with `game_scarlett_master.exe`).

## Download and install

1. From the [latest release](../../releases/latest), download `larp-community-956227aa-windows-nvidia-FULL.zip`.
2. Extract the whole zip (right-click > Extract All). You get a `Larp` folder.
3. Double-click `INSTALL.cmd` in the `Larp` folder. It checks your PC, asks for your game folder, sets the NVIDIA
   shader heap (one Administrator prompt), and makes a desktop shortcut.
4. The first start builds the shader cache: 30-60 minutes on the landing screen. Let it finish once.

Needs: Windows 10/11 64-bit, an NVIDIA RTX card, a current driver, 32 GB RAM advised (the game commits about
27-34 GB of RAM + page file). `Larp\README.txt` has the details and the manual steps.

## What is in it

LarpCity v1.3.1-rc.2 (`release/v1.3.1` @ `3c47b30b`) plus:

- PR #4059 (SSR pre-passes on wave32) and PR #3096 (RT local shadow atlas): fix the blocky shadow/reflection squares
- 67 approved community fix PRs
- LarpCeption ports: CPU rework / lighting split, denormal flush, async Opus audio (libopus 1.5.2), NoxVI texture
  heap; recompilation, heap-ahead and in-place are included but **off** by default in the launcher
- Keyboard/mouse controls and F10 settings additions
- A fix for the D3D12 memory allocator shim (texture heaps could grow past the VRAM budget)

The exe is built for any x86-64 CPU (no CPU-specific code generation; AVX2/AVX-512 paths are chosen at run time).

## Known issue

Wheelchair mission (Lucia pushes the wheelchair): the mouse buttons don't shoot, only W. Workaround: F10 > Controls >
Keyboard driving **off**, and back on afterwards for cars.

## Source and license

GPL-3.0-or-later, like LarpCity (`LICENSE`). The complete source of the exact build is attached to each release as
`larp-community-<commit>-source.zip`.

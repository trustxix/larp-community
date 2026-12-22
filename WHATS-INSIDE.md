# What is in this build

The technical list, for people who follow the development of LarpCity and its forks. Players don't need it: see the
[README](README.md). `#` numbers are pull requests of [larpcity/larp](https://github.com/larpcity/larp/pulls) unless
another project is named.

The base is LarpCity main at `462460c0`, which has everything in the official v1.3.1 release. On top of it:

## Picture and correctness

- #4059 (SSR pre-passes on wave32) and #3096 (ray-traced local shadow atlas): no more blocky squares in shadows and
  reflections
- #2187: no "device removed" crash when a large effect goes off, such as an exploding drug lab
- The shader translator is exact by default: no optimization in this build changes the picture. The two inexact float
  modes have to be switched on.
- D3D12 memory allocator shim: texture heaps no longer grow past the video memory budget
- 67 approved community fixes

## Speed

- LarpCeption ports: CPU rework and lighting split, denormal flush, asynchronous Opus audio (libopus 1.5.2), NoxVI's
  texture heap. Recompilation, heap-ahead and in-place are included and off by default.
- The VODKA optimizations: LarpCity performance pull requests, CPU work, shader translator passes and their fixes.
  Passes that broke clothing in testing stay off by default.
- From VODKA v0.6.2: #5693 (tiled alias pool copies), #5479 (GPU detiling of large BC mips), #4910, #5400, #5691
  (texture heap compaction), #5692 (geometry chunk heaps)
- From VODKA v0.6.3 and v0.7.0 (VODKA's numbers): #844, #889, #765, #939, #384, #905, #857, #909, #737, #677, #641,
  #402, #758, #861
- Tequila's mip heap index
- #3458: constant tables read through root SRVs; cheaper console multiplies

## Controls

- Planes and helicopters: W/A/S/D, Shift and Ctrl for throttle, Q and E for the rudder.
- The build's hotkeys are set in `controls.ini`; additions to the F10 menu; the key picker handles media keys
- Mouse pointer in the game's own menus, phone, laptop and keypads, from the Ferreira fork: off by default
  (`LARP_MENU_MAPPINGS=1` and `LARP_MENU_CURSOR=1`), not finished

## Frame generation

- More than 2x: the built-in unlocker on RTX 40 (3x to 6x), native on RTX 50. On RTX 20 and 30 the MFG Unlocker mod is
  loaded before the device, with the NVIDIA Streamline 2.14.16 files in `bin\streamline`.
- In the game: F10 > Upscaling: DLSS; F10 > Frames: Frame generator DLSS, Frame generation 3x.

## Files and CPUs

The program is built for any 64-bit x86 processor; AVX2 and AVX-512 paths are chosen when it runs. The full zip on the
release page is the same build for people who install by hand; `Larp\README.txt` in it has the steps.

# trustxix-custom: play GTA VI on your PC, with mods

One small program that installs a community build of [LarpCity](https://github.com/larpcity/larp) (the software that
runs the Xbox version of the game on a PC), keeps it up to date, and adds the mods you tick.

- **You need your own copy of the game.** No game files are included, here or in the program.
- This is **not an official LarpCity release**. Please don't report its problems to the LarpCity project. The official
  builds are [here](https://github.com/larpcity/larp/releases).

**[Download trustxix-custom.exe](../../releases/latest)** (on that page, under *Assets*)

This page describes version 0.9.4 of the program. It is a test version for now:
[get it here](../../releases/tag/v1.3.1.27), or turn on test versions in the one you have (**Experimental updates** in
0.8). In the regular download (0.8.0) some buttons have other names.

## What you need

- Windows 10 or 11, 64-bit
- An NVIDIA RTX graphics card with a current driver
- 32 GB of memory is advised. The game uses 27 to 34 GB, part of it from the Windows page file, so leave the page file
  switched on.
- The folder with your game: the one that has `game_scarlett_master.exe` in it. The build was tested with game version
  1.0.2.1.

## Install

1. Download **trustxix-custom.exe** and put it anywhere, for example on your desktop.
2. Double-click it. Windows may say "Windows protected your PC", because the program has no paid signature. Click
   **More info**, then **Run anyway**. ([Is it safe?](#windows-or-my-antivirus-warns-me))
3. It looks for your game and shows what it found. If it did not find the game, press **Search my PC** or **Choose
   folder**.
4. Tick the mods you want. You can start without any and add them later.
5. Press **Apply** and wait for **Done. Everything is installed and checked.**

## First start

Press **Play**. The first start is slow: it prepares the graphics once and can take 30 to 60 minutes. A bar at the top
of the game window shows how far it is. Let it finish; after that the game starts quickly.

Next to Play you choose which Xbox the game runs as. **Series X** looks best. Take **Series S** if your graphics card
has 12 GB of memory or less.

When a button is grey, the line above the buttons says why and what to do.

If you use AmericasLauncher, close it before you press Apply. Afterwards its Launch page has **trustxix-custom**, and
**Launch Game** there starts this build too.

## Mods

Tick a mod and press Apply to install it. Untick it and press Apply to take it out; your settings in the mod are kept.
Mods that need another one bring it along.

Only one mod of each kind can be on: one mod menu, one map editor, one garage. If you tick a second one, the program
asks before it turns the first one off.

<!-- mods:start (made by tools/public_readme.py from catalog.toml; do not edit by hand) -->
| Mod | By | What it does | Its main key |
|---|---|---|---|
| [Kerosene](https://github.com/ACDevkit/Kerosene) | ACDevkit | Story-mode mod menu / trainer: player, vehicles, weapons, wardrobe, spooner, teleports, world. | `F4` Open menu |
| [Menyoo DX12](https://github.com/joeplenty/menyoo-dx12) | joeplenty | Mod menu / trainer: vehicles, outfits, object spooner, teleports, plugins. | `F7` Open menu |
| [WorldSmith Trainer VI](https://git.gtahub.st/WorldSmith/WorldSmithTrainerVI) | worldsmithh | Mod menu / trainer: bodyguards, cars, money, looks, teleports. | `F8` Open menu |
| [GTA6 Custom Radio](https://github.com/kunaiss/GTA-6-Custom-Radio-Station) | kunaiss (port of GTA6-FM by mastersword64) | Your own radio station in the car: your music files, YouTube, Spotify, Plex and more. | `End` Next song |
| [VISE Menu](https://github.com/letilav0/VISE) | letilav0 | Mod menu / trainer. The menu Open All Interiors is in, too. | `F4` Open menu |
| [VISE runtime file overrides](https://github.com/letilav0/VISE) | letilav0 | Lets mods replace game files without changing the game. Only needed when a mod asks for it. |  |
| [VISE mouse and keyboard](https://github.com/letilav0/VISE) | letilav0 | A second mouse-and-keyboard layer, for testing. This build already has its own: leave it off. | `F2` Mouse look |
| [SumoNoir Achievements](https://github.com/Sumo1433/SumoNoir-Achievements) | SumoNoir | Achievement pop-ups, a progress list and the 100% checklist. | `F11` Open the achievement list |
| [MFG Unlocker](https://github.com/dashdogy/MFG-Unlocker) | dashdogy | More generated frames (3x and up) with DLSS frame generation on RTX 20, 30 and 40 cards. | `Backspace` MFG Unlocker menu |
| [ViceMenu](https://github.com/0x000NULL/vicehook) | 0x000NULL (Ethan Aldrich) | Mod menu / trainer: player, vehicles, weapons, world. Also runs Lua mods such as Garage. | `F4` Open menu |
| [Garage](https://github.com/0x000NULL/vicehook) | 0x000NULL (Ethan Aldrich) | Save the cars you build and bring them back; your last car stays where you left it. Comes with ViceMenu. | `F11` Spawn the favourite car |
| [Heavy Weight](https://github.com/sweetbellly/heavy-weight-kerosene) | sweetbellly | Ten more body weight stages for Lucia and Jason, a body editor, belly physics. A Kerosene addon. |  |
| [IMZ Map Editor](https://github.com/TheImZguy/IMZMapEditor) | TheImZguy | Map editor: place props, vehicles and peds from a free camera; maps saved and auto-loaded. | `F1` Open the editor |
| [Sprint Indoors & Hotel Fast Travel](https://gitlab.com/Derksniff/gta6-sprint-indoors-hotel-fast-travel) | Derksniff | Run and sprint inside interiors and shops; fast travel between a hotel lobby and your room. | `Ctrl+F` Settings menu |
| [x3GPS](https://github.com/Alexr03/x3GPS) | Alexr03 | Better GPS routes (quickest, several stops, round the police), arrows on the road and over turns, a voice that calls the turns, automatic turn signals, and a minimap you can move and zoom. | `Home` Open menu |
| [Open All Interiors](https://github.com/AvixWinner/open-all-interiors) | AvixWinner | Break into locked doors (kick, shoot or pick the lock), visit 733 places the story keeps closed, use your weapons indoors, teleport to interiors by name. | `Ctrl+Shift+O` Open everything on / off |
| [Palmshift](https://github.com/Piixell/Palmshift) | Piixell | A vehicle marketplace on the iFruit phone: 155 cars and 9 motorcycles with photos, bought with in-game money into your own garage, and sold again. |  |
| [Chaos VI](https://github.com/Ghostdudes/Chaos-VI) | Ghostdudes | Chaos Mod: a random effect every few seconds, with Twitch and TikTok voting and Lua effect packs. | `Ctrl+L` Chaos Mode on / off |
| [Agii's Euphoria](https://github.com/Agnaren/agiis-euphoria) | Agnar | People stagger, grab wounds, crawl, beg and pass out when hit, punched, run over or after a fall; full in-game menu. | `F1` Menu |
| [Dynamic Weather & Seasons](https://github.com/kGierek/dynamic-weather-seasons) | lagman (kGierek) | Eight seasons, falling snow, weather chances, hurricanes, longer rain, day and night length, with a menu in the game in many languages. | `F12` Menu |
| [Leonida Exchange](https://github.com/Geovannisz/leonida-exchange) | Geovannisz | A stock market app on the phone: 143 fictional assets in 16 sectors, charts and news, paid through BuckMe. |  |
| [The Contractor](https://github.com/ZazaTsar/the-contractor) | ZazaTsar | Hit contracts from a phone app: stealth kills, disguises, kidnappings, long shots, mansions; pays into BuckMe. | `H` Whistle (on a contract) |
| [Modmee Character Editor](https://github.com/Modmee/modmee-character-editor) | Modmee | In-game character editor: body sliders, wardrobe, tattoos, story bodies and saved characters. | `F5` Editor |
| [VINet](https://github.com/Kassiter/VINet) | Kassiter | Runs mods written in C#. Does nothing by itself: install it when a mod asks for it. | `Insert` Load the C# mods again |
| [Glove Compartment](https://github.com/sjackp/glove-compartment) | sjackp | Gloves in the wardrobe: 124 pairs for Jason, 111 for Lucia, hidden and story-only ones too. |  |
| [Real Florida Overhaul](https://github.com/ZBGC/Real-Florida-Overhaul) | ZBGC | The real Miami and South Florida: place names, road signs, stores, gas stations, billboards, trains, police cars, plates and clothes (2.3 GB). |  |
| [Real Florida: signs from far away](https://github.com/ZBGC/Real-Florida-Overhaul) | ZBGC | The real signs on the buildings also from a distance (1.4 GB). |  |
| [Real Florida: car badges](https://github.com/ZBGC/Real-Florida-Overhaul) | ZBGC | Real badges and lettering on the cars (840 MB). |  |
| [Real Florida: real names](https://github.com/ZBGC/Real-Florida-Overhaul) | ZBGC | Cars, guns, shops and clothes under their real names. |  |
| [Real Florida: iPhone and apps](https://github.com/ZBGC/Real-Florida-Overhaul) | ZBGC | The phone as an iPhone, with real apps and wallpapers. |  |
| [Peugeot 205 Turbo 16 Evo 2](https://github.com/Parricidium/s21carloader) | Parricidium (s21) | A new car, beside the ones of the game: Peugeot 205 Turbo 16 Evo 2. |  |
| [Lancia Delta S4](https://github.com/Parricidium/s21carloader) | Parricidium (s21) | A new car, beside the ones of the game: Lancia Delta S4. |  |
| [Volkswagen Golf GTI 1983](https://github.com/Parricidium/s21carloader) | Parricidium (s21) | A new car, beside the ones of the game: Volkswagen Golf GTI 1983. |  |
| [Real Vehicles Pack (157 cars)](https://github.com/Politohh/gta6-real-vehicles-pack) | Politohh | 157 cars and motorcycles of the game replaced by real ones (3.7 GB). Unfinished, as its author says: expect faults. |  |
| [Double Garage Capacity](https://github.com/TAMARRRRRR/Double-Garage-Capacity) | TAMAR | Room for a second car in 11 of the game's indoor garages, also in those you own already. A test version. |  |
| [No Rubberbanding](https://github.com/H0TL1N3-hub/no-rubberbanding) | Hotline | Fair races: no extra power for the cars behind you, hardly any waiting by those ahead, each held to its own top speed. | `PageDown` Settings |
| [Parkour](https://github.com/seenoo010/gta6-parkour) | seenoo | Flips, wall steps, wall kicks, long jumps, a roll when you land, and climbing walls and balconies, all on the jump button. | `Ctrl+Shift+J` Mod on / off |
| [Relative Speed Crumple Rework](https://github.com/Kainey/GTA6-Mods) | Kainey | The faster you crash, the more your car crumples; wheels bend and break off, damaged engines wear out. A beta. |  |
| [Total Traffic Controller](https://github.com/opticaljasper-svg/FLIBZYS-GTA-mods) | FLIBZY | Sliders for the traffic: how busy the roads are, how much of each kind of vehicle, and 39 vehicles the game never puts in traffic. | `Home` Open menu |
| [VIewpoint](https://github.com/zWorksVI/VIewpoint) | zWorksVI | A first-person camera on foot and in vehicles, with settings for every weapon and for aiming down the sights. | `F5` First person on / off |
| [Animations](https://github.com/CluckinDev/animations-gta6) | CluckinDev | Sit, lie down, dance or work out anywhere, picked from a list in the game's own style. | `Ctrl+Left` Open the list |
| [WAiNK IT 2.0](https://github.com/CluckinDev/waink-it-2.0-gta6) | CluckinDev (built on Patchbay by abyssalcurse) | More to hack with the game's WAiNK scanner: car alarms and dashcams, electric cars by remote, security cameras, cash machines. |  |
| [No Filter](https://github.com/keiranross/nofilter) | keiranross | Takes the game's dark screen edges and its yellow-green tint off; film grain, lens effects and heat haze if you want. | `U` Compare with the game's own picture |
| [Valoria Real Vehicles (8 cars)](https://github.com/Biscuitfr/gta6-real-vehicles-pack-valoria) | BSC, Valoria Mods | Eight cars of the game as real ones: BMW M4, Audi RS7, Mustang 1965, Toyota AE86, Volvo S90, Porsche 930 and GT3 RS, Corvette C2. |  |
| [Valoria engine sounds](https://github.com/Biscuitfr/gta6-real-vehicles-pack-valoria) | BSC, Valoria Mods | Recorded engines for three cars: Audi V8 (Animus), Volvo (V-STR) and Porsche GT3 RS (Comet S2). With or without the Valoria cars. |  |

These have no download the program can use. If you have the zip of one, put it in a folder, choose that folder
under **Your own mods**, and the mod appears in the list:

| Mod | By | What it does | Its main key |
|---|---|---|---|
| [No Quick Swap](https://gta6-mods.fr/en/no-quick-swap-removes-weapon-quick-swapping-while-aiming/) | unknown (gta6-mods.fr) | Stops the aim + Y / Triangle quick weapon swap; adds a Quick Swap switch under Quick Draw in Settings. |  |
| [HotReload](https://gta6-mods.fr/en/hot-reload-allows-hot-swapping-of-mods-while-game-is-running/) | unknown (gta6-mods.fr) | Reloads ViceHook .asi mods while the game runs when you add, replace or delete one. |  |
| [Real Brands](https://gta6-mods.fr/en/real-brands/) | SFXenzo | Real car and weapon brands in place of the game's made-up ones (Pegassi Infernus -> Lamborghini Infernus). | `End` Run the name replacement again |
| GunEcho | unknown (no public source) | Realistic gunshots: extra crack and boom, echoes off nearby walls, reverb tails, bullet whizz and ricochets. |  |
| GoreVI + Brutal Fistfights VI | unknown (no public source) | Dismemberment, blood pools, kill slow motion and kept corpses, with brutal fist fights (hit-stop, injuries, knockouts). | `F11` Emergency stop |
| Radio Wheel | unknown (no public source) | A GTA V-style radio wheel: hold a key, point at a station, let go; podcasts on an On Demand page. | `Z` Open the wheel (hold) |
| [Real Gun Names](https://gta6-mods.fr/) | unknown (gta6-mods.fr) | 55 guns with the real name, brand and description of the gun they are modelled on. |  |
| [Horse Redemption VI](https://github.com/chinaburgues6665/HORSE-REDEMPTION-VI) | chinaburgues6665 (built on Ofhorse by keiranross) | Call a horse, ride it with reins, four gaits and four cameras, and let it follow you on foot; health, dirt and a wet coat. | `H` Call the horse |
<!-- mods:end -->

The mods belong to their authors. If a mod itself misbehaves, tell its author (the link in the table). Not every
combination of mods has been tried.

## Keys

Press **Keybinds** in the program to see and change every key: those of the game, of this build, and of the mods you
installed. Press **Record**, then the key, then **Save**.

These keys belong to the build itself:

<!-- keys:start (made by tools/public_readme.py from catalog.toml; do not edit by hand) -->
| Key | What it does |
|---|---|
| `F5` | Force on-foot controls |
| `F6` | Let the mouse go / take it back |
| `F7` | First-person view |
| `F8` | Vehicle camera auto-centre |
| `F9` | Performance panel |
| `F10` | Settings menu |
| `F11` | Analog trigger keys (minigames) |
| `[` | Mouse sensitivity down |
| `]` | Mouse sensitivity up |
<!-- keys:end -->

If two things use the same key, the program shows it under **Conflicts**. For many mods it can move the key with one
click.

## Settings

**Game settings** in the program has the picture, upscaling, frame rate, memory and control settings. In the game,
**F10** opens the same kind of menu, and most changes there work at once.

## Update

Open trustxix-custom.exe. With **Update automatically** on, it installs new versions of the build and of your mods when
it opens. When there is a new version of the program itself, a line at the top offers it: press **Update the manager**.

**Test versions** gets you new builds earlier. They can have new bugs, so leave it off if you just want to play.

Your saves are never changed.

## Uninstall

To take out only mods, untick them and press **Apply**.

To remove everything:

1. Close the game and trustxix-custom.
2. Want to keep your saves? Copy the folder `data\7952987A\saves` out of the install folder. (Press **Open** next to
   *Install folder* in the program to get there.)
3. Press Windows+R, type `%LOCALAPPDATA%` and press Enter. Delete the folder `trustxix-custom`. The build, its mods and
   your saves are in it. If you chose another install folder, delete that one as well.
4. Delete `trustxix-custom.exe`.
5. If you use AmericasLauncher, remove trustxix-custom from its Launch page.

Your game files stay where they are.

## Something is wrong

**Play is grey.** Read the line above the buttons. Usually it says to press Apply.

**The game did not start, or closed by itself.** Try once more. If it happens again, turn off the mods you added last,
press Apply, and try without them.

**"Your game files were not found."** Press **Choose folder** and pick the folder that has `game_scarlett_master.exe`
in it.

**A download failed.** Check your internet connection, wait a few minutes and press **Apply** again. The download site
allows a limited number of requests per hour.

**A mod stopped working, or files are missing.** Press **Verify integrity of files** under the mod's
name. If a file is missing or changed, the program lists it and asks whether to put the mod's files back; your settings
stay. (**Repair** in older versions.)

**A mod says "not completely installed".** Its installation was cut off. Connect to the internet and press **Apply**
again, or untick the mod and press **Apply** to take it out.

**A new version of this program did not start.** It puts the version you had before back, opens it and tells you so.
You can go on with that one. The file ending in `.failed` beside it is the version that did not start; leave it, it is
removed later.

**One key does two things.** Look under **Conflicts**, or change the key on the **Keybinds** page.

**Wheelchair mission: the mouse buttons do nothing.** In the game: F10 > Controls > Keyboard driving off. Turn it on
again afterwards.

### Windows or my antivirus warns me

The program has no paid Windows signature, and it downloads and unpacks files. Some antivirus programs distrust that. If yours removes
the program or a file, restore it there and allow the folder `%LOCALAPPDATA%\trustxix-custom`.

Only download it from this page. You can check that your copy is the real one:

1. In the download folder, hold Shift, right-click an empty spot and choose the terminal or PowerShell entry.
2. Type `Get-FileHash trustxix-custom.exe` and press Enter.
3. Compare the long code with the one for `trustxix-custom.exe` in `SHA256SUMS.txt` on the release page. They must be
   the same (capital letters don't matter).

From 0.9.0 on, the program checks everything it downloads from this project: every file against its checksum, and the
checksums and the mod list against our own signature. What is not signed by us is not used.

### Where the logs are

- The program's own log: `%LOCALAPPDATA%\trustxix-custom\manager.log`
- The game's log: `logs\play.log` in the install folder. It is written anew at every start, so copy it before you start
  the game again.

Tick **Details** in the program for buttons that open both folders.

## Report a problem

Problems with this program or this build: open an [issue](../../issues). Please write

- what you did, what you expected and what happened,
- the version at the top of the window and the version next to *Game build*,
- your graphics card and the mods that are on,

and attach the two logs. Your Windows user name is taken out of `manager.log`; look through `play.log` yourself before
you post it.

## More

- [What is in this build](WHATS-INSIDE.md): the technical list
- The complete source code of each version is attached to its release. Licence: GPL-3.0-or-later (`LICENSE`).

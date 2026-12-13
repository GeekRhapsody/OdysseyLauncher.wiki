# ROM folder names

Odyssey Launcher finds each system's games in a folder named after the system. This page lists the folder name for every built-in system.


## How the launcher finds a system's games

1. Every system looks in `{rom_root}/<folder name>`. The ROM root (`rom_root` under `[paths]` in `settings.toml`) is the `ROMs` folder in your home folder by default, so Mega Drive games go in `C:\Users\<you>\ROMs\megadrive`. You can change the ROM root in the settings.
2. If that folder doesn't exist, the launcher tries the system's **alternative names** (the third column below), in the order listed, and uses the first folder that exists.
3. A system with `rom_dirs` (in your `systems.toml`, or set in Settings, Systems, then the system) uses those folders instead and ignores the default names. They can be anywhere, including a network share, and there can be several.

Use lower-case folder names. Windows doesn't tell the cases apart, but Linux does.

A game can sit directly in the system's folder or in a subfolder of it. Only files with the system's file types are listed, and `.m3u`, `.cue` and `.gdi` files group a multi-disc or multi-track game into one entry. On PlayStation 3, 4 and 5 a game is a folder, named with the system's file type (`Bloodborne.ps4`, `Astro's Playroom.ps5`): the launcher lists it as one game and hands the emulator the folder. PlayStation Vita games are `.vpk` or `.zip` packages, game folders named `<game>.psvita`, or `.psvita` files holding a title id: Vita3K installs a package or folder on its first launch, and after that the launcher starts the installed game by its title id, read from the file's name (`Gravity Rush (Europe) [PCSF00024].vpk`) or from the game itself. Each system's file types are in [`systems.toml`](https://github.com/GeekRhapsody/OdysseyLauncher/blob/main/src/Launcher.Core/Defaults/systems.toml).

Systems with no games are hidden from the systems grid, unless you set `hide_empty_systems = false` under `[display]` in `settings.toml`.

## Windows, Steam and Desktop Apps

These three hold shortcuts rather than ROMs: `.lnk`, `.url`, `.bat` and `.cmd` files (not `.exe`, so a game's own folder doesn't list its uninstaller and tools).

- `windows` (or `win`, RomM's name for it): shortcuts to Windows games and programs.
- `steam`: the `.url` files Steam makes (Manage, Add desktop shortcut). They are handed to Steam, and the launcher follows the game until it ends.
- `desktop`: shortcuts to programs that aren't games.

## Favourites, Recently played and All games

These three have no folder. The launcher makes them from your favourites, your play history and every game it found.

## Regional versions

A system's games from every region go in its one folder. Each game is shown in its own region's box, going by the region in its file name, such as `(Japan)` or `(USA)`: a Japanese Saturn game in a CD jewel case, a Japanese SNES game in the Super Famicom's tall box. The Sega CD is a system of its own, with its own folder.

Until 2026-12-09 the Dreamcast (NA/JP), the Mega-CD (JP), the Super Famicom and the Saturn (JP) were systems of their own. Their folder names (`dreamcastnajp`, `megacdjp`, `sfc`, `superfamicom`, `saturnjp`) are now alternative names of the Dreamcast, the Mega-CD, the SNES and the Saturn. Like any alternative name, such a folder is used only when the system's own folder doesn't exist, so move its games into the system's folder.

## All systems


There are 174 built-in systems, sorted by name.

| System | Folder name | Alternative names |
|---|---|---|
| 32X | `sega32x` | `sega32xjp`, `sega32xna` |
| 3DO Interactive Multiplayer | `3do` | - |
| 64DD | `n64dd` | - |
| Acorn Computers BBC Micro | `bbcmicro` | - |
| Adam | `adam` | - |
| Adobe Flash | `flash` | - |
| Adventure Game Studio Game Engine | `ags` | - |
| Amiga | `amiga` | `amiga600`, `amiga1200` |
| Amstrad CPC | `amstradcpc` | - |
| Amstrad GX4000 | `gx4000` | - |
| Apple II | `apple2` | - |
| Apple IIGS | `apple2gs` | `apple-iigs` |
| Apple Macintosh | `macintosh` | - |
| Arcade | `arcade` | - |
| Archimedes | `archimedes` | - |
| Arduboy Miniature Game System | `arduboy` | - |
| Atari 2600 | `atari2600` | - |
| Atari 5200 | `atari5200` | - |
| Atari 7800 ProSystem | `atari7800` | - |
| Atari 800 | `atari800` | - |
| Atari Jaguar | `atarijaguar` | - |
| Atari Jaguar CD | `atarijaguarcd` | - |
| Atari Lynx | `atarilynx` | - |
| Atari ST | `atarist` | - |
| Atari XE | `atarixe` | `atari-xegs` |
| Atomiswave | `atomiswave` | - |
| Bally Astrocade | `astrocade` | `astrocde` |
| Capcom Play System | `cps` | - |
| Capcom Play System I | `cps1` | - |
| Capcom Play System II | `cps2` | - |
| Capcom Play System III | `cps3` | - |
| CD-i | `cdimono1` | - |
| ChaiLove Game Engine | `chailove` | - |
| Channel F | `channelf` | - |
| ColecoVision | `colecovision` | - |
| Commodore 64 | `c64` | - |
| Commodore Amiga CD32 | `amigacd32` | - |
| Commodore CDTV | `cdtv` | - |
| Commodore PET | `pet` | - |
| Commodore Plus/4 | `plus4` | - |
| Commodore VIC-20 | `vic20` | - |
| Console Arcade Systems | `consolearcade` | - |
| CreatiVision | `crvision` | - |
| Daphne / LaserDisc | `daphne` | `laserdisc` |
| Desktop Apps | `desktop` | - |
| Doom | `doom` | - |
| DOS | `dos` | - |
| Dragon Data Dragon 32 | `dragon32` | `dragon-32-slash-64` |
| Dreamcast | `dreamcast` | `dc`, `dreamcastnajp` |
| EasyRPG Game Engine | `easyrpg` | - |
| Electron | `electron` | - |
| Emerson Arcadia 2001 | `arcadia` | - |
| Epoch Super Cassette Vision | `scv` | - |
| Famicom Disk System | `fds` | - |
| FinalBurn Neo | `fbneo` | `fba` |
| Fujitsu FM Towns | `fmtowns` | - |
| Fujitsu FM-7 | `fm7` | - |
| Future Pinball | `fpinball` | - |
| Gamate | `gamate` | - |
| Game and Watch | `gameandwatch` | - |
| Game Boy | `gb` | - |
| Game Boy Advance | `gba` | - |
| Game Boy Color | `gbc` | - |
| Game Gear | `gamegear` | - |
| Game.com | `gamecom` | - |
| GameCube | `gc` | `gamecube` |
| GamePark GP32 | `gp32` | - |
| Google Android | `android` | - |
| Hartung Game Master | `gmaster` | - |
| IBM PC | `pc` | - |
| Infocom Z-machine | `zmachine` | - |
| Intellivision | `intellivision` | - |
| Java 2 Micro Edition (J2ME) | `j2me` | - |
| LCD Handheld Games | `lcdgames` | `handheld-electronic-lcd` |
| LowRes NX Fantasy Console | `lowresnx` | - |
| Lutro Game Engine | `lutro` | - |
| M.U.G.E.N Game Engine | `mugen` | - |
| MAME | `mame` | `mame-advmame` |
| Master System | `mastersystem` | `sms`, `mark3` |
| Mega Drive | `megadrive` | `genesis`, `md`, `megadrivejp` |
| Mega Duck | `megaduck` | - |
| Mega-CD | `megacd` | `megacdjp` |
| Model 2 | `model2` | - |
| Model 3 | `model3` | - |
| MSX | `msx` | - |
| MSX Turbo R | `msxturbor` | - |
| MSX1 | `msx1` | - |
| MSX2 | `msx2` | `msx2plus` |
| Multi Emulator Super System | `mess` | - |
| Multivision | `multivision` | - |
| N-Gage | `ngage` | - |
| Namco-Sega-Nintendo Triforce | `triforce` | - |
| NAOMI | `naomi` | - |
| NAOMI 2 | `naomi2` | - |
| NAOMI GD-ROM | `naomigd` | - |
| Neo Geo | `neogeo` | - |
| Neo Geo CD | `neogeocd` | `neogeocdjp` |
| Neo Geo Pocket | `ngp` | - |
| Neo Geo Pocket Color | `ngpc` | - |
| Nintendo 3DS | `n3ds` | - |
| Nintendo 64 | `n64` | - |
| Nintendo DS | `nds` | - |
| Nintendo Entertainment System | `nes` | `famicom` |
| Odyssey 2 / Videopac | `odyssey2` | `videopac` |
| OpenBOR Game Engine | `openbor` | - |
| Palm OS | `palm` | - |
| PC Arcade Systems | `pcarcade` | - |
| PC Engine / TurboGrafx-16 | `pcengine` | `tg16` |
| PC Engine CD / TurboGrafx-CD | `pcenginecd` | `tg-cd` |
| PC-8800 Series | `pc88` | - |
| PC-9800 Series | `pc98` | - |
| PC-FX | `pcfx` | - |
| PICO-8 Fantasy Console | `pico8` | - |
| PlayStation | `psx` | `ps1` |
| PlayStation 2 | `ps2` | - |
| PlayStation 3 | `ps3` | - |
| PlayStation 4 | `ps4` | - |
| PlayStation 5 | `ps5` | - |
| PlayStation Portable | `psp` | - |
| PlayStation Vita | `psvita` | - |
| Pokémon Mini | `pokemini` | - |
| Ports | `ports` | - |
| PV-1000 | `pv1000` | - |
| Quake | `quake` | - |
| SAM Coupé | `samcoupe` | - |
| Satellaview | `satellaview` | - |
| Saturn | `saturn` | `saturnjp` |
| ScummVM | `scummvm` | - |
| Sega CD | `segacd` | - |
| Sega Pico | `segapico` | - |
| SG-1000 | `sg-1000` | - |
| Sharp X1 | `x1` | - |
| Sharp X68000 | `x68000` | - |
| Sinclair ZX Spectrum | `zxspectrum` | - |
| Sinclair ZX Spectrum Next | `zxnext` | `zx-spectrum-next` |
| Sinclair ZX81 | `zx81` | - |
| Solarus Game Engine | `solarus` | - |
| Spectravideo | `spectravideo` | - |
| Steam | `steam` | - |
| SuFami Turbo | `sufami` | - |
| Super A'Can | `supracan` | - |
| Super Game Boy | `sgb` | - |
| Super Nintendo Entertainment System | `snes` | `snesna`, `sfc`, `superfamicom` |
| SuperGrafx | `supergrafx` | - |
| Switch | `switch` | - |
| Switch 2 | `switch2` | - |
| Symbian | `symbian` | - |
| Tandy Color Computer | `coco` | - |
| Tandy TRS-80 | `trs-80` | - |
| Tangerine Computer Systems Oric | `oric` | - |
| Tano Dragon | `tanodragon` | - |
| Texas Instruments TI-99 | `ti99` | - |
| Thomson MO/TO Series | `moto` | `thomson-mo5`, `thomson-to` |
| Thomson TO8 | `to8` | - |
| TIC-80 Fantasy Computer | `tic80` | - |
| Titan Video Game System | `stv` | - |
| Type X | `type-x` | - |
| Uzebox Open Source Console | `uzebox` | - |
| V.Smile | `vsmile` | - |
| Vectrex | `vectrex` | - |
| Vircon32 Virtual Console | `vircon32` | - |
| Virtual Boy | `virtualboy` | - |
| Visual Pinball | `vpinball` | - |
| WASM-4 Fantasy Console | `wasm4` | - |
| Watara Supervision | `supervision` | - |
| Wii | `wii` | - |
| Wii U | `wiiu` | - |
| Windows | `windows` | `win` |
| Windows 3.x | `windows3x` | - |
| Windows 9x | `windows9x` | `win9x` |
| WonderSwan | `wonderswan` | - |
| WonderSwan Color | `wonderswancolor` | - |
| Xbox | `xbox` | - |
| Xbox 360 | `xbox360` | - |

## Using a different folder

To keep a system's games somewhere else, add it to your `systems.toml` (in the launcher's config folder):

```toml
[systems.megadrive]
rom_dirs = ["E:/Sega/Mega Drive", "F:/More Mega Drive"]
```

Use forward slashes in Windows paths, or single quotes. A system's page in Settings, Systems does the same with a folder picker.

The names on this page come from [`systems.toml`](https://github.com/GeekRhapsody/OdysseyLauncher/blob/main/src/Launcher.Core/Defaults/systems.toml) in the launcher's source. If a system is missing or its folder name is wrong, please open an issue.

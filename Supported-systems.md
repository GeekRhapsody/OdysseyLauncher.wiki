# Supported systems

This page lists every built-in system, whether the launcher manages its saves, and whether those saves sync with a [RomM](https://romm.app) server. For the folder each system's games go in, see [ROM folder names](ROM-folder-names).

## What the columns mean

**Save management** means each profile has its own saves: the launcher points the emulator at the current profile's folder when a game starts. Without it, the emulator keeps saves in its own folders, and every profile shares them.

**Synced with RomM** means a game's saves follow your profile to your other computers through your RomM server. It needs all of these:

- A RomM server, set in Settings, Library, RomM server, with Sync saves on (the default).
- A profile linked to its own RomM account.
- The game on the RomM server (the launcher adds PC games itself, once they have saves to send).

Both columns describe the emulator the launcher uses for the system unless you choose another. If you choose another, the answer can differ: the system's page in the settings says when its emulator shares saves between profiles, and a game's Saves page (X on the game, Saves) shows whether its saves sync.

| Value | Meaning |
|---|---|
| Yes | The system's default emulator supports it. |
| Savestates only | Savestates are covered, for emulators that make them. The games have no save files of their own, or the emulator keeps them somewhere that isn't covered. |
| Savestates and save disks | Savestates are covered, and so are the save disks RetroArch makes for a game. Changes written to the game's own disk image aren't. |
| With (an emulator) | Only when you choose that emulator for the system. |
| Per game | It depends on the game: see [PC games](#pc-games). |
| No | Not supported. |

## Systems

There are 174 built-in systems, sorted by name.

| System | Save management | Synced with RomM |
|---|---|---|
| 32X | Yes | Yes |
| 3DO Interactive Multiplayer | Yes | Yes |
| 64DD | Yes | Yes |
| Acorn Computers BBC Micro | Yes | No |
| Adam | Yes | No |
| Adobe Flash | No | No |
| Adventure Game Studio Game Engine | Per game | Per game, on Windows |
| Amiga | Yes | Savestates and save disks |
| Amstrad CPC | Yes | Savestates only |
| Amstrad GX4000 | Yes | Savestates only |
| Apple II | Yes on Windows; with Mednafen on Linux | Yes on Windows; with Mednafen on Linux |
| Apple IIGS | Yes | Savestates only |
| Apple Macintosh | Yes | No |
| Arcade | Yes | Savestates only |
| Archimedes | Yes | No |
| Arduboy Miniature Game System | Yes | With RetroArch: Ardens |
| Atari 2600 | Yes | Savestates only |
| Atari 5200 | Yes | Savestates only |
| Atari 7800 ProSystem | Yes | Savestates only |
| Atari 800 | Yes | Savestates only |
| Atari Jaguar | Yes | Yes |
| Atari Jaguar CD | Yes on Windows | Yes on Windows |
| Atari Lynx | Yes | Savestates only |
| Atari ST | Yes | Savestates only |
| Atari XE | Yes | Savestates only |
| Atomiswave | Savestates only | Savestates only |
| Bally Astrocade | Yes | Savestates only |
| Capcom Play System | Yes | Savestates only |
| Capcom Play System I | Yes | Savestates only |
| Capcom Play System II | Yes | Savestates only |
| Capcom Play System III | Yes | Savestates only |
| CD-i | Yes | No |
| ChaiLove Game Engine | Yes | Savestates only |
| Channel F | Yes | Savestates only |
| ColecoVision | Yes | Savestates only |
| Commodore 64 | Yes | Savestates and save disks |
| Commodore Amiga CD32 | Yes | Yes |
| Commodore CDTV | Yes | Yes |
| Commodore PET | Yes | Savestates and save disks |
| Commodore Plus/4 | Yes | Savestates and save disks |
| Commodore VIC-20 | Yes | Savestates and save disks |
| Console Arcade Systems | Yes | Savestates only |
| CreatiVision | Yes | Yes on Windows; savestates only on Linux |
| Daphne / LaserDisc | With MAME | Savestates only, with RetroArch: MAME |
| Desktop Apps | Per game | Per game, on Windows |
| Doom | Yes | No |
| DOS | Yes | Yes |
| Dragon Data Dragon 32 | Yes | No |
| Dreamcast | Savestates only | Savestates only |
| EasyRPG Game Engine | No | No |
| Electron | Yes | No |
| Emerson Arcadia 2001 | Yes | Savestates only |
| Epoch Super Cassette Vision | Yes | Savestates only |
| Famicom Disk System | Yes | Yes |
| FinalBurn Neo | Yes | Savestates only |
| Fujitsu FM Towns | Yes | Savestates only |
| Fujitsu FM-7 | Yes | No |
| Future Pinball | No | No |
| Gamate | Yes | Savestates only |
| Game and Watch | Yes | Savestates only |
| Game Boy | Yes | Yes |
| Game Boy Advance | Yes | Yes |
| Game Boy Color | Yes | Yes |
| Game Gear | Yes | Yes |
| Game.com | Yes | Savestates only |
| GameCube | Yes | Yes |
| GamePark GP32 | With MAME | Savestates only, with RetroArch: MAME |
| Google Android | Per game | Per game, on Windows |
| Hartung Game Master | Yes | Savestates only |
| IBM PC | Yes | Yes |
| Infocom Z-machine | Yes | Savestates only |
| Intellivision | Yes | Savestates only |
| Java 2 Micro Edition (J2ME) | Yes | Savestates only |
| LCD Handheld Games | Yes | Savestates only |
| LowRes NX Fantasy Console | Yes | Savestates only |
| Lutro Game Engine | Yes | Savestates only |
| M.U.G.E.N Game Engine | Per game | Per game, on Windows |
| MAME | Yes | Savestates only |
| Master System | Yes | Yes |
| Mega Drive | Yes | Yes |
| Mega Duck | Yes | Yes |
| Mega-CD | Yes | Yes |
| Model 2 | Yes | Savestates only |
| Model 3 | Yes on Windows; with MAME on Linux | Yes on Windows; savestates only on Linux, with RetroArch: MAME |
| MSX | Yes | Savestates only |
| MSX Turbo R | Yes | Savestates only |
| MSX1 | Yes | Savestates only |
| MSX2 | Yes | Savestates only |
| Multi Emulator Super System | Yes | Savestates only |
| Multivision | Yes | Yes |
| N-Gage | No | No |
| Namco-Sega-Nintendo Triforce | Yes on Windows | Savestates only, on Windows |
| NAOMI | Savestates only | Savestates only |
| NAOMI 2 | Savestates only | Savestates only |
| NAOMI GD-ROM | Savestates only | Savestates only |
| Neo Geo | Yes | Savestates only |
| Neo Geo CD | Yes | Savestates only |
| Neo Geo Pocket | Yes | Yes |
| Neo Geo Pocket Color | Yes | Yes |
| Nintendo 3DS | Yes | Yes |
| Nintendo 64 | Yes | Yes |
| Nintendo DS | Yes | Yes |
| Nintendo Entertainment System | Yes | Yes |
| Odyssey 2 / Videopac | Yes | Savestates only |
| OpenBOR Game Engine | Per game | Per game, on Windows |
| Palm OS | Yes | Savestates only |
| PC Arcade Systems | Per game | Per game, on Windows |
| PC Engine / TurboGrafx-16 | Yes | Yes |
| PC Engine CD / TurboGrafx-CD | Yes | Yes |
| PC-8800 Series | Yes | Yes |
| PC-9800 Series | Yes | Savestates only |
| PC-FX | Yes | Yes |
| PICO-8 Fantasy Console | With RetroArch: Retro8 | No |
| PlayStation | Yes | Yes |
| PlayStation 2 | Yes | Yes |
| PlayStation 3 | Yes | No |
| PlayStation 4 | No | No |
| PlayStation 5 | No | No |
| PlayStation Portable | Yes | Yes |
| PlayStation Vita | Yes | Yes |
| Pokémon Mini | Yes | Yes |
| Ports | Per game | Per game, on Windows |
| PV-1000 | Yes | Savestates only |
| Quake | Yes | No |
| SAM Coupé | No | No |
| Satellaview | Yes | Yes |
| Saturn | Yes | Yes |
| ScummVM | Yes | No |
| Sega CD | Yes | Yes |
| Sega Pico | Yes | Yes |
| SG-1000 | Yes | Yes |
| Sharp X1 | Yes | Savestates only |
| Sharp X68000 | Yes | Savestates only |
| Sinclair ZX Spectrum | Yes | Savestates only |
| Sinclair ZX Spectrum Next | No | No |
| Sinclair ZX81 | Yes | Savestates only |
| Solarus Game Engine | No | No |
| Spectravideo | Yes | Savestates only |
| Steam | Per game | No |
| SuFami Turbo | Yes | Yes |
| Super A'Can | Yes | Savestates only |
| Super Game Boy | Yes | Yes |
| Super Nintendo Entertainment System | Yes | Yes |
| SuperGrafx | Yes | Yes |
| Switch | Yes | Yes |
| Switch 2 | Yes | Yes |
| Symbian | No | No |
| Tandy Color Computer | With MAME | No |
| Tandy TRS-80 | No | No |
| Tangerine Computer Systems Oric | Yes | No |
| Tano Dragon | Yes | No |
| Texas Instruments TI-99 | Yes | No |
| Thomson MO/TO Series | Yes | Yes |
| Thomson TO8 | Yes | Yes |
| TIC-80 Fantasy Computer | Yes | Yes |
| Titan Video Game System | Yes | Savestates only |
| Type X | Per game | Per game, on Windows |
| Uzebox Open Source Console | Yes | Savestates only |
| V.Smile | Yes | Savestates only |
| Vectrex | Yes | Yes |
| Vircon32 Virtual Console | Yes | Savestates only |
| Virtual Boy | Yes | Yes |
| Visual Pinball | No | No |
| WASM-4 Fantasy Console | Yes | Yes |
| Watara Supervision | Yes | Savestates only |
| Wii | Yes | Yes |
| Wii U | Yes | Yes |
| Windows | Per game | Per game, on Windows |
| Windows 3.x | With RetroArch: DOSBox Pure | With RetroArch: DOSBox Pure |
| Windows 9x | With RetroArch: DOSBox Pure | With RetroArch: DOSBox Pure |
| WonderSwan | Yes | Yes |
| WonderSwan Color | Yes | Yes |
| Xbox | Yes | No |
| Xbox 360 | Yes | No |

Favourites, Recently played and All games aren't in the table: their games' saves follow each game's own system.

## PC games

Windows, Steam, Desktop Apps, Ports and the other systems marked "Per game" run a game's own shortcut, script or program, and each game saves in a place of its own.

- **Save management** works for a game whose save location is known, from [Ludusavi's list](https://github.com/mtkennerly/ludusavi-manifest) or from folders you give it (X on the game, Saves). The launcher swaps each profile's saves in and out of that location. Other games share their saves between profiles, and so do games that save only in the Windows registry and Steam games that use Steam Cloud.
- **Sync with RomM** works on Windows, for games whose saves are managed, when your RomM server has a platform for the system. Steam's games don't sync.

## Good to know

- **PlayStation 2:** saves sync when a game has a memory card of its own, which is the default. The folder memory cards that games share don't sync.
- **GameCube:** saves sync from Dolphin's GCI folder, its default. The single-file memory card that games share doesn't sync.
- **Mega-CD and Sega CD:** saves to the console's own memory sync. Saves to the RAM cartridge are shared between games and don't sync.
- **PlayStation Portable:** the standalone PPSSPP needs version 2.0 or later.
- **PlayStation Vita:** trophies don't sync, and nothing syncs when Vita3K is in portable mode.
- **Savestates** sync for RetroArch, PCSX2 and PPSSPP. Other emulators' savestates stay on the computer.

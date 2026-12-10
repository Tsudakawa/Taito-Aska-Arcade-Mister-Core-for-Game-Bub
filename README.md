# Taito Asuka MiSTer Core for Game Bub ( Ported to game bub by Toady M )

Taito's Asuka & Asuka hardware family on the Game Bub handheld, with save states and load states.

This is a port of the MiSTer FPGA core Arcade-TaitoAsuka_MiSTer by Umberto Parisi (rmonic79). All of the arcade hardware work belongs to the MiSTer core's authors and the people whose work it builds on. They are credited in full below. The Game Bub port adapts that core to the Game Bub framework and adds the save state system.

Original MiSTer core: https://github.com/rmonic79/rm-TaitoAsuka_MiSTer

## Games

One core plays the whole family:

| Game | Year | Publisher |
| --- | --- | --- |
| Cadash | 1989 | Taito |
| Asuka & Asuka | 1988 | Taito |
| Maze of Flott | 1989 | Taito |
| Galmedes | 1992 | Visco |
| U.N. Defense Force: Earth Joker | 1993 | Visco |
| Kokontouzai Eto Monogatari | 1994 | Visco |
| Bonze Adventure (*Jigoku Meguri* in Japan) | 1988 | Taito |

## Game Bub features

- **Save states and load states.** This Game Bub port supports saving and loading your game at any point, with four slots.
- ##Tate mode D-Pad rotation ( This allows the d-pad to be used in portrait mode )
- Runs on Game Bub rev 4 with the beta 4 firmware and above.  Also runs on CFW that supports Beta 4 and above.

## Highlights of this Port

- **Bonze Adventure:** The YM2610 FM synth shines in this game with compositions by Hisayoshi Ogura  ( former member of the band "Zuntata" ).
No other game in this core uses this synth ( it also is the reason why this port took a little longer than expected ;) ) .
- YM2610 implementation by Jotego
- This core makes use of Jorge Cwik (ijor) **FX68K** cycle-accurate 68000 core.
- Bonze Adventure runs the real **C-Chip** firmware on an HDL model of the uPD78C11 microcontroller, as in the MiSTer core.

## Not included

- The experimental **Cadash two-cabinet link** is not part of this release. It is not enabled in the MiSTer release either.

## Known limitations
- Scroll registers are saved but not restored on load.
- Bonze Adventure: the C-Chip and the YM2610 sound chip are not saved. After loading a state in Bonze Adventure, the game may not restore correctly and the music may be lost.  This is temporary.  just continue playing and upon repeating, any audio issues should clear.
- this is an artifact of the save state capture points and is a bug that is being tracked.

## ROMs

ROMs are **not included**. You must provide your own legally obtained copies of the arcade ROM sets (`cadash`, `asuka`, `mofflott`, `galmedes`, `earthjkr`, `eto` and `bonzeadv`, plus the C-Chip ROM for Bonze Adventure).

## Installation 

-Copy the core folder to your Game Bub SD card as core/Taito-Asuka.

-Convert your MAME romset to a packed .asu file with the supplied tool and place it where the core's files.json expects it. 

-The .asu file tool runs offline.  It is an .html file, but no data is transmitted or sent anywhere. 

-Start the core and choose the .asu file. The save state file is created the first time the core runs.


## Credits

This core is the work of the people below. Nothing here would exist without them. ( I can't stress this enough ) 

**The MiSTer core**
- **Umberto Parisi (rmonic79)** of *I Beceri Videoludici* — author of the Taito Asuka MiSTer core. https://github.com/rmonic79

**People credited in the MiSTer release**
- **David Graves** and **Brian Troha**, authors of MAME's `asuka.cpp`, with thanks to **Richard Bush**, and the **MAMEDev team** — memory maps, raster timing, graphics layouts and mixing ratios.
- **Jonathan Gevaryahu** and **David Haywood** — MAME's C-Chip device, the reference the chip's behaviour was checked against.
- **Raki** — **IKA87AD**, the uPD78C11 model reconstructed from the decapped die and the NEC datasheet.
- **Andrea Bogazzi** ([@asturur](https://github.com/asturur)) — **jttc0030cmd**, the C-Chip built around IKA87AD, and help with the CRT Adjust module.
- **Jose Tejada** ([@jotego](https://github.com/jotego)) — **jt51** (YM2151), **jt12/jt10** (YM2610), the **JTFRAME** framework and its SDRAM64 controller.
- **Martin Donlon** ([wickerwaka](https://github.com/wickerwaka)) — the savestate infrastructure, and the TC0110PCR and TC0140SYT models.
- **Daniel Wallner** — the **T80** Z80 CPU core, and **Sorgelig** for its MiSTer updates.
- **Sorgelig** and the **MiSTer-devel team** — the MiSTer framework, SDRAM controller, DDR3 interface and Template.

**Also used in this build**
- **Jorge Cwik (ijor)** — the **FX68K** cycle-accurate 68000 core.
- The **Game Bub** team — the Game Bub framework and firmware.

Have Fun!  
-Toady M




# List of compatible software

## Working

* Cybermand
* CyberPi
* Landscape
* WarpRace
* VoxelSpace
* PixelOMania
* ShowInfo
* AFinch
* AFlops
* Quake
* Quake II
* wosdb
* FlashMandelWOS
* lha_wos
* SysSpeed
* WhichAmiga
* WarpAMP
* AmigaAMP external WOS MP3 decoder (Streaming not fully working)
* DNetc
* chunkyppc.library
* Earth2140 Demo
* Warp3D-PPC
* WipeOut2097 Demo
* GlQuake Blitz 2014 version (-ahi option)
* Heretic II Demo
* WarpSCUMM / WarpSDL (Tested with tentacle)
* RippleWOS
* vbcc suite (vasm/vbcc/vlink/vc/objdump/vcs)
* Heretic hicolor mode doesn't work, requires 15 bpp mode (limitation of Voodoo 3)
* Crossfire II demo

## Partly working
* ADoomPPC (Doom I & II WADs) - Gurus with a memory corrupt at exit (so fully playable)
* FroggerNG - Is slow when Audio is on.
* StormMesa - CPU driver works (NOHW=1). 3D driver works with the demos when Warp3D/ForceVersion = 3 (In ENVARC:)
* Payback - Sound stutters (No AHI support, PPC is using context switches to address Paula)
* Freespace The Great War - Sound not working
* ScummVM WOS 0.7.1 - Sound not working
* WarpMAME http://caesar.logiqx.com/php/emulator.php?id=warpmame - Starts up but hangs at 'esc/ok' screen (arkanoid)
* Orbit now works with HW Rendering (does it?)
* Menobox HW Rendering sometimes causes diagonal lines or black window
* SID4Amiga command line works, GUI does not
* WarpSNES crashes after a few minutes, higher sound quality seems to make it crash faster
* AmiGenerator not running at full speed with sound on.  "T" version runs almost perfect with frameskip 2
* WolfpacWOS runs fine with sound at 320x200, higher resolutions the sound doesn't work

## Not working (yet)
* ADecentPPC - 060 version also does not work on development machine
* WarpDT
* Warp3D_CPU_PPC - Crashes with 80000004 guru on opening screen (A6 = 0)
* VICE-WarpOS - Program accesses $0. Apparently, it also crashes original WarpOS (http://www.amigarulez.de/ebay/WOS_Exception.jpg)
* Hexen freezes loading patches, appears to be an RTGmaster.library issue

## Not yet tested but going to:
* Ffmpeg
* AmiHeretic
* Shogo
* VoxelRace
* WarpNeoPocott
* SoftCinema
* Bzip2
* OglBench
* UnRARWOS
* Ifusion
* AMP2
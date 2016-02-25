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
* AmigaAMP external WOS MP3 decoder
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
* Doggy

## Partly working
* ADoomPPC (Doom I & II WADs) - Gurus with a memory corrupt at exit (so fully playable)
* FroggerNG - Is slow when Audio is on.
* StormMesa - CPU driver works (NOHW=1). 3D driver works with the demos when Warp3D/ForceVersion = 3 (In ENVARC:)
* Payback - Sound stutters (No AHI support, PPC is using context switches to address Paula)
* Freespace The Great War - Sound not working
* ScummVM WOS 0.7.1 - Sound not working
* WarpMAME http://caesar.logiqx.com/php/emulator.php?id=warpmame - Starts up but hangs at 'esc/ok' screen (arkanoid); 
* Orbit now works with HW Rendering (does it?)
* Menobox HW Rendering sometimes causes diagonal lines or black window
* SID4Amiga command line works, GUI does not
* WarpSNES crashes after a few minutes, higher sound quality seems to make it crash faster
* AmiGenerator not running at full speed with sound on.  "T" version and full run fine with frameskip 2 and rate 11025
* WolfpacWOS runs fine with sound at 320x200, higher resolutions the sound doesn't work
* Hexen runs at 320x200 (engine limitation?) crashes on second launch
* GLTron has black boxes around text and pull down menus at the top of the screen are not visible.  Playable.
* Shogodemo game launches, cleared env/warp3d/forceversion now mild graphics glitches, sound works in menu then stops once game starts.
* RTGMaster libraries work but crashes on second launch of an application
* Mame Amidog version runs well tested TMNT and Simpsons beat-em-ups, rate 11025 frameskip 1. With rate 22050 is slow/sound is not fluid
* NeoMame Amidog version runs well with Neo Geo games with rate 11025 frameskip 1, rate 22050 is a little slow when many sounds are playing.
* PPCLibemu tested with Nbench, works fine with build 92.  VAxen (PowerUP version of Hexen) runs very slow in a window, fullscreen works slowly, -directcgx does not work, sound is good.  
* MESS Amidog version runs slow with sound on, rate 11025 frameskip 3 is nearly playable, runs very fast with sound off, tested with Genesis/Sonic

## Not working (yet)
* ADecentPPC - 060 version also does not work on development machine
* WarpDT
* Warp3D_CPU_PPC - Crashes with 80000004 guru on opening screen (A6 = 0)
* VICE-WarpOS - Program accesses $0. Apparently, it also crashes original WarpOS (http://www.amigarulez.de/ebay/WOS_Exception.jpg)
* Space0.9b Program looks for a 15-bit mode
* OglBench
* Ifusion black screen or sometimes corrupted screen with repeating white horizonal lines.  Moving mouse or keyboard results in Input-Handler crashing with error 8000 0004.  Reads correct CPUClk and BusClk
* SoftCinema requester opens, detects video dimensions, but crashes when opening video.  Codec included has PPC.library call

## Not yet tested but going to:
* Ffmpeg
* AmiHeretic
* VoxelRace
* WarpNeoPocott
* Bzip2
* UnRARWOS
* AMP2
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
* Quake II Hyperion and Cowcat versions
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
* GlQuake Blitz 2014 version Cowcat's 5.08 version recommended (-ahi option)
* Heretic II Demo
* WarpSCUMM / WarpSDL (Tested with tentacle)
* RippleWOS
* vbcc suite (vasm/vbcc/vlink/vc/objdump/vcs)
* Heretic hicolor mode doesn't work, requires 15 bpp mode (limitation of Voodoo 3)
* Crossfire II demo
* Doggy
* AMP2, do plugins for other codecs work, or does that require .key?
* Payback - Slows down to 603e speed due to audio hardware banging.
* Freespace The Great War
* ScummVM WOS 0.7.1 - Tested with DOTT, Full Throttle, The Dig. COMI is not playable (yet) due to stuttering.
* WarpSNES
* AmiGenerator runs near perfect with args: rate 22050 frameskip 2 simple
* Mame Amidog version runs well tested TMNT and Simpsons beat-em-ups, rate 22050 frameskip 2
* NeoMame Amidog version runs well with Neo Geo games with rate 22050 frameskip 2
* WarpDT WarpJPEG WarpPNG (Sonnet needs to be initialized within the startup-sequence for this)
* Nightlong PPC version (Needs screen promotion to 16-bit BE on Voodoo)
* Warp Emulation Suite (aka WES) WarpMame runs well since 183 with args -blitppc -sr 22050 tested with D&D ToD, D&D SoM, Xmen Vs Street Fighter http://caesar.logiqx.com/php/emulator.php?id=warpmame
* ADoomPPC (Doom I & II WADs) Crashes if -music option is used with MIDI_Instruments in dir
* Apdf with ppc.library plugin, fixed in 185
* WarpHexen runs at 320x200, doesn't allow higher resolutions
* RTGMaster libraries
* PPCLibemu  

## Partly working
* FroggerNG - Is slow when Audio is on, 512x384@16bpp Mpeg2/MP2 or DivX plays well
* StormMesa - CPU driver works (NOHW=1). 3D driver works with the demos when Warp3D/ForceVersion = 3 (In ENVARC:)
* Orbit in SW mode (StormMesa)
* Menobox HW Rendering sometimes causes diagonal lines or black window (StormMesa)
* SID4Amiga command line works, GUI does not
* WolfpacWOS runs fine with sound at 320x200, higher resolutions the sound doesn't work
* GLTron has black boxes around text and pull down menus at the top of the screen are not visible.  Playable. (StormMesa)
* Shogo full game works, sound is a little fast when characters are talking.
* Shogodemo game launches, cleared env/warp3d/forceversion now mild graphics glitches, sound works in menu then stops once game starts.
* MESS Amidog version runs slightly slow with sound on, rate 11025 frameskip 2 is playable or rate 22050 frameskip 3, runs very fast with sound off, tested with Genesis/Sonic
* Earth2140 - No sound. Sound is there in demo, however.
* Amidi PPC Software Driver works to play Midis via Workbench, using Amidi PPC Software Driver in Exult is very slow.
* Vaxen (PowerUP version of Hexen) runs very slow, -directcgx does not work, Midi and SFX work.

## Not working (yet)
* Shogo full game - Starts up correctly. Turn off triple buffering to avoid screen flickering. Crashes on various time points in the game itself (Mostly already during first level). Seems to miss textures here and there (if I compare software rendering vs Voodoo rendering). The crash is very hard. Sonnet is no longer recognized. Probably overwrites PCI and/or mediator config memory somewhere.
* ADecentPPC - 060 version also does not work on development machine
* Warp3D_CPU_PPC - Crashes with 80000004 guru on opening screen (A6 = 0)
* VICE-WarpOS - Program accesses $0. Apparently, it also crashes original WarpOS (http://www.amigarulez.de/ebay/WOS_Exception.jpg)
* Space0.9b Program looks for a 15-bit mode
* OglBench
* Ifusion Crashes within the DSI exception handler. Pagetable register (SDR1) seems to be incorrectly set up.
* SoftCinema requester opens, detects video dimensions, but crashes when opening video.  Codec included has PPC.library call
* Warp Emulation Suite (aka WES) WarpMameClassic, WarpNeoMAME, WarpNeoMameClassic, WarpNeoPocott launches but crashes within a minute after launch, higher resolutions (640+) go further but still crash and seem slow. -> Should be fixed in 162. Remains slow.  Needs engine testing other than MAME since build 183.
* FPSE games launch but lock up or have severely corrupted graphics in Interpretive mode.  Tested Syndicate and Metal Slug.  Compiler mode crashes shortly after launch.  

## Not yet tested but going to:
* Ffmpeg
* VoxelRace
* Bzip2
* UnRARWOS

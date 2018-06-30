##  Platforms to compile WarpOS software

### Classic WarpOS GCC 2.95.3 available from Aminet
* -warpup when added to the GCC or G++ compiling command and linking command will produce WarpOS code

### MorphOS cross compiler using GCC 6.4, 5.4 and (depreciated) 4.4.5 and G++ 2.95.3.
**Installation:**

* Extract the MOS2WOS package to GG: 
* http://aminet.net/package/dev/gcc/gcc-mos2wos

**Requirements:**

* MorphOS SDK

**Notes:**

* -specs=warpup when added to the GCC or G++ compiling command and linking command will produce WarpOS code under GCC 5.3 or 6.4



* -warpup when added to the GCC or G++ compiling command and linking command will produce WarpOS code under GCC 2.95.3 or 4x


* /gg/os-includeppc should contain the WarpOS system includes (exec, sdl, etc)

###  VBCC WarpOS version
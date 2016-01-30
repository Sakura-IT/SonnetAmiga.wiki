# Building 3rd party software for SonnetAmiga

The SonnetAmiga project aims at API and ABI compatibility with WarpOS. However, due to drastically different hardware architecture, we could not avoid a few minor incompatibilities. These can either be solved by rebuilding software from source, or by patching. 

This article explains the necessary adjustments to development environment. Good knowledge of Amiga development process is expected to understand this document.

## Building C source (using VBCC)

* Install the latest VBCC binaries for AmigaOS 3 and VBCC WarpOS target from http://sun.hasenbraten.de/vbcc/ .
* You **need** to build a newer vlink, the necessary changes to vlink were introduced on 7th dec 2015. Get the daily source snapshot from http://sun.hasenbraten.de/vlink/ .

The `sonnet.o` file distributed in SonnetAmiga archive replaces `warpup.o` from VBCC WarpOS target.

Use `-hunkattr` parameter to vlink, to specify which sections should be place in the Sonnet memory. For example if you wanted to do that for the section "foobar": `-hunkattr foobar=0x2005`.

You might want to use `-M` parameter to vlink to display the section names.
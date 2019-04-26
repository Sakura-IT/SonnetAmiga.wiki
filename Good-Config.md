This is an example of a working Sonnet system.  Configuration is A4000 16MB motherboard towerized with a Mediator Mirage busboard, CSPPC w/128MB, Sonnet 400/1MB w/192MB, Voodoo 3-3000, FM801, RTL8029 10MB NIC, Spider.  

# Environment Variables
## ENV:Picasso96
DisableAmigaBlitter = No             
AreaEndSupport = Yes                   
AlertSupport = Yes  
Experimental = No  
Debug = No    
EnableBootVGA = No   
PlanesToFast = No     
PlanarOnlyDIPFDBUF = No     
ShowModes = All                       
DoNotSetMMU = No            
DirectColorMask = Yes     
BlackSwitching = No  
AmigaVideo = 31kHz                          

## ENV:Mediator
MMU = No     
NoCache = Not Set    
Emulation = Not Set    
Buster = 11     
RadeonMem = 32     
RadeonMemOS = Yes    
VoodooMem = 13    
VoodooMemOS = Yes    
VoodooInt = Yes    
VirgeMem = Not Set     
VirgeInt = Not Set     
Warp3D = No     
Gfxaddr = $62000000     
Force = 1     
Terminator = 0     
Memsize = Not Set     
FastEthernet = 0     
SpiderBuf = 0     

## Common Library Versions:

*** Mediator System Files versions: ***

pci.library - ver.11.0 (11840 bytes)    
MediatorNET.device - ver.2.10 (6176 bytes)    
Radeon.card - file N/A     
Voodoo.card - ver.4.35 (15072 bytes)     
Virge.card - file N/A     
Vendors.txt - ver. info N/A (219437 bytes)     
MedConfig - ver.2.2 (126392 bytes)      

*** Mediator Multimedia CD Files versions: ***

FastEthernet.device - ver.1.25 (7024 bytes)     
mixer.library - ver.1.11 (4016 bytes)     
fm801.audio - ver.4.14 (4156 bytes)   
FM801 - ver. info N/A (1180 bytes)   
sb128.audio - file N/A   
SB128 - file N/A   
SBMixer - file N/A   
tv.library - file N/A   
TV - file N/A   
tv.vhi - file N/A   

*** Spider Files versions: ***

poseidon.library - ver.4.4 (116112 bytes)   
spider.device - ver.3.21 (18560 bytes)   

*** Warp 3D files versions: ***

Warp3D.library - ver.4.2 (67648 bytes)   
Warp3DPPC.library - ver.4.2 (101020 bytes)   

*** Warp 3D for A3/4000 files versions: ***

W3D_Picasso96.library - ver.4.2 (39216 bytes)   
W3D_Picasso96_PPC.library - ver.4.2 (21036 bytes)   
W3D_AvengerBE.library - ver.4.2 (295716 bytes)   
W3D_AvengerBE_PPC.library - ver.4.2 (392596 bytes)   
W3D_AvengerLE.library - ver.4.2 (282312 bytes)   
W3D_AvengerLE_PPC.library - ver.4.2 (359436 bytes)   

*** Other files versions: ***

AmigaOS ROM Update - ver.44.57 (321768 bytes)   
rtg.library - ver.40.4029 (219004 bytes)   
emulation.library - ver.40.389 (39652 bytes)   
Picasso96API.library - ver.2.310 (24520 bytes)   
ahi.device - ver.4.180 (44856 bytes)   
68040.library - ver.46.5 (748 bytes)   
68060.library - ver.46.2 (65012 bytes)   
warp.library - ver.5.1 (21288 bytes)   
ppc.library - ver.46.41 (70148 bytes)   
   
## Showconfig
PROCESSOR:	CPU 68060/68060fpu/68060mmu   
CUSTOM CHIPS:	AA NTSC Alice (id=$0033), AA Lisa (id=$00F8)   
VERS:	Kickstart version 45.57, Exec version 45.20, Disk version 45.3   
RAM:	Node type $A, Attributes $505 (FAST), at $8000000-$FF7FFFF (127.5 meg)   
	Node type $A, Attributes $505 (FAST), at $7000000-$7FFFFFF (16.0 meg)   
	Node type $A, Attributes $2005 (FAST), at $70400000-$7BEFFFFF (187.0 meg)   
	Node type $A, Attributes $703 (CHIP), at $4000-$1FFFFF (~2.0 meg)   
	Node type $A, Attributes $2005 (FAST), at $64D00000-$64EFFFFF (2.0 meg)   
BOARDS:   
 Board (Index Information Ltd):   Prod=2206/33($89E/$21)   
     (@$40000000, size 16meg, subsize same)   
 Board (Index Information Ltd):   Prod=2206/161($89E/$A1)   
     (@$60000000, size 512meg, subsize same)   
 Board + ROM (HD?) (phase 5):   Prod=8512/100($2140/$64) (@$F01060 128K)   


## PCIInfo Result

Pci Device 1:  
   VendorID: $1033  
   VendorName: NEC Electronics  
   DeviceID: $35  
   DeviceName: udp9210 Dual OHCI controllers plus Single EHCI controller  
   ClassCode: $c0310  
   RevisionID: $41  
   InterruptPin: 1  
   SubsystemVendorID: $1033  
   SubsystemID: $35  
   MemSpace0: $60000000 - $60000fff  

Pci Device 2:  
   VendorID: $1033  
   VendorName: NEC Electronics  
   DeviceID: $35  
   DeviceName: udp9210 Dual OHCI controllers plus Single EHCI controller  
   ClassCode: $c0310  
   RevisionID: $41  
   InterruptPin: 2  
   SubsystemVendorID: $1033  
   SubsystemID: $35  
   MemSpace0: $60100000 - $60100fff  

Pci Device 3:  
   VendorID: $1033  
   VendorName: NEC Electronics  
   DeviceID: $e0  
   DeviceName: uPD720100A USB 2.0 Host Controller  
   ClassCode: $c0320  
   RevisionID: $2  
   InterruptPin: 3  
   SubsystemVendorID: $ee4  
   SubsystemID: $89e  
   MemSpace0: $60200000 - $602000ff  

Pci Device 4:  
   VendorID: $1319  
   VendorName: Forte Media  
   DeviceID: $801  
   DeviceName: FM0801 PCI Card MediaForte made in singapore  
   ClassCode: $40100  
   RevisionID: $b2  
   InterruptPin: 2  
   SubsystemVendorID: $1319  
   SubsystemID: $1319  
   IOSpace0: $40c06000 - $40c0607f  

Pci Device 5:  
   VendorID: $1319  
   VendorName: Forte Media  
   DeviceID: $802  
   DeviceName: FM801-as Xwave PCI Joystick  
   ClassCode: $98000  
   RevisionID: $b2  
   InterruptPin: 0  
   SubsystemVendorID: $1319  
   SubsystemID: $1319  
   IOSpace0: $40c06100 - $40c0610f  

Pci Device 6:  
   VendorID: $121a  
   VendorName: 3dfx Interactive Inc  
   DeviceID: $5  
   DeviceName: Voodoo3 All Voodoo3 chips, 3000  
   ClassCode: $30000  
   RevisionID: $1  
   InterruptPin: 3  
   SubsystemVendorID: $121a  
   SubsystemID: $57  
   MemSpace0: $62000000 - $63ffffff  
   MemSpace1: $64000000 - $65ffffff  
   IOSpace2: $40c06200 - $40c062ff  
   RomSpace: $60300000 - $6030ffff  

Pci Device 7:  
   VendorID: $1057  
   VendorName: Motorola  
   DeviceID: $4  
   DeviceName: MPC107 PCI Bridge/Memory Controller for PPC  
   ClassCode: $e0001  
   RevisionID: $12  
   InterruptPin: 4  
   SubsystemVendorID: $0  
   SubsystemID: $0  
   MemSpace0: $70000000 - $7bffffff  
   MemSpace1: $60400000 - $60400fff  
  
Pci Device 8:  
   VendorID: $10ec  
   VendorName: Realtek Semiconductor  
   DeviceID: $8029  
   DeviceName: RTL8029(as)pci ethernet nic windot XPse  
   ClassCode: $20000  
   RevisionID: $0  
   InterruptPin: 1  
   SubsystemVendorID: $10ec  
   SubsystemID: $8029  
   IOSpace0: $40c06300 - $40c0631f  

## MuScan Result
MuScan 46.1 (02.07.2016) © THOR  

68060 MMU detected.  
MMU page size is 0x1000 bytes.  

Memory map:  
0x00000000 - 0x001FFFFF CacheInhibit Imprecise NonSerial   
0x00200000 - 0x00BBFFFF Blank   
0x00BC0000 - 0x00BFFFFF CacheInhibit I/O space   
0x00C00000 - 0x00D7FFFF Blank   
0x00D80000 - 0x00DFFFFF CacheInhibit I/O space   
0x00E00000 - 0x00EFFFFF Blank   
0x00F00000 - 0x00F00FFF CacheInhibit   
0x00F01000 - 0x00F21FFF CacheInhibit I/O space   
0x00F22000 - 0x00F7FFFF CacheInhibit   
0x00F80000 - 0x00FFFFFF ROM CopyBack Remapped to 0x0FEE4000   
0x01000000 - 0x06FFFFFF Blank   
0x07000000 - 0x0801DFFF CopyBack   
0x0801E000 - 0x08020FFF CacheInhibit   
0x08021000 - 0x0FEE3FFF CopyBack   
0x0FEE4000 - 0x0FF63FFF ROM CopyBack   
0x0FF64000 - 0x0FF7FFFF CopyBack   
0x0FF80000 - 0x0FFFFFFF CacheInhibit   
0x10000000 - 0x3FFFFFFF Blank   
0x40000000 - 0x40FFFFFF CacheInhibit I/O space   
0x41000000 - 0x5FFFFFFF Blank   
0x60000000 - 0x7FFFFFFF CacheInhibit I/O space   
0x80000000 - 0xFFEFFFFF Blank   
0xFFF00000 - 0xFFF7FFFF CacheInhibit   
0xFFF80000 - 0xFFFFFFFF Blank   

## MMU-Configuration
SetCacheMode from 0x07000000 size 0x08F80000 Copyback   
SetCacheMode from 0x70000000 size 0x0BB00000 CacheInhibit   
SetCacheMode from 0x00000000 size 0x00200000 CacheInhibit NonSerial Imprecise   
SetCacheMode from 0x64D00000 size 0x00200000 CacheInhibit   
P5Init ;Required for CSPPC, others maybe not, let install script decide

#Ragnarok Section
This is an example of a working Ragnarok system.  Configuration is A4000 16MB motherboard towerized with a Mediator Mirage busboard, CSPPC w/128MB, Ragnarok 950MHz 512MB(with 384MB available), Voodoo 3-3000, FM801, RTL8029 10MB NIC, Spider.  


`Pci Device 1:`
   `VendorID: 033`
   `VendorName: NEC Electronics`
   `DeviceID: 5`
   `DeviceName: udp9210 Dual OHCI controllers plus Single EHCI controller`
   `ClassCode: $c0310`
   `RevisionID: 1`
   `InterruptPin: 1`
   `SubsystemVendorID: 033`
   `SubsystemID: 5`
   `MemSpace0: 0000000 - 0000fff`

`Pci Device 2:`
   `VendorID: 033`
   `VendorName: NEC Electronics`
   `DeviceID: 5`
   `DeviceName: udp9210 Dual OHCI controllers plus Single EHCI controller`
   `ClassCode: $c0310`
   `RevisionID: 1`
   `InterruptPin: 2`
   `SubsystemVendorID: 033`
   `SubsystemID: 5`
   `MemSpace0: 0100000 - 0100fff`

`Pci Device 3:`
   `VendorID: 033`
   `VendorName: NEC Electronics`
   `DeviceID: $e0`
   `DeviceName: uPD720100A USB 2.0 Host Controller`
   `ClassCode: $c0320`
   `RevisionID: `
   `InterruptPin: 3`
   `SubsystemVendorID: $ee4`
   `SubsystemID: 9e`
   `MemSpace0: 0200000 - 02000ff`

`Pci Device 4:`
   `VendorID: 319`
   `VendorName: Forte Media`
   `DeviceID: 01`
   `DeviceName: FM0801 PCI Card MediaForte made in singapore`
   `ClassCode: 0100`
   `RevisionID: $b2`
   `InterruptPin: 2`
   `SubsystemVendorID: 319`
   `SubsystemID: 319`
   `IOSpace0: 0c06000 - 0c0607f`

`Pci Device 5:`
   `VendorID: 319`
   `VendorName: Forte Media`
   `DeviceID: 02`
   `DeviceName: FM801-as Xwave PCI Joystick`
   `ClassCode: 8000`
   `RevisionID: $b2`
   `InterruptPin: 0`
   `SubsystemVendorID: 319`
   `SubsystemID: 319`
   `IOSpace0: 0c06100 - 0c0610f`

`Pci Device 6:`
   `VendorID: 21a`
   `VendorName: 3dfx Interactive Inc`
   `DeviceID: `
   `DeviceName: Voodoo3 All Voodoo3 chips, 3000`
   `ClassCode: 0000`
   `RevisionID: `
   `InterruptPin: 3`
   `SubsystemVendorID: 21a`
   `SubsystemID: 7`
   `MemSpace0: 2000000 - 3ffffff`
   `MemSpace1: 4000000 - 5ffffff`
   `IOSpace2: 0c06200 - 0c062ff`
   `RomSpace: 0300000 - 030ffff`

`Pci Device 7:`
   `VendorID: 057`
   `VendorName: Motorola`
   `DeviceID: 80b`
   `DeviceName: Unknown`
   `ClassCode: 0000`
   `RevisionID: `
   `InterruptPin: 4`
   `SubsystemVendorID: `
   `SubsystemID: 057`
   `MemSpace0: 0400000 - 0400fff`
   `MemSpace1: 0500000 - 0500fff`
   `MemSpace2: 0000000 - fffffff`
   `MemSpace3: 0600000 - 063ffff`
   `MemSpace4: 8000000 - fffffff`

`Pci Device 8:`
   `VendorID: 0ec`
   `VendorName: Realtek Semiconductor`
   `DeviceID: 029`
   `DeviceName: RTL8029(as)pci ethernet nic windot XPse`
   `ClassCode: 0000`
   `RevisionID: `
   `InterruptPin: 1`
   `SubsystemVendorID: 0ec`
   `SubsystemID: 029`
   `IOSpace0: 0c06300 - 0c0631f`

MMU-Configuration

SetCacheMode from 0x07000000 size 0x08F80000 Copyback
;SetCacheMode from 0x70480000 size 0x0FA7FFFF CacheInhibit
SetCacheMode from 0x60400000 size 0x00000FFF CacheInhibit
SetCacheMode from 0x60500000 size 0x00000FFF CacheInhibit
SetCacheMode from 0x60600000 size 0x0003FFFF CacheInhibit
;SetCacheMode from 0x68480000 size 0x03A7FFFF CacheInhibit
;SetCacheMode from 0x68480000 size 0x1797FFFF CacheInhibit
SetCacheMode from 0x00000000 size 0x00200000 CacheInhibit NonSerial Imprecise
SetCacheMode from 0x64D00000 size 0x00200000 CacheInhibit

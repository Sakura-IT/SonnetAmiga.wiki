# Environment Variables:
## ENV:Picasso96
DisableAmigaBlitter No             
AreaEndSupport Yes                   
AlertSupport Yes  
Experimental No  
Debug No    
EnableBootVGA No 
PlanesToFast No     
PlanarOnlyDIPFDBUF No     
ShowModes All                       
DoNotSetMMU No            
DirectColorMask Yes     
BlackSwitching No 
AmigaVideo 31kHz                          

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
   
# PCIInfo Result:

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



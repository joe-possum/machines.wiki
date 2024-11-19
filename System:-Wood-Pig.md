![pm7500](https://github.com/user-attachments/assets/6ee8960c-36b3-4b3d-867c-e70ca8ddf069)

![7500-rear](https://github.com/user-attachments/assets/36cf1f09-813b-4fd5-bf64-1f9052f7de26)

* [VGA KVM](Switches#eKL81UA) channel 6

# L2 Cache
L2 Cache | Whetstone/s | Dhrystone/s | Cycle/s | Sieve/s | Sort
---------|-------------|-------------|---------|---------|-------
None     | 51,448k     | 115,087     | 779     | 558     | 22.5 ms
256k     | 53,048k     | 119,797     | 1,266.  | 575     | 21.9 ms

# Open Firmware
<pre>
0 > setenv load-base 600000  ok
0 > setenv real-base f00000  ok
0 > reset-all 
Open Firmware, 1.0.5
To continue booting the MacOS type:
BYE<return>
To continue booting from the default boot device type:
BOOT<return>
 ok
0 > boot enet:,ofwboot.xcf enet:192.168.0.159,/netbsd,192.168.0.61 -d
0.5,ofwboot.xcfloading XCOFF
tsize=10280 dsize=23C bsize=28F5 entry=E00000 
SECTIONS:
.text    00E00000 00E00000 00010280 00001000
.pad     00E10274 00E10274 00000D80 00011280
.data    00E11000 00E11000 0000023C 00012000
.bss     00E11240 00E11240 000028F5 00000000
.debug_l 00000000 00000000 00011AC7 0001223C
.debug_s 00000000 00000000 00004F0C 00023D03
.gnu.att 00000000 00000000 00000010 00028C0F
.ident   00000000 00000000 000000AD 00028C1F
.debug_i 00000000 00000000 00022214 00028CCC
.debug_a 00000000 00000000 00007673 0004AEE0
.debug_l 00000000 00000000 000143FC 00052553
.debug_a 00000000 00000000 000008E8 0006694F                                    
.debug_r 00000000 00000000 00001049 00067237                                    
.debug_f 00000000 00000000 000027A0 00068280                                    
loading .text, done..                                                           
loading .data, done..                                                           
clearing .bss, done..                                                           
                                                                                
>> NetBSD/macppc OpenFirmware Boot, Revision 1.14 (Thu Mar 28 08:33:33 UTC 2024)
>> Open Firmware version 1.x                                                    
>> Open Firmware running in virtual-mode.                                       
file: 192.168.0.159,Using IP address: 192.168.0.61                              
root addr=192.168.0.5 path=/mnt/woodpig                                         
5770804+119620=0x59e570                                                         
 start=0x100000                                                                 
[   1.0000000] Copyright (c) 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003,    
[   1.0000000]     2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013,  
[   1.0000000]     2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023,  
[   1.0000000]     2024                                                         
[   1.0000000]     The NetBSD Foundation, Inc.  All rights reserved.            
[   1.0000000] Copyright (c) 1982, 1986, 1989, 1991, 1993                       
[   1.0000000]     The Regents of the University of California.  All rights res.
                                                                                
[   1.0000000] NetBSD 10.0 (INSTALL_601) #0: Thu Mar 28 08:33:33 UTC 2024       
[   1.0000000]  mkrepro@mkrepro.NetBSD.org:/usr/src/sys/arch/macppc/compile/INS1
[   1.0000000] total memory = 208 MB                                            
[   1.0000000] avail memory = 194 MB                                            
[   1.0000000] found Grand Central PIC at f3000000                              
e[   1.0000000] bootpath: ��                                                    
[   1.0000000] mainbus0 (root)                                                  
[   1.0000000] bandit0 at mainbus0                                              
[   1.0000000] pci0 at bandit0 bus 0                                            
[   1.0000000] pchb0 at pci0 dev 11 function 0                                  
[   1.0000000] pchb0: vendor 106b product 0001 (rev. 0x03)                      
[   1.0000000] ohci0 at pci0 dev 14 function 0: vendor 1045 product c861 (rev. )
[   1.0000000] ohci0: interrupting at irq 24                                    
[   1.0000000] ohci0: OHCI version 1.0, legacy support                          
[   1.0000000] usb0 at ohci0: USB revision 1.0                                  
[   1.0000000] obio0 at pci0 dev 16 function 0: addr 0xf3000000                 
[   1.0000000] esp0 at obio0 offset 0x10000 irq 12: NCR53C94, 25MHz, SCSI ID 7  
[   1.0000000] scsibus0 at esp0: 8 targets, 8 luns per target                   
[   1.0000000] mc0 at obio0 offset 0x11000: irq 14,2,3: address 08:00:07:ef:1a:4
[   1.0000000] zsc0 at obio0 irq 15,16                                          
[   1.0000000] zstty0 at zsc0 channel 0 (console i/o)                           
[   1.0000000] zstty1 at zsc0 channel 1                                         
[   1.0000000] awacs at obio0 offset 0x14000 not configured                     
[   1.0000000] swim3 at obio0 offset 0x15000 not configured                     
[   1.0000000] cuda0 at obio0 offset 0x16000 irq 18                             
[   1.0000000] nadb0 at cuda0: Apple Desktop Bus                                
[   1.0000000] iic0 at cuda0: I2C bus                                           
[   1.0000000] mesh0 at obio0 offset 0x18000 irq 13: 50MHz, SCSI ID 7           
[   1.0000000] scsibus1 at mesh0: 8 targets, 8 luns per target                  
[   1.0000000] nvram0 at obio0 offset 0x1d000                                   
[   1.0000000] bandit1 at mainbus0                                              
[   1.0000000] pci1 at bandit1 bus 1                                            
[   1.0000000] genfb0 at pci1 dev 11 function 0: vendor 106b product 0003 (rev.)
[   1.0000000] vendor 106b product 0004 (undefined, subclass 0x00, revision 0x0d
[   1.0000000] vmmask 7f800000 schedmask 7f800000 highmask 7f800000             
[   1.0000039] scsibus0: waiting 2 seconds for devices to settle...             
[   1.0000039] scsibus1: waiting 2 seconds for devices to settle...             
[   1.0003925] WARNING: system needs entropy for security; see entropy(7)       
[   1.0021108] uhub0 at usb0: NetBSD (0x0000) OHCI root hub (0x0000), class 9/01
[   1.0033609] adbkbd0 at nadb0 addr 2: extended keyboard                       
[   1.0036734] wskbd0 at adbkbd0 mux 1                                          
[   1.0036734] wsmouse0 at adbkbd0 mux 0                                        
[   1.0036734] adbms0 at nadb0 addr 3: EMP mouse <@200> 1-button, 200 dpi       
[   1.9963297] wsmouse1 at adbms0 mux 0                                         
[   3.0036734] esp0: illegal command: 0x0 (state 2, phase 3, prevphase 1)       
[   5.0029705] esp0: illegal command: 0x0 (state 2, phase 3, prevphase 1)       
[   5.0031271] mesh0 target 0: rejecting extended message 0x1                   
[   5.0031271] mesh0: error 40 00                                               
[   5.0031271] mesh0: unexpected disconnect                                     
[   5.0031271] probe(mesh0:0:0:0): generic HBA error                            
[   5.0035966] sd0 at scsibus1 target 0 lun 0: <IBM-PSG, ST318436LC    !#, 3147d
[   5.0035966] sd0: 17357 MB, 14384 cyl, 6 head, 411 sec, 512 bytes/sect x 3554s
[   6.9965641] cd0 at scsibus1 target 3 lun 0: <MATSHITA, CD-ROM CR-8005, 2.0h>e
[   8.0012516] boot device: <unknown>                                           
[   8.0012516] root on md0a dumps on md0b                                       
[   8.0012516] root file system type: ffs                                       
[   8.0012516] kern.module.path=/stand/macppc/10.0/modules                      
[   8.0017986] cuda0: unable to read a sane RTC value                           
[   8.0017986] WARNING: preposterous TOD clock time                             
[   8.0017986] WARNING: using filesystem time                                   
[   8.0022312] WARNING: CHECK AND RESET THE DATE!                               
erase ^H, werase ^W, kill ^U, intr ^C, status ^T                                
Terminal type? [vt100] [  12.0036741] entropy: best effort                      
                                                                                
Erase is backspace.                                                             
(I)nstall, (S)hell or (H)alt ? 
</pre>

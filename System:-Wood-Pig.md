<img width="180" height="90" alt="image" src="https://github.com/user-attachments/assets/27265b01-4cf7-4a3d-82e4-5f028217a9cd" />

![pm7500](https://github.com/user-attachments/assets/6ee8960c-36b3-4b3d-867c-e70ca8ddf069)

![7500-rear](https://github.com/user-attachments/assets/36cf1f09-813b-4fd5-bf64-1f9052f7de26)

* [VGA KVM](Switches#eKL81UA) channel 6
* [[Mac OS]] 9.0.4
* [Apple](Apple-Computers) Power Macintosh 7500
* [Everymac](https://everymac.com/systems/apple/powermac/specs/powermac_7500_100.html)
* [[Open Firmware]] 1.0.5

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
0 > boot enet:,ofwboot.xcf file: 192.168.0.5,ofwboot.xcfloading XCOFF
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
file: 192.168.0.5,ofwboot.xcfUsing IP address: 192.168.0.61                                                                                                 
root addr=192.168.0.5 path=/mnt/woodpig                                                                                                                     
4636740+144236 [225520+216916]=0x4fb8d8                                                                                                                     
 start=0x100000                                                                                                                                             
[   1.0000000] Copyright (c) 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003,                                                                                
[   1.0000000]     2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013,                                                                              
[   1.0000000]     2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023,                                                                              
[   1.0000000]     2024                                                                                                                                     
[   1.0000000]     The NetBSD Foundation, Inc.  All rights reserved.                                                                                        
[   1.0000000] Copyright (c) 1982, 1986, 1989, 1991, 1993                                                                                                   
[   1.0000000]     The Regents of the University of California.  All rights reserved.                                                                       
                                                                                                                                                            
[   1.0000000] NetBSD 10.0 (GENERIC_601) #0: Thu Mar 28 08:33:33 UTC 2024                                                                                   
[   1.0000000]  mkrepro@mkrepro.NetBSD.org:/usr/src/sys/arch/macppc/compile/GENERIC_601                                                                     
[   1.0000000] total memory = 208 MB                                                                                                                        
[   1.0000000] avail memory = 195 MB                                                                                                                        
[   1.0000000] found Grand Central PIC at f3000000                                                                                                          
[   1.0000000] bootpath: enet/netbsd                                                                                                                        
[   1.0000000] mainbus0 (root)                                                                                                                              
[   1.0000000] bandit0 at mainbus0                                                                                                                          
[   1.0000000] pci0 at bandit0 bus 0                                                                                                                        
[   1.0000000] pchb0 at pci0 dev 11 function 0                                                                                                              
[   1.0000000] pchb0: Apple Computer Bandit Host-PCI Bridge (rev. 0x03)                                                                                     
[   1.0000000] ohci0 at pci0 dev 14 function 0: Opti 82C861 (rev. 0x10)                                                                                     
[   1.0000000] ohci0: interrupting at irq 24                                                                                                                
[   1.0000000] ohci0: OHCI version 1.0, legacy support                                                                                                      
[   1.0000000] usb0 at ohci0: USB revision 1.0                                                                                                              
[   1.0000000] obio0 at pci0 dev 16 function 0: addr 0xf3000000                                                                                             
[   1.0000000] esp0 at obio0 offset 0x10000 irq 12: NCR53C94, 25MHz, SCSI ID 7                                                                              
[   1.0000000] scsibus0 at esp0: 8 targets, 8 luns per target                                                                                               
[   1.0000000] mc0 at obio0 offset 0x11000: irq 14,2,3: address 08:00:07:ef:1a:d4                                                                           
[   1.0000000] zsc0 at obio0 irq 15,16                                                                                                                      
[   1.0000000] zstty0 at zsc0 channel 0 (console i/o)                                                                                                       
[   1.0000000] zstty1 at zsc0 channel 1                                                                                                                     
[   1.0000000] awacs0 at obio0 offset 0x14000: irq 17,8,9                                                                                                   
[   1.0000000] awacs0: speaker                                                                                                                              
[   1.0000000] audio0 at awacs0: playback, capture, full duplex                                                                                             
[   1.0000000] audio0: slinear_be:16 2ch 44100Hz, blk 4096 bytes (23.2ms) for playback                                                                      
[   1.0000000] audio0: slinear_be:16 2ch 44100Hz, blk 4096 bytes (23.2ms) for recording                                                                     
[   1.0000000] spkr0 at audio0: PC Speaker (synthesized)                                                                                                    
[   1.0000000] wsbell at spkr0 not configured                                                                                                               
[   1.0000000] swim3 at obio0 offset 0x15000 not configured                                                                                                 
[   1.0000000] cuda0 at obio0 offset 0x16000 irq 18                                                                                                         
[   1.0000000] nadb0 at cuda0: Apple Desktop Bus                                                                                                            
[   1.0000000] iic0 at cuda0: I2C bus                                                                                                                       
[   1.0000000] mesh0 at obio0 offset 0x18000 irq 13: 50MHz, SCSI ID 7                                                                                       
[   1.0000000] scsibus1 at mesh0: 8 targets, 8 luns per target                                                                                              
[   1.0000000] nvram0 at obio0 offset 0x1d000                                                                                                               
[   1.0000000] bandit1 at mainbus0                                                                                                                          
[   1.0000000] pci1 at bandit1 bus 1                                                                                                                        
[   1.0000000] genfb0 at pci1 dev 11 function 0: Apple Computer Control (rev. 0x00)                                                                         
[   1.0000000] Apple Computer PlanB (undefined, subclass 0x00, revision 0x01) at pci1 dev 13 function 0 not configured                                      
[   1.0000000] vmmask 7f300000 schedmask 7ff00000 highmask 7ff00000                                                                                         
[   1.0000039] scsibus0: waiting 2 seconds for devices to settle...                                                                                         
[   1.0000039] scsibus1: waiting 2 seconds for devices to settle...                                                                                         
[   1.0003928] WARNING: system needs entropy for security; see entropy(7)                                                                                   
[   1.0021109] uhub0 at usb0: NetBSD (0x0000) OHCI root hub (0x0000), class 9/0, rev 1.00/1.00, addr 1                                                      
[   1.0033610] adbkbd0 at nadb0 addr 2: extended keyboard                                                                                                   
[   1.0036735] wskbd0 at adbkbd0 mux 1                                                                                                                      
[   1.0036735] wsmouse0 at adbkbd0 mux 0                                                                                                                    
[   1.0036735] adbms0 at nadb0 addr 3: EMP mouse <@200> 1-button, 200 dpi                                                                                   
[   1.0041423] wsmouse1 at adbms0 mux 0                                                                                                                     
[   3.0036737] esp0: illegal command: 0x0 (state 2, phase 3, prevphase 1)                                                                                   
[   4.0070333] esp0: illegal command: 0x0 (state 2, phase 3, prevphase 1)                                                                                   
[   4.0072682] esp0: illegal command: 0x0 (state 2, phase 3, prevphase 1)                                                                                   
[   5.0037523] sd0 at scsibus1 target 1 lun 0: <QUANTUM, BlueSCSI Pico, 1.0> disk fixed                                                                     
[   5.0037523] sd0: 2048 MB, 261 cyl, 255 head, 63 sec, 512 bytes/sect x 4194400 sectors                                                                    
sd0: WARNING: clamping number of blocks to 512 (was 4194399)                                                                                                
[   5.0045340] dk0 at sd0: "untitled", 4193686 blocks at 704, type: hfs                                                                                     
[   6.0010179] cd0 at scsibus1 target 3 lun 0: <MATSHITA, CD-ROM CR-8005, 2.0h> cdrom removable                                                             
[   7.0057836] WARNING: 1 error while detecting hardware; check system log.                                                                                 
[   7.0057836] boot device: mc0                                                                                                                             
[   7.0057836] root on mc0                                                                                                                                  
[   7.0061879] nfs_boot: trying DHCP/BOOTP                                                                                                                  
[  10.0061746] nfs_boot: DHCP next-server: 192.168.0.5                                                                                                      
[  10.0061746] nfs_boot: my_addr=192.168.0.61                                                                                                               
[  10.0061746] nfs_boot: my_mask=255.255.255.0                                                                                                              
[  10.0061746] nfs_boot: gateway=0.0.0.0                                                                                                                    
[  16.0061753] root on asus:/mnt/woodpig                                                                                                                    
[  16.0061753] root file system type: nfs                                                                                                                   
[  16.0061753] kern.module.path=/stand/macppc/10.0/modules                                                                                                  
[  19.0071150] entropy: best effort                                                                                                                         
Created tmpfs /dev (1261568 byte, 2432 inodes)                                                                                                              
Tue Nov 19 16:35:58 CST 2024                                                                                                                                
Not checking /: fs_passno = 0 in /etc/fstab                                                                                                                 
Setting sysctl variables:                                                                                                                                   
ddb.onpanic: 1 -> 0                                                                                                                                         
Starting file system checks:                                                                                                                                
random_seed: /var/db/entropy-file: Not present; creating                                                                                                    
Saved entropy to /var/db/entropy-file.                                                                                                                      
Waiting for entropy...done                                                                                                                                  
Setting tty flags.                                                                                                                                          
Starting network.                                                                                                                                           
Hostname: Wood-Pig                                                                                                                                          
IPv6 mode: host                                                                                                                                             
Configuring network interfaces:.                                                                                                                            
Adding interface aliases:.                                                                                                                                  
add net default: gateway 192.168.0.1                                                                                                                        
Waiting for duplicate address detection to finish...                                                                                                        
Building databases: dev, utmp, utmpx, services.                                                                                                             
Starting syslogd.                                                                                                                                           
Mounting all file systems...                                                                                                                                
Clearing temporary files.                                                                                                                                   
Checking quotas: done.                                                                                                                                      
swapctl: WARNING: /swap is readable by the world                                                                                                            
swapctl: adding /swap as swap device at priority 0                                                                                                          
Starting virecover.                                                                                                                                         
Checking for core dump...                                                                                                                                   
savecore: no core dump (no dumpdev)                                                                                                                         
Starting local daemons:.                                                                                                                                    
Updating motd.                                                                                                                                              
Starting powerd.                                                                                                                                            
postfix: rebuilding /etc/mail/aliases (missing /etc/mail/aliases.db)                                                                                        
Starting postfix.                                                                                                                                           
postfix/postlog: starting the Postfix mail system                                                                                                           
Starting inetd.                                                                                                                                             
Starting cron.                                                                                                                                              
Tue Nov 19 16:37:45 CST 2024                                                                                                                                
Nov 19 16:37:46 Wood-Pig getty[1397]: /dev/ttyE0: Device not configured                                                                                     
Nov 19 16:37:46 Wood-Pig getty[1057]: /dev/ttyE1: Device not configured                                                                                     
Nov 19 16:37:46 Wood-Pig getty[1135]: /dev/ttyE2: Device not configured                                                                                     
                                                                                                                                                            
NetBSD/macppc (Wood-Pig) (ttyZ0)                                                                                                                            
                                                                                                                                                            
login: Nov 19 16:37:46 Wood-Pig getty[1812]: /dev/ttyE3: Device not configured                                                                              
                                                                                                                                                            
                                                                                                                                                            
NetBSD/macppc (Wood-Pig) (ttyZ0)                                                                                                                            
                                                                                                                                                            
login: root                                                                                                                                                 
Nov 19 16:38:13 Wood-Pig login: ROOT LOGIN (root) on tty ttyZ0                                                                                              
Copyright (c) 1996, 1997, 1998, 1999, 2000, 2001, 2002, 2003,                                                                                               
    2004, 2005, 2006, 2007, 2008, 2009, 2010, 2011, 2012, 2013,                                                                                             
    2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023,                                                                                             
    2024                                                                                                                                                    
    The NetBSD Foundation, Inc.  All rights reserved.                                                                                                       
Copyright (c) 1982, 1986, 1989, 1991, 1993                                                                                                                  
    The Regents of the University of California.  All rights reserved.                                                                                      
                                                                                                                                                            
NetBSD 10.0 (GENERIC_601) #0: Thu Mar 28 08:33:33 UTC 2024                                                                                                  
                                                                                                                                                            
Welcome to NetBSD!                                                                                                                                          
                                                                                                                                                            
We recommend that you create a non-root account and use su(1) for root access.                                                                              
Wood-Pig# 
</pre>

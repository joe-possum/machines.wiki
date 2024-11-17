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
0 > boot enet:,ofwboot.xcf enet:,/netbsd-INSTALL_601 file: 192.168.0.5,ofwboot--
TFTP timeoutloading XCOFF                                                       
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
BOOTP failed                                                                    
open enet:,/netbsd-INSTALL_601: Device not configured                           
Boot: 
</pre>

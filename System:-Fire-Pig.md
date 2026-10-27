<img width="321" height="365" alt="image" src="https://github.com/user-attachments/assets/38df2050-490c-4d7f-87a1-3ade84e2159b" />

* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/mac_mini/specs/mac_mini_cd_1.66.html)

### Benchmarks
* [Coremark](Benchmark%3a-Coremark) --- 6641 GCC 12.2
* [Geekbench 2](Geekbench#geekbench-2) --- 2136 MacOS
* [Geekbench 3](Geekbench#geekbench-3) --- 723 / 1353 Debian 12

# Boot
Boot is via EFI (version MM11.88Z.0055.B08.0610121326).  Installed [rEFInd](https://sourceforge.net/projects/refind/) version 0.14 from Mac OS.  Subsequently, rEFInd scans for EFI bootable OS.

# Linux
Last Debian version supported is Bookworm/12.  Installing Debian requires a special debian-mac-12.15.0-i386-netinst.iso.  This works on CDROM, not sure about USB.

### neofetch
```
       _,met$$$$$gg.          root@Fire-Pig 
    ,g$$$$$$$$$$$$$$$P.       ------------- 
  ,g$$P"     """Y$$.".        OS: Debian GNU/Linux 12 (bookworm) i686 
 ,$$P'              `$$$.     Host: Macmini1,1 1.0 
',$$P       ,ggs.     `$$b:   Kernel: 6.1.0-54-686-pae 
`d$$'     ,$P"'   .    $$$    Uptime: 5 hours, 38 mins 
 $$P      d$'     ,    $$P    Packages: 1311 (dpkg) 
 $$:      $$.   -    ,d$$'    Shell: bash 5.2.15 
 $$;      Y$b._   _,d$P'      Resolution: 1920x1200 
 Y$$.    `.`"Y$$$$P"'         Terminal: /dev/pts/1 
 `$$b      "-.__              CPU: Genuine Intel T2300 (2) @ 1.667GHz 
  `Y$$                        GPU: Intel Mobile 945GM/GMS/GME, 943/940GML Express 
   `Y$$.                      Memory: 205MiB / 417MiB 
     `$$b.
       `Y$$b.                                         
          `"Y$b._                                     
              `"""
```
## Bluetooth HCI MacBookPro (HID mode)
If BlueZ is not installed, Bluetooth device is placed in HID mode to allow wireless keyboard/mouse during boot menus.  See [Bluetooth Fix](https://www.insanelymac.com/forum/topic/12293-bluetooth-fix/)
### lsusb
```
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 005 Device 003: ID 05ac:8240 Apple, Inc. Built-in IR Receiver
Bus 005 Device 002: ID 05ac:1000 Apple, Inc. Bluetooth HCI MacBookPro (HID mode)
Bus 005 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
Bus 004 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
Bus 003 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
Bus 001 Device 003: ID 05ac:0204 Apple, Inc. Apple Extended USB Keyboard
Bus 001 Device 002: ID 05ac:1002 Apple, Inc. Extended Keyboard Hub [Mitsumi]
Bus 001 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub
```
BlueZ package includes a UDEV rule to switch Bluetooth device to HCI mode.  Replacing HID device.
```
Bus 005 Device 004: ID 05ac:8205 Apple, Inc. Bluetooth HCI
```

# MacOS

### Hardware Overview:                                                             
<pre>                                                                               
  Model Name:	Mac mini                                                         
  Model Identifier:	Macmini1,1                                                 
  Processor Name:	Intel Core Duo                                               
  Processor Speed:	1.66 GHz                                                    
  Number Of Processors:	1                                                      
  Total Number Of Cores:	2                                                     
  L2 Cache:	2 MB                                                               
  Memory:	512 MB                                                               
  Bus Speed:	667 MHz                                                           
  Boot ROM Version:	MM11.0055.B08                                              
  SMC Version:	1.3f4                                                           
  Serial Number:	YM7270SCW0A                                                   
</pre>
                                                                               
### ATA Bus                                                                      
<pre>                                                                               
MATSHITACD-RW  CW-8124:                                                        
                                                                               
  Model:	MATSHITACD-RW  CW-8124                                                
  Revision:	DACH                                                               
  Serial Number:	                                                              
  Detachable Drive:	No                                                         
  Protocol:	ATAPI                                                              
  Unit Number:	0                                                               
  Socket Type:	Internal                                                        
  Low Power Polling:	Yes                                                       
</pre>
                                                                               
### Bluetooth                                                                      
<pre>
Apple Bluetooth Software Version:	2.0.0f20                                     
  Hardware Settings:                                                           
  Mac Mini?M-^ M-^9s Mac mini:                                                 
  Address:	00-1b-63-44-9a-87                                                   
  Manufacturer:	Cambridge Silicon Radio                                        
  Firmware Version:	3.1965 (3.1965)                                            
  Bluetooth Power:	On                                                          
  Discoverable:	Yes                                                            
  HCI Version:	3 ($3)                                                          
  HCI Revision:	1965 ($7ad)                                                    
  LMP Version:	3 ($3)                                                          
  LMP Subversion:	1965 ($7ad)                                                  
  Device Type (Major):	Computer                                                
  Device Type (Complete):	Macintosh Desktop                                    
  Composite Class Of Device:	3154180 ($302104)                                 
  Device Class (Major):	1 ($1)                                                 
  Device Class (Minor):	1 ($1)                                                 
  Service Class:	385 ($181)                                                    
  Requires Authentication:	No                                                  
  Services:                                                                    
  Bluetooth File Transfer:                                                     
  Folder other devices can browse:	~/Public                                    
  Requires Authentication:	Yes                                                 
  State:	Enabled                                                               
  Bluetooth File Exchange:                                                     
  Folder for accepted items:	~/Downloads                                       
  Requires Authentication:	No                                                  
  When other items are accepted:	Ask                                           
  When PIM items are accepted:	Ask                                             
  When receiving items:	Prompt for each file                                   
  State:	Enabled                                                               
  Incoming Serial Ports:                                                       
  Serial Port 1:                                                               
  Name:	Bluetooth-PDA-Sync                                                     
  RFCOMM Channel:	3                                                            
  Requires Authentication:	No                                                  
  Outgoing Serial Ports:                                                       
  Serial Port 1:                                                               
  Address:	                                                                    
  Name:	Bluetooth-Modem                                                        
  RFCOMM Channel:	0                                                            
  Requires Authentication:	No                                                  
</pre>
                                                                               
### Disk Burning                                                               
<pre>
MATSHITA CD-RW  CW-8124:                                                       
                                                                               
  Firmware Revision:	DACH                                                      
  Interconnect:	ATAPI                                                          
  Burn Support:	Yes (Apple Shipping Drive)                                     
  Cache:	2048 KB                                                               
  Reads DVD:	Yes                                                               
  CD-Write:	-R, -RW                                                            
  Write Strategies:	CD-TAO, CD-SAO, CD-Raw                                     
  Media:	Insert media and refresh to show available burn speeds                
</pre>
                                                                               
### Firewire                                                                   
<pre>
FireWire Bus:                                                                  
                                                                               
  Maximum Speed:	Up to 400 Mb/sec                                              
</pre>
                                                                               
### Graphics/Displays                                                          
<pre>
Intel GMA 950:                                                                 
                                                                               
  Chipset Model:	GMA 950                                                       
  Type:	Display                                                                
  Bus:	Built-In                                                                
  VRAM (Total):	64 MB of shared system memory                                  
  Vendor:	Intel (0x8086)                                                       
  Device ID:	0x27a2                                                            
  Revision ID:	0x0003                                                          
  Displays:                                                                    
EA241WM:                                                                       
  Resolution:	1920 x 1200 @ 60 Hz                                              
  Depth:	32-bit Color                                                          
  Core Image:	Hardware Accelerated                                             
  Main Display:	Yes                                                            
  Mirror:	Off                                                                  
  Online:	Yes                                                                  
  Quartz Extreme:	Supported                                                    
  Rotation:	Supported                                                          
  Television:	Yes                                                              
</pre>
                                                                               
### Serial ATA                                                                 
<pre>
Intel ICH7-M AHCI:                                                             
                                                                               
  Vendor:	Intel                                                                
  Product:	ICH7-M AHCI                                                         
  Speed:	1.5 Gigabit                                                           
  Description:	AHCI Version 1.10 Supported                                     
                                                                               
ST96812AS:                                                                     
                                                                               
  Capacity:	55.89 GB                                                           
  Model:	ST96812AS                                                             
  Revision:	7.01                                                               
  Serial Number:	5PJAW6KW                                                      
  Native Command Queuing:	Yes                                                  
  Queue Depth:	32                                                              
  Removable Media:	No                                                          
  Detachable Drive:	No                                                         
  BSD Name:	disk0                                                              
  Mac OS 9 Drivers:	No                                                         
  Partition Map Type:	GPT (GUID Partition Table)                               
  S.M.A.R.T. status:	Verified                                                  
  Volumes:                                                                     
Leopard:                                                                       
  Capacity:	55.57 GB                                                           
  Available:	43.69 GB                                                          
  Writable:	Yes                                                                
  File System:	Journaled HFS+                                                  
  BSD Name:	disk0s2                                                            
  Mount Point:	/                                                               
</pre>
                                                                               
### Network                                                                    
<pre>
AirPort:                                                                       
                                                                               
  Type:	AirPort                                                                
  Hardware:	AirPort                                                            
  BSD Device Name:	en1                                                         
  IPv4:                                                                        
  Configuration Method:	DHCP                                                   
  IPv6:                                                                        
  Configuration Method:	Automatic                                              
  Proxies:                                                                     
  Exceptions List:	*.local, 169.254/16                                         
  FTP Passive Mode:	Yes                                                        
  Ethernet:                                                                    
  MAC Address:	00:17:f2:fc:8a:cb                                               
  Media Options:	                                                              
  Media Subtype:	Auto Select                                                   
                                                                               
Bluetooth:                                                                     
                                                                               
  Type:	PPP (PPPSerial)                                                        
  Hardware:	Modem                                                              
  BSD Device Name:	Bluetooth-Modem                                             
  IPv4:                                                                        
  Configuration Method:	PPP                                                    
  IPv6:                                                                        
  Configuration Method:	Automatic                                              
  Proxies:                                                                     
  FTP Passive Mode:	Yes                                                        
                                                                               
Ethernet:                                                                      
                                                                               
  Type:	Ethernet                                                               
  Hardware:	Ethernet                                                           
  BSD Device Name:	en0                                                         
  IPv4 Addresses:	192.168.0.60                                                 
  IPv4:                                                                        
  Addresses:	192.168.0.60                                                      
  Configuration Method:	DHCP                                                   
  Interface Name:	en0                                                          
  NetworkSignature:	IPv4.Router=192.168.0.1;IPv4.RouterHardwareAddress=bc:98:df
:f5:91:8d                                                                      
  Router:	192.168.0.1                                                          
  Subnet Masks:	255.255.255.0                                                  
  IPv6:                                                                        
  Addresses:	2603:8080:0f00:2900:0216:cbff:feaa:aa3f                           
  Configuration Method:	Automatic                                              
  Flags:	32832                                                                 
  Interface Name:	en0                                                          
  Prefix Length:	64                                                            
  Router:	fe80:0000:0000:0000:be98:dfff:fef5:918d                              
  DNS:                                                                         
  Domain Name:	austin.rr.com                                                   
  Server Addresses:	209.18.47.61, 209.18.47.62                                 
  DHCP Server Responses:                                                       
  Domain Name:	austin.rr.com                                                   
  Domain Name Servers:	209.18.47.61,209.18.47.62                               
  Lease Duration (seconds):	0                                                  
  DHCP Message Type:	0x05                                                      
  Routers:	192.168.0.1                                                         
  Server Identifier:	192.168.0.1                                               
  Subnet Mask:	255.255.255.0                                                   
  Proxies:                                                                     
  Exceptions List:	*.local, 169.254/16                                         
  FTP Passive Mode:	Yes                                                        
  Ethernet:                                                                    
  MAC Address:	00:16:cb:aa:aa:3f                                               
  Media Options:	Full Duplex, flow-control                                     
  Media Subtype:	100baseTX                                                     
  ipv6_address:	2603:8080:0f00:2900:0216:cbff:feaa:aa3f                        
                                                                               
FireWire:                                                                      
                                                                               
  Type:	FireWire                                                               
  Hardware:	FireWire                                                           
  BSD Device Name:	fw0                                                         
  IPv4:                                                                        
  Configuration Method:	DHCP                                                   
  IPv6:                                                                        
  Configuration Method:	Automatic                                              
  Proxies:                                                                     
  Exceptions List:	*.local, 169.254/16                                         
  FTP Passive Mode:	Yes                                                        
  Ethernet:                                                                    
  MAC Address:	00:1b:63:ff:fe:7f:2a:20                                         
  Media Options:	Full Duplex                                                   
  Media Subtype:	Auto Select
</pre>
                                                   
# Links
* [t2700 upgrade](https://forums.macrumors.com/threads/mac-mini-intel-with-a-2-33-t2700-core-duo.216681/page-2)                                                                               
                                                                             
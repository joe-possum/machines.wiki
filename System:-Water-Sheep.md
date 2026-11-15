![WaterSheep](https://github.com/user-attachments/assets/43966fa8-20d7-4a63-80e0-60437a61cecc)
<img width="250" height="361" alt="image" src="https://github.com/user-attachments/assets/43819424-d87b-45f7-b32e-f26b919b5a2a" />

* [[Mac OS]] 10.4.11
* [Apple](Apple-Computers) Power Mac G4
* [Everymac](https://everymac.com/systems/apple/powermac_g4/specs/powermac_g4_1.25_dp_mdd.html)
* [Service Manual](https://github.com/user-attachments/files/34864481/powermac_g4_mdd.pdf)

Machine boots to Open Firmware.
* mac-boot starts OS 9
* multi-boot allows selection of OS 9 or Mac OS X.

## Hardware Overview:
### AGP
* 66 MHz 1.5V
* [Nvidia GeForce4 Ti 4600](Graphics-Cards#ti-4600)

### PCI
* 33 MHz 5V/12V/3.3V 64 bit
* Slot 3: [ESI MAYA44](Audio-Video-Hardware#esi-maya44)

<pre>
  Machine Name:	Power Mac G4
  Machine Model:      PowerMac3,6
  CPU Type:	      PowerPC G4  (3.2)
  Number Of CPUs:     2
  CPU Speed:	      1.25 GHz
  L2 Cache (per CPU): 256 KB
  L3 Cache (per CPU): 2 MB
  Memory:  2 GB
  Bus Speed: 167 MHz
  Boot ROM Version:	4.4.8f2
  Serial Number:	XB31206YP93
</pre>

* [VGA KVM](Switches#ekl81UA) channel 4
* [[Open Firmware]]

<pre>
0 > dev /packages/telnet  ok
0 > " enet:telnet,192.168.0.48" io
</pre>
<pre>
0 > dev /  ok
0 > ls 
ff87f638: /cpus
ff87f8e8:   /PowerPC,G4@0 
ff87fd10:     /l2-cache
ff87ff48:       /l2-cache
ff880ba8:   /PowerPC,G4@1
ff880fd0:     /l2-cache
ff881208:       /l2-cache
ff881518: /chosen
ff881730: /memory@0
ff8819d0: /openprom
ff881b78:   /client-services
ff882e60: /rom@ff800000
ff883060:   /boot-rom@fff00000
ff883290:   /macos
ff883398: /options
ff8834a0: /aliases
ff8854a8: /packages
ff885588:   /deblocker
ff885f20:   /disk-label
ff8869e8:   /obp-tftp
ff8902c8:   /telnet       
ff890bc8:   /mac-parts
ff892478:   /mac-files
ff895430:   /hfs-plus-files
ff89a4b0:   /fat-files
ff89c2a8:   /iso-9660-files
ff89d108:   /bootinfo-loader
ff89ed78:   /xcoff-loader
ff89f810:   /pe-loader
ff8a0260:   /elf-loader
ff8a1908:   /usb-hid-class
ff8a4498:   /usb-ms-class
ff8a70e8:   /usb-audio-class
ff914c60:   /sbp2-disk
ff917820:   /ata-disk
ff919d60:   /atapi-disk
ff91bef0:   /bootpath-search
ff922870:   /terminal-emulator
ff922980: /firewire-disk-mode
ff9383b0: /pseudo-hid     
ff9384b0:   /keyboard
ff938ba8:   /mouse
ff939140:   /eject-key
ff939610: /pseudo-sound
ff939940: /multiboot
ff94d758: /diagnostics
ff94d838: /nvram@fff04000
ff94e488: /uni-n@f8000000
ff94e960:   /i2c@f8001000
ff94f478:     /fan@58
ff9502f8:     /i2c-hwclock@ca
ff950ae0:     /temp-monitor@92
ff9511c8:     /cereal
ff9518f8: /pci@f0000000
ff99cd08:   /uni-north-agp@b
ff99d018:   /ATY,Rage128Pd@10
ff952b58: /pci@f2000000
ff9555e8:   /mac-io@17
ff95c0c8:     /interrupt-controller@40000
ff95c318:     /gpio@50
ff95c548:       /extint-gpio1@9
ff95c838:       /programmer-switch@11
ff95cae0:       /gpio5@6f
ff95cd00:       /extint-gpio15@67
ff95cf88:       /gpio6@70
ff95d1a8:       /extint-gpio16@68
ff95d498:       /extint-gpio14@66
ff95d720:       /gpio12@76
ff95d938:       /gpio11@75
ff95db50:     /escc-legacy@12000
ff95ddc0:       /ch-a@12004
ff95dfc0:       /ch-b@12000
ff95e1c0:     /escc@13000
ff95e448:       /ch-a@13020
ff95ee70:       /ch-b@13000
ff95f808:     /i2s@10000
ff95fa38:       /i2s-a@10000
ff95fd68:         /sound  
ff960600:     /timer@15000
ff9607f8:     /via-pmu@16000
ff963ec0:       /pmu-i2c
ff964ce0:         /i2c-hwclock@1d4
ff965590:         /i2c-hwclock@1c8
ff965e10:       /rtc
ff966508:       /power-mgt
ff9c1d50:         /usb-power-mgt
ff966818:     /i2c@18000
ff9672d0:       /cereal
ff967a00:       /deq
ff9c15a0:       /i2c-modem
ff967b40:     /ata-4@1f000
ff96a880:       /disk
ff96b0c0:     /ata-3@20000
ff96de00:       /disk
ff97a4a8:   /usb@18
ff9bf270:     /hub@1
ff9bf478:       /hub@1    
ff9bf680:         /hub@1
ff9bf888:         /device@3
ff9bfa00:           /keyboard@0
ff9bfd90:           /mouse@1
ff9c0088:           /interface@2
ff9c01b8:           /interface@3
ff9c0378:         /mouse@4
ff982130:   /usb@19
ff953dd8: /pci@f4000000
ff989ef8:   /ata-6@d
ff98d0e0:     /disk
ff98d718:   /firewire@e
ff997920:   /ethernet@f
ff9c2218:     /ethernet-phy
ff955038: /vsp@f9000000
ff955328:   /veo@f9080000
ff955488:   /veo@f9180000
 ok
</pre>
<pre>
0 > devalias 
pci0                /pci@f0000000
agp                 /pci@f0000000
pci1                /pci@f2000000
pci2                /pci@f4000000
ui2c                /uni-n/i2c
ui2c-serial         /uni-n/i2c/cereal
keyboard            /pseudo-hid/keyboard
mouse               /pseudo-hid/mouse
sound               /pseudo-sound
eject-key           /pseudo-hid/eject-key
nvram               /nvram
enet                /pci@f4000000/ethernet
fw                  /pci@f4000000/firewire
pci                 /pci@f2000000
usb0                /pci@f2000000/usb@18
usb1                /pci@f2000000/usb@19
mac-io              /pci@f2000000/mac-io@17
mpic                /pci@f2000000/mac-io@17/interrupt-controller
hd                  /pci@f4000000/ata-6@d/disk@0
cd                  /pci@f2000000/mac-io@17/ata-3@20000/disk@0
ide0                /pci@f2000000/mac-io@17/ata-3@20000/disk@0
ide1                /pci@f2000000/mac-io@17/ata-3@20000/disk@1
ultra0              /pci@f4000000/ata-6@d/disk@0
ultra1              /pci@f4000000/ata-6@d/disk@1
scca                /pci@f2000000/mac-io@17/escc/ch-a
sccb                /pci@f2000000/mac-io@17/escc/ch-b
ki2c                /pci@f2000000/mac-io@17/i2c
ki2c-serial         /pci@f2000000/mac-io@17/i2c/cereal
via-pmu             /pci@f2000000/mac-io@17/via-pmu
rtc                 /pci@f2000000/mac-io@17/via-pmu/rtc
pi2c                /pci@f2000000/mac-io@17/via-pmu/pmu-i2c
wireless            /pci@f2000000/mac-io@17/@30000
ultra2              /pci@f2000000/mac-io@17/ata-4@1f000/disk@0
ultra3              /pci@f2000000/mac-io@17/ata-4@1f000/disk@1
cd1                 /pci@f2000000/mac-io@17/ata-3@20000/disk@1
fan                 /uni-n/i2c/fan
veo0                /vsp@f9000000/veo@f9080000
veo1                /vsp@f9000000/veo@f9180000
last-boot           /pci@f4000000/ethernet@f
screen              /pci@f0000000/ATY,Rage128Pd@10
 ok
</pre>
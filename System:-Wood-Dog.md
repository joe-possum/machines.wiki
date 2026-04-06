![WoodDog](https://github.com/user-attachments/assets/8036a8db-c0e8-4b6d-824e-fc3322963678)
* [[Mac OS]] 10.4.11
* [Apple](Apple-Computers) Mac Mini G4
* [Everymac](https://everymac.com/systems/apple/mac_mini/specs/mac_mini_g4_1.5.html)
* Geekbench 2: 800
* Open Mark 1.60: 500 FPS

# Hardware Overview:
<pre>
  Machine Name:		Mac mini
  Machine Model:	PowerMac10,2
  CPU Type:		PowerPC G4 (1.5)
  Number Of CPUs:	1
  CPU Speed:		1.5 GHz
  L2 Cache (per CPU):	512 KB
  Memory:		1 GB
  Bus Speed:		167 MHz
  Boot ROM Version:	4.9.4f1
  Serial Number:	YM5450KATAA
</pre>

* [HDMI KVM](Switches#ekl81hk) channel 6
* [[Open Firmware]]

# Open Firmware
## Version
<pre>
0 > dev /openprom  ok
0 > .properties 
name                    openprom
device_type             BootROM
model                   OpenFirmware 3
relative-addressing     
supports-bootinfo       
boot-syntax             00000001 
 ok
</pre>

## Start telnet server
<pre>
0 > dev /packages/telnet
0 > " enet:telnet,192.168.0.61" io
</pre>
## Device Tree
<pre>
0 > dev /  ok
0 > ls 
ff899330: /cpus           
ff8995c0:   /PowerPC,G4@0
ff899a28:     /l2-cache
ff89aa80: /chosen
ff89ac20: /memory@0
ff89ae20: /openprom
ff89af80:   /client-services
ff89c1b0: /rom@ff800000
ff89c368:   /boot-rom@fff00000
ff89c560:   /macos
ff89c5f0: /options
ff89c680: /aliases
ff89e570: /packages
ff89e608:   /deblocker
ff89ef58:   /disk-label
ff89ffc0:   /obp-tftp
ff8aabb0:   /telnet
ff8ab460:   /mac-parts
ff8aea88:   /mac-files
ff8b1c20:   /hfs-plus-files
ff8b7330:   /fat-files
ff8bab08:   /iso-9660-files
ff8bb918:   /bootinfo-loader
ff8bd588:   /xcoff-loader
ff8be058:   /macho-loader
ff8c0ec0:   /pe-loader
ff8c18c8:   /elf-loader
ff8c3818:   /usb-hid-class
ff8c6380:   /usb-ms-class
ff8c90d0:   /usb-audio-class
ff936bd0:   /sbp2-disk
ff93a740:   /ata-disk
ff93cd08:   /atapi-disk
ff93f328:   /bootpath-search
ff945960:   /terminal-emulator
ff945a28: /firewire-disk-mode
ff95c4f8: /pseudo-hid
ff95c5b0:   /keyboard
ff95cc30:   /mouse        
ff95d0d8:   /eject-key    
ff95d4d0: /pseudo-sound   
ff95d660: /multiboot      
ff9727b8: /diagnostics
ff972850: /xmodem
ff975218: /nvram@fff04000
ff9768f8: /uni-n@f8000000
ff976ab0:   /hw-clock
ff978048:   /i2c@f8001000
ff978c48:     /cereal@1c0
ff979340: /pci@f0000000
ff9cea38:   /uni-north-agp@b
ff9ced00:   /ATY,RockHopper2Parent@10
ff9dd358:     /ATY,RockHopper2_A@0
ff97a508: /pci@f2000000
ff97c8e0:   /mac-io@17
ff97dd70:     /interrupt-controller@40000
ff97dfe8:     /gpio@50
ff97e5a8:       /modem-reset@1d
ff97e700:       /modem-power@1c
ff97e858:       /extint-gpio1@9
ff97ea38:       /programmer-switch@11
ff97efc0:       /gpio5@6f
ff97f140:       /gpio6@70
ff97f2c0:       /extint-gpio15@67
ff97f4b0:     /escc-legacy@12000
ff97f6d8:       /ch-a@12004
ff97f888:       /ch-b@12000
ff97fa38:     /escc@13000
ff97fc70:       /ch-a@13020
ff980880:       /ch-b@13000
ff9813e8:     /i2s@10000
ff9815d0:       /i2s-a@10000
ff981988:         /sound
ff981af8:     /timer@15000
ff981ca0:     /via-pmu@16000
ff985500:       /pmu-i2c
ff9864f0:         /temp-monitor@190
ff986af8:           /local@0
ff986c90:           /remote@1
ff987230:       /rtc      
ff987900:       /power-mgt
ff9e1370:         /usb-power-mgt
ff987b40:       /pmu-pwm-fans
ff988078:         /fan
ff9882c0:     /i2c@18000
ff988ee8:       /cereal@1c0
ff9895e0:     /ata-3@20000
ff98c300:       /disk
ff99be78:   /pci106b,4318@12
ff99c160:   /usb@1a
ff9dfd78:     /device@1
ff9dff28:       /keyboard@0
ff9e0268:       /mouse@1
ff9a4a80:   /usb@1b
ff9ad3f8:   /usb@1b,1
ff9de3e8:     /hub@1
ff9de620:       /hub@2
ff9de858:         /hub@3
ff9dea68:           /hub@4
ff9dec78:             /device@1
ff9dee80:               /keyboard@0
ff9df1c0:               /mouse@1
ff9df4f8:       /device@4
ff9df700:         /keyboard@0
ff9dfa40:         /mouse@1
ff9b5d70:   /usb@1b,2
ff97b708: /pci@f4000000
ff9b6238:   /ata-6@d
ff9b9420:     /disk
ff9b9a88:   /firewire@e
ff9c9160:   /ethernet@f
ff9e14c0:     /ethernet-phy ok
</pre>
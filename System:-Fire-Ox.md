<img width="478" height="280" alt="image" src="https://github.com/user-attachments/assets/b38883ca-f283-4ad1-ac65-513603d8c6e8" />
<img width="239" height="328" alt="image" src="https://github.com/user-attachments/assets/c35b254a-2de7-47f7-878b-1bfffdc76fcb" />

* [[Mac OS]] 9.1
* [Apple](Apple-Computers) Power Macintosh 8600
* [Everymac](https://everymac.com/systems/apple/powermac/specs/powermac_8600_300.html)
* [[Open Firmware]] 1.0.5

<img width="722" height="793" alt="image" src="https://github.com/user-attachments/assets/caaf6766-f545-4ffd-b33b-5ebc1dd8baad" />

<img width="722" height="1263" alt="image" src="https://github.com/user-attachments/assets/1a913002-2b9e-437b-99eb-f45d8de3c8e2" />

<pre>
dev /  ok
0 > ls 
FF828F80: /PowerPC,60?@0
FF829878: /chosen@0
FF8299A8: /memory@0
FF829AF0: /openprom@0
FF829BB0: /AAPL,ROM@FFC00000
FF829DC8: /options@0
FF82A4A0: /aliases@0
FF82A6E0: /packages@0
FF82A768:   /deblocker@0,0
FF82AF68:   /disk-label@0,0
FF82B4A8:   /obp-tftp@0,0
FF82D8E8:   /mac-files@0,0
FF82E0E0:   /mac-parts@0,0
FF82E840:   /aix-boot@0,0
FF82ECB8:   /fat-files@0,0
FF830288:   /iso-9660-files@0,0
FF830BD0:   /xcoff-loader@0,0
FF831590:   /terminal-emulator@0,0
FF831628: /bandit@F2000000
FF832818:   /gc@10
FF832C50:     /53c94@10000
FF8344D8:       /sd@0,0
FF835108:       /st@0,0
FF835D80:     /mace@11000
FF836BF8:     /escc@13000
FF836D50:       /ch-a@13020
FF837400:       /ch-b@13000
FF837AB0:     /awacs@14000
FF837B98:     /swim3@15000
FF838CA0:     /via-cuda@16000
FF839830:       /adb@0,0
FF839920:         /keyboard@0,0
FF83A070:         /mouse@1,0
FF83A120:       /pram@0,0
FF83A1D0:       /rtc@0,0
FF83A698:       /power-mgt@0,0
FF83A7B8:     /mesh@18000
FF83C320:       /sd@0,0
FF83CF50:       /st@0,0
FF83DC58:     /sixty6@1C000
FF83DD80:     /nvram@1D000
FF83F7F8:   /pci106b,1@B
FF83F9D0:   /pci15c5,8010@D
FF83FCB8:   /pci1799,1@E
FF83FF80:   /pci1799,1@E,1
FF840218:   /pci1799,2@E,2
FF83DEB8: /chaos@F0000000
FF840648:   /control@B
FF841A00:   /planb@D
FF83EE48: /hammerhead@F8000000
 ok
</pre>

<pre>
0 > devalias 
vci0                /chaos@F0000000
pci1                /bandit@F2000000
pci2                /bandit@F4000000
fd                  /bandit/gc/swim3
kbd                 /bandit/gc/via-cuda/adb/keyboard
ttya                /bandit/gc/escc/ch-a
ttyb                /bandit/gc/escc/ch-b
enet                /bandit/gc/mace
scsi                /bandit/gc/53c94
scsi-int            /bandit/gc/mesh
 ok
</pre>

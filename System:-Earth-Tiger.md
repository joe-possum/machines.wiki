<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/ebddb780-4d98-42da-a2dd-f46e0ea227bb" />

* [[Mac OS]] 9.2 & 10.2.8
* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/powermac_g3/specs/powermac_g3_300_bl.html)
* [Setup Guide](https://github.com/user-attachments/files/34880051/powermacg3pro.pdf)
* [Service Manual](https://github.com/user-attachments/files/34865191/powermac_g3_blueandwhite.pdf)

## Dual Boot

<img width="479" height="281" alt="image" src="https://github.com/user-attachments/assets/03becfcb-4ce3-4720-9cd5-30bd9927b8e3" />
<img width="400" height="468" alt="image" src="https://github.com/user-attachments/assets/5350e454-98cb-4b8a-ac5a-7da6b80eac23" />

# Hardware
## PCI 66 MHz 32 bit Graphics
* [ATI Rage 128 GL](Graphics-Cards#128-gl)
## PCI 33 MHz 32/64 bit

<img width="1221" height="707" alt="image" src="https://github.com/user-attachments/assets/5ac2d86e-a525-48cc-92c4-5f060c7196b0" />

### Mac OS 9.2
<img width="605" height="1053" alt="image" src="https://github.com/user-attachments/assets/dcebe017-3d86-4b26-b731-8ac52029fc79" />

<img width="723" height="910" alt="image" src="https://github.com/user-attachments/assets/7b86f38b-e9c7-4d90-8f26-6585dc3d86e9" />

### Mac OS 10.2.8 
<img width="1062" height="924" alt="image" src="https://github.com/user-attachments/assets/a3173d86-063c-4353-9c3e-5c2e586533e1" />

<img width="761" height="834" alt="image" src="https://github.com/user-attachments/assets/2dcd4b9c-4333-4496-bad7-6f5707850fa1" />

<img width="760" height="736" alt="image" src="https://github.com/user-attachments/assets/fbb9fe43-9b4c-4b77-856c-7b0ece6f4ce6" />

### RAM
Four DIMM slots support up to 1GB of PC100 SDRAM using the following DIMMs:
* 32MB, 64MB, or 128MB DIMMs (64-bit-wide, 64-Mbit technology)
* 128MB or 256MB DIMMs (64-bit-wide, 128-Mbit technology)
64-Mbit/128-Mbit refers to bits/chip.  256MB should have 16 chips (double sided), 128MB could be 8x 128-Mbit chips or 16x 64-Mbit.  256MB modules with 8 chips (256-Mbit) will only access 128MB.
* [MT8LSDT3264AG-13ED2](RAM#MT8LSDT3264AG-13ED2)
* [MT8LSDT3264AG-13ED2](RAM#MT8LSDT3264AG-13ED2)
* [MT8LSDT1664AG-133E1](RAM#MT8LSDT1664AG-133E1)
* [KMM366S1623CT-GL](RAM#KMM366S1623CT-GL)

### Disks
* [Quantum Fireball EX6.4](ATA#Fireball%20EX6.4)
* [Maxtor 51023H2](ATA#51023H2)

###  PCI Slots
* [[Adaptec AVA 2906]]
* [ATI Rage 128](Graphics-Cards#rage)

## IDE Controller is buggy
`revision-id: 5`
### ioreg -l
```
    | |   |   +-o pci-ata@1  <class IOPCIDevice>
    | |   |   | | {
    | |   |   | |   "IOChildIndex" = 3
    | |   |   | |   "reg" = <000108000000000000000000000000000000000001010810000000000000000000000000000000100101081400000000000000000000000000000010010108180000000000000000000000000000$
    | |   |   | |   "name" = <"pci-ata">
    | |   |   | |   "devsel-speed" = <00000001>
    | |   |   | |   "vendor-id" = <00001095>
    | |   |   | |   "min-grant" = <00000002>
    | |   |   | |   "#address-cells" = <00000001>
    | |   |   | |   "IOInterruptControllers" = ("IOInterruptControllerFF861220")
    | |   |   | |   "device_type" = <"pci-ide">
    | |   |   | |   "fast-back-to-back" = <>
    | |   |   | |   "subsystem-vendor-id" = <00001095>
    | |   |   | |   "class-code" = <0001018f>
    | |   |   | |   "#size-cells" = <00000000>
    | |   |   | |   "interrupts" = <00000001>
    | |   |   | |   "IOInterruptSpecifiers" = (<0000001a>)
    | |   |   | |   "Power Management private data" = "{ this object = 027d7e00, interested driver = 027d7e00, driverDesire = 0, deviceDesire = 0, ourDesiredPowerState = 2, previousRequ$
    | |   |   | |   "max-latency" = <00000004>
    | |   |   | |   "IODeviceMemory" = ({"length"=16,"offset"=6208,"parent"=({"length"=65536,"address"=18446744073675997184})},{"length"=16,"offset"=6192,"parent"=({"length"=65536,"addr$
    | |   |   | |   "Power Management protected data" = "{ theNumberOfPowerStates = 3, version 1, power state 0 = { capabilityFlags 00000000, outputPowerCharacter 00000000, inputPowerRe$
    | |   |   | |   "AAPL,phandle" = <ff8739f0>
    | |   |   | |   "device-id" = <00000646>
    | |   |   | |   "revision-id" = <00000005>
    | |   |   | |   "subsystem-id" = <00000646>
    | |   |   | |   "assigned-addresses" = <8101081000000000000018400000000000000010810108140000000000001830000000000000001081010818000000000000182000000000000000108101081c0000000000001$
    | |   |   | |   "compatible" = <"pci1095,646","pci1095,646","pciclass,01018f">
    | |   |   | | }
```

# Notes

As long as a PCI storage controller (whether PATA/IDE or SATA) carries a Macintosh Open Firmware FCode ROM, Open Firmware sees it as a native bootable disk controller—completely bypassing the Blue & White G3's onboard IDE limitations (both the Rev 1 data corruption bug and the 8 GB / 128 GB limits).

### Bootable PCI SATA Cards for the PowerMac1,1

Several PCI SATA-I (1.5 Gbps) cards were either sold specifically for Macs or can be flashed with Mac Open Firmware ROMs:
* Sonnet Tempo Serial ATA (2-port or 4-port). Natively bootable in both Mac OS 9 and Mac OS X (10.2–10.4) right out of the box.
* FirmTek SeriTek/1S2. Another popular Mac-native bootable PCI SATA card with full OS 9 and OS X boot support.
* Mac-Flashed Silicon Image Sil3112 / Sil3512 Cards. Inexpensive generic PCI SATA cards using the Sil3112 or Sil3512 chipset can be flashed with the Sonnet Tempo SATA or FirmTek Mac ROM, making them fully bootable in Open Firmware, OS 9, and Tiger. (Note: Sil3114 4-port cards can also be flashed, though they are slightly more finicky with sleep/wake on G3s).

### A Quick Caveat About Booting from PCI Storage on a B&W G3

* Slot Choice: Install a PCI ATA/SATA card in one of the three 33 MHz PCI slots (Slots 2, 3, or 4), leaving the single 66 MHz slot (Slot 1) for your ATI Radeon graphics card. (A 33 MHz PCI slot still provides ~133 MB/s of theoretical bandwidth—roughly 4x faster than the B&W G3's onboard 33 MB/s IDE controller).
* Open Firmware boot Command: Because PCI storage cards show up in Open Firmware as SCSI/PCI block devices (often aliased as scsi or under /pci@80000000/pci-bridge@d/...), you can select them in the Mac OS 9 Startup Disk control panel / OS X System Preferences, or boot them manually from Open Firmware using their device path.

Sonnet Tempo Ultra ATA66 PCI works out of the box with PATA/IDE drives on a PowerMac1,1—with one minor firmware version check for Mac OS X.
Because the Sonnet Tempo Ultra ATA66 was sold specifically for Macintoshes (unlike PC Promise/Acard cards that need cross-flashing), it already comes with a Mac Open Firmware ROM pre-installed.

## Key Compatibility & Setup Notes for Your PowerMac1,1

* Mac OS X Firmware Check (v3.08+). While you don't have to cross-flash a PC card, early production units of the Tempo Ultra ATA66 shipped with older firmware before Mac OS X was released. To boot or run reliably under Mac OS X (10.2 or 10.4), the card needs Sonnet firmware version 3.08 or later (an official Mac OS 9 updater utility was released by Sonnet if your card happens to have an older revision).
* Up to 4 PATA Drives. The card has two IDE channels supporting up to 4 internal ATA/IDE drives (Master/Slave on each channel) at up to 66 MB/s, completely avoiding your Rev logic board's dual-drive data corruption bug and doubling the onboard controller's 33 MB/s speed.
* 128 GB Drive Cap Still Applies. Because the ATA66 standard uses 28-bit LBA addressing, this card still caps individual drives at 128 GB (unlike the later Sonnet Tempo ATA100 and ATA133 cards, which added 48-bit LBA support for drives larger than 28 GB. 
* 80-Wire IDE Cable Required for ATA66 Speed. Make sure to use an 80-conductor (80-wire) 40-pin IDE ribbon cable rather than an older 40-wire cable so the card negotiates full Ultra DMA/66 speeds instead of falling back to ATA/33.
* Native Booting. Once installed in one of your 33 MHz PCI slots (Slots 2–4), any drive attached to the card will appear natively in the Mac OS 9 Startup Disk control panel, OS X System Preferences, and Open Firmware without needing any driver extensions.

# Links

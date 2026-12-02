# Mac Pro 2012.
<img width="300" height="519" alt="image" src="https://github.com/user-attachments/assets/61d4c5aa-a041-4448-8bf3-217c481aa667" />
<img width="483" height="373" alt="image" src="https://github.com/user-attachments/assets/ba57ec60-4422-4080-b668-8bb31402a187" />

* [User Guide](https://github.com/user-attachments/files/35721340/ma1639_mac_pro_mid2012_ug.pdf)

## Drives
| Carrier | Disk | Partitions |
|---------|------|------------|
| 1       | WDC WD1002FBYS-18A6B0 |            |
| 3       | ADATA SU800 |     |

## PCI Express
| Slot | Card |
|------|------|
| 1    | [nVIDIA Quadro K5000](Graphics-Cards#K5000) |
| 2    |                     |
| 3    | [Blackmagic Design Intensity Pro](Audio-Video-Hardware#Intensity-Pro) |
| 4    | [ASMedia ASM1142 USB 3.1 Host Controller](https://www.shop.lr-link.com/products/linkreal-lrsu9a42-ac-10gb-pcie-x4-dual-port-usb3-1-machine-vision-nic.html)

# Multiboot
* [Mac OS High Sierra](System-OS%3a-Water-Dragon-High-Sierra)
* [Debian Trixie](System-OS%3a-Water-Dragon-Trixie)


* [[Mac OS]] 10.13.6 High Sierra
* [HDMI KVM](Switches#ekl81hk) channel 4
* [Starview KVM](Switches#ekl81hk) channel 3
* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/mac_pro/specs/mac-pro-twelve-core-2.66-mid-2012-westmere-server-specs.html)

# Notes
## OpenCore as Boot Picker
With an NVIDIA Quadro K5000 (or GTX Titan X), OpenCore is still the right choice—and your specific hardware details actually point to two important Mac Pro 5,1 gotchas you should plan for before partitioning.

1. GPU & macOS 10.13 (High Sierra) Compatibility

• Boot Screen: Neither an unflashed PC Quadro K5000 nor a GTX Titan X (Maxwell) will give you a native Apple boot screen on a Mac Pro 5,1. OpenCore's GOP support solves this for both cards so you can see the boot picker and switch between High Sierra, Debian 12, and Windows.
• Drivers in High Sierra:
	• Quadro K5000 (Kepler): Works natively in macOS 10.13 without extra web drivers.
	• GTX Titan X (Maxwell): Does not have native Apple drivers in 10.13. If you swap to the Titan X, you will need to install NVIDIA Web Drivers specifically matched to your exact High Sierra build number, and ensure OpenCore's SIP settings allow them to load.

2. Crucial BootROM Check Before Using NVMe

Before installing macOS 10.13 or Debian 12 onto an NVMe drive in a Mac Pro 5,1, verify your BootROM version:
• Requirement: Your Mac Pro's firmware must be on 144.0.0.0.0 (which was introduced with the macOS 10.14 Mojave installer) to boot natively from an NVMe drive.
• Why it matters: If your Mac Pro was never updated to Mojave's firmware (for instance, if it stayed on 10.13's MP51.0089.B00), the Mac's firmware will not recognize the NVMe drive at boot. You would either need to temporarily run the Mojave installer to update the BootROM to 144.0.0.0.0, or place OpenCore on a small SATA drive/USB stick to load an NVMe EFI driver (NvmExpressDxe.efi) and chainload the NVMe.

3. Partitioning & Drive Layout Strategy

Putting Windows on its own SATA SSD is the cleanest, safest move. For your NVMe drive and overall layout, follow this order:

Drive | OS / Partition | Key Setup Notes
------|----------------|----------------
NVMe (PCIe) | macOS 10.13 (APFS) + OpenCore | Install macOS 10.13 first so Apple's installer creates the proper 200 MB EFI System Partition (ESP). Install OpenCore onto this NVMe ESP.
NVMe (PCIe) | Debian 12 (ext4) | Create free space in Disk Utility after installing 10.13, then install Debian 12 into that space. Important: Point Debian's GRUB bootloader to the NVMe's existing EFI partition (or let OpenCore boot Debian directly via OpenLinuxBoot.efi + Ext4Dxe.efi).
SATA SSD | Windows (NTFS) | Unplug the NVMe drive during Windows installation so Windows creates its own independent EFI partition on the SATA SSD and doesn't overwrite OpenCore. Always boot Windows through OpenCore afterward to block NVRAM certificate writes.

### Recommended Setup Path

1. Check System Information -> Hardware -> Boot ROM Version in macOS to confirm it reads 144.0.0.0.0.
2. Use OpenCore Legacy Patcher (OCLP) just to build and install OpenCore to your NVMe's EFI partition—in OCLP's settings, you can keep SIP/security settings minimal and skip any macOS root patching since you are running native 10.13.
3. Add Linux support to OpenCore: Enable OpenLinuxBoot.efi and Ext4Dxe.efi in your config.plist (UEFI -> Drivers) so Debian 12 appears automatically in OpenCore's graphical boot picker alongside High Sierra and Windows.


```
       _,met$$$$$gg.             root@water-dragon 
    ,g$$$$$$$$$$$$$$$P.          ------------------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 13.8 (trixie) x86_64 
 ,$$P'              `$$$.        Host: MacPro5,1 0.0 
',$$P       ,ggs.     `$$b:      Kernel: 6.12.118+deb13-amd64 
`d$$'     ,$P"'   .    $$$       Uptime: 52 mins 
 $$P      d$'     ,    $$P       Packages: 1433 (dpkg) 
 $$:      $$.   -    ,d$$'       Shell: bash 5.2.37 
 $$;      Y$b._   _,d$P'         Resolution: 1920x1200 
 Y$$.    `.`"Y$$$$P"'            Terminal: /dev/pts/1 
 `$$b      "-.__                 CPU: 2x Intel Xeon X5690 (12) @ 3.5GHz 
  `Y$$                           GPU: AMD ATI Mac Pro 2.8GHz DDR3 
   `Y$$.                         Memory: 1.33 GiB / 62.78 GiB (2%) 
     `$$b.                       Network: 100 Mbps 
       `Y$$b.                    Bluetooth: Broadcom Corp. BCM2046B1 USB 2.0 Hub (part of BCM2046 Bluetooth) Apple, Inc. Built-in Bluetooth 2.0+EDR HCI 
          `"Y$b._                BIOS: Apple Inc. 0.1 (06/08/18) 
              `"""
```
# Benchmarks
### Geekbench
* [Geekbench 7](Geekbench#geekbench-7) &mdash; 724 / 6050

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

## Virtualization of Windows
Having two GRUB menu entries on a single Debian 12 installation is one of the cleanest, most reliable ways to do single-GPU PCIe passthrough without needing a second graphics card.

### How the Two-Entry GRUB Setup Works

You keep a single Debian OS, single /home partition, and single set of VM disk images, and simply pass different kernel command-line arguments at boot:

1. Entry 1: "Debian 12 (Desktop Mode)"
	* Kernel flags: Standard boot parameters (no vfio-pci binding).
	* Behavior: Linux loads its normal graphics driver (nvidia or nouveau), giving you full graphical desktop access on your Quadro K5000 or Titan X.
2. Entry 2: "Debian 12 (QEMU VFIO Passthrough Mode)"
	* Kernel flags: intel_iommu=on iommu=pt vfio-pci.ids=10de:xxxx,10de:yyyy (along with video=efifb:off so the Linux console doesn't hold onto the GPU's frame buffer).
	* Behavior: Early in boot (before any Linux graphics driver can touch the card), vfio-pci claims both the GPU's video device and its HDMI audio controller. Debian boots cleanly into headless/SSH mode (or can auto-launch your Windows VM on boot via a systemd service), handing full physical control of the GPU directly to Windows.

### Why This Solves the Biggest Single-GPU Headache

* Avoids NVIDIA Reset Bugs: Dynamically unbinding an active NVIDIA driver (nvidia-drm / nouveau) while X11/Wayland is running often causes kernel panics or leaves the GPU in a dirty state that crashes the Windows VM. Binding vfio-pci at boot via a dedicated GRUB entry ensures the GPU starts from a clean hardware reset every time.
* No Second GPU Needed: You don't sacrifice PCIe slot airflow, extra power draw, or display cable swapping—you just connect your monitor to the K5000 or Titan X, pick the VFIO entry in GRUB (which can even appear right inside OpenCore via OpenLinuxBoot.efi or chainloaded GRUB), and Windows takes over the screen as soon as the VM starts.

### Quick Setup Outline in Debian 12

1. Find your GPU's Vendor:Device IDs using lspci -nn | grep -i nvidia (you will get two IDs—one for the VGA controller and one for the High Definition Audio controller on the card).
2. Create a custom GRUB entry in /etc/grub.d/40_custom (copying your standard Debian entry from /boot/grub/grub.cfg) and append:
```text
intel_iommu=on iommu=pt vfio-pci.ids=10de:XXXX,10de:YYYY video=efifb:off
```
3. Ensure vfio-pci is in the initramfs by adding vfio, vfio_iommu_type1, and vfio_pci to /etc/initramfs-tools/modules and running update-initramfs -u followed by update-grub.
4. Optional Auto-Start: Enable virsh autostart <windows-vm-name> (or trigger it only when /proc/cmdline contains vfio-pci.ids) so picking the second GRUB entry automatically boots straight into your Windows 7/XP desktop on your monitor.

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


# Links
* [Water Dragon](System%3a-Water-Dragon)

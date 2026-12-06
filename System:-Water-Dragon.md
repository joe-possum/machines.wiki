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
* [Mac OS Mojave](System-OS%3a-Water-Dragon-Mojave)
* [Mac OS High Sierra](System-OS%3a-Water-Dragon-High-Sierra)
* [Mac OS High Sierra Debug](System-OS%3a-Water-Dragon-High-Sierra-Debug) on WDC WD1002FBYS-18A6B0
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

## GPU
The last macOS versions of these apps to support NVIDIA CUDA on High Sierra (10.13.6) are DaVinci Resolve 16.2.8, Adobe Premiere Pro 13.1.x (CC 2019), Blender 2.83 LTS, and OctaneRender 2020.2.x.

Because NVIDIA stopped updating its macOS CUDA Toolkit after version 10.2 (which only supports up to macOS 10.13.6), any app update released after late 2019 / early 2020 either dropped NVIDIA CUDA on Mac or moved exclusively to Apple Metal.

### Last CUDA-Capable Versions for macOS High Sierra (10.13.6)

Application|Last Version with macOS CUDA|Key Details & Limitations
-----------|----------------------------|-------------------------
Adobe Premiere Pro & Media Encoder|13.1.x (CC 2019)|Officially requires NVIDIA Web Driver 387.10.10.10.40.105 or later and CUDA Driver 9.2 (or 418.163). Starting in version 14.0 (CC 2020), Adobe removed CUDA support on macOS completely.
DaVinci Resolve / Resolve Studio|16.2.8|Version 16.2.8 is the final release compatible with High Sierra 10.13.6. In Preferences > Memory and GPU, set GPU Processing Mode manually to CUDA rather than Auto so it leverages the P6000's 24 GB VRAM instead of falling back to OpenCL.
Blender|2.83 LTS|Blender 2.83 LTS is the final macOS release with Cycles CUDA GPU rendering. Starting in Blender 2.90, Cycles dropped CUDA support on macOS entirely because NVIDIA discontinued the macOS CUDA Toolkit.
OctaneRender|2020.2.x (CUDA Edition)|OTOY maintained a separate macOS CUDA build specifically for High Sierra 10.13.6 up through the 2020.2 cycle before moving Mac development exclusively to Octane X (Metal-only, requiring Catalina 10.15.6+).
Scientific & ML Compute Tools|CUDA Toolkit 10.2 (Final Mac release)|PyTorch 1.2 / 1.3, TensorFlow 1.15, and custom C/C++ CUDA kernels compiled against CUDA 9.2–10.2 run natively on High Sierra with NVIDIA driver 418.163.

Practical Tip for Your 10.13 Tower

To get all of these working cleanly on macOS 10.13.6 (build 17G14042), install NVIDIA Web Driver 387.10.10.10.40.140 alongside NVIDIA CUDA Driver 418.163. If you ever want to run modern versions of Blender (4.x), DaVinci Resolve (18/19), or PyTorch on your Quadro P6000 without OS limits, booting that same tower into Windows 10/11 or Linux unlocks current NVIDIA drivers and full CUDA 12+ support.

## Install
To get full CUDA acceleration on your macOS 10.13.6 tower with the Quadro P6000 or GTX Titan X, follow this exact installation order and use the official archive links below.

### Step 1: Match Your macOS Build & Install the NVIDIA Drivers

First, click Apple Icon > About This Mac, then click the version number (Version 10.13.6) to reveal the build number in parentheses (the final security update build is 17G14042). You must install the Web Driver before installing the CUDA Driver.
1. Install the NVIDIA Web Driver:
	* Download NVIDIA Web Driver 387.10.10.10.40.140 (for build 17G14042; if you are on an earlier 10.13.6 build, grab the matching version from the tonymacx86 NVIDIA Driver Archive).
	* Important Certificate Workaround: NVIDIA's signing certificate on the .pkg expired in 2022. If the installer fails or refuses to load the kext, temporarily set your Mac's system date back to April 2021 in System Preferences > Date & Time (or via Terminal: sudo date 0415120021), run the installer, approve the NVIDIA extension under System Preferences > Security & Privacy, reboot, and then re-enable automatic date/time.
2. Install the NVIDIA CUDA Driver:
	* Download NVIDIA CUDA 418.163 for macOS (cudadriver_418.163_macos.dmg).
	* Run CUDADriver.pkg and reboot. Once back on the desktop, open System Preferences > CUDA to verify it shows 418.163 and no update warning.

### Step 2: Download the CUDA-Capable App Archives

* Blender 2.83.20 LTS (Final macOS CUDA Build): Download blender-2.83.20-macos-x64.dmg directly from the official Blender 2.83 Release Archive. Open Edit > Preferences > System, select CUDA, and check your Quadro P6000 / Titan X.
* DaVinci Resolve 16.2.8 (or 15.3.1): Open the Blackmagic Design Support Center, select DaVinci Resolve and Fusion, and scroll down in the Latest Downloads column to DaVinci Resolve 16.2.8 (or 15.3.1 if you run into any 10.13.6 library quirks). (Note: Blackmagic requires a Studio license key/dongle for multi-GPU or certain hardware-accelerated codecs, though CUDA compute works in both Free and Studio).
* Adobe Premiere Pro CC 2019 (13.1.5): Open the Adobe Creative Cloud Desktop app, click the three dots (...) next to Premiere Pro, choose Other Versions, and select 13.1.5 (if Adobe no longer lists CC 2019 in your account due to licensing age, you will need an offline CC 2019 installer package). Once installed, go to File > Project Settings > General and set Renderer to Mercury Playback Engine GPU Acceleration (CUDA).
* OctaneRender 2020.2.5 (CUDA Edition): Log into your OTOY Account Downloads page, filter by macOS (CUDA) rather than Octane X (Metal), and grab the final 2020.2.x standalone or plugin build.

## Verification
To make sure your Quadro P6000 or GTX Titan X is actually doing the heavy lifting instead of falling back to your Xeon CPUs, check these three places once your drivers and apps are installed:

### 1. System-Wide Check (macOS System Preferences)

1. Open System Preferences and click the CUDA icon at the bottom.
2. Verify it reads CUDA Driver Version: 418.163 and shows "No newer CUDA Driver available" (or simply shows no red warning banner).
3. Also check the NVIDIA Driver Manager icon in System Preferences to confirm NVIDIA Web Driver is selected rather than OS X Default Graphics Driver.

### 2. Verifying CUDA in Blender 2.83 LTS

1. Open Blender and go to Edit > Preferences > System.
2. Under Cycles Render Devices, click the CUDA tab.
3. Ensure your Quadro P6000 or GeForce GTX TITAN X is checked. (Tip: Leave your Intel Xeon CPUs unchecked unless you specifically test faster hybrid renders—often the P6000 alone renders faster than splitting tiles with older Xeon cores).
4. In the Render Properties tab (the camera icon on the right panel):
	* Set Render Engine to Cycles.
	* Set Device to GPU Compute (if this option is grayed out, CUDA isn't active).
5. Press F12 on the default cube—you should see a single fast render tile sweep across the frame in under a second.

3. Verifying CUDA in DaVinci Resolve 16.2.8

1. Open DaVinci Resolve and go to DaVinci Resolve > Preferences in the top menu bar.
2. Select the System tab at the top, then click Memory and GPU on the left.
3. Under GPU Configuration:
	* Uncheck Auto next to GPU processing mode and explicitly select CUDA.
	* Uncheck Auto next to GPU selection mode and verify your Quadro P6000 or GTX TITAN X is listed and checked.
4. Click Save and restart DaVinci Resolve.
5. Confirm under load: Open a timeline, add a heavy node like OpenFX > ResolveFX Stylize > Lens Blur or Temporal Noise Reduction (Studio), hit play, and open Activity Monitor > Window > GPU History (Cmd + 4). You should see the GPU utilization graph spike to 70–100% while CPU usage stays low.


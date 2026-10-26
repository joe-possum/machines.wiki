
<img width="200" height="336" alt="image" src="https://github.com/user-attachments/assets/75a80b47-3d48-41a9-a11c-0db518daf500" />
<img width="654" height="400" alt="image" src="https://github.com/user-attachments/assets/62421ac4-e936-4917-bdf9-d487a93cde04" />

* [HDMI KVM](Switches#ekl81hk) channel 6
* [[Mac OS]] 12.7.6
* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/mac_pro/specs/mac-pro-six-core-3.5-xeon-e5-gray-black-cylinder-late-2013-specs.html)

### Hardware Overview
<pre>
  Model Name:	Mac Pro
  Model Identifier:	MacPro6,1
  Processor Name:	6-Core Intel Xeon E5
  Processor Speed:	3.5 GHz
  Number of Processors:	1
  Total Number of Cores:	6
  L2 Cache (per Core):	256 KB
  L3 Cache:	12 MB
  Hyper-Threading Technology:	Enabled
  Memory:	64 GB
  System Firmware Version:	430.140.2.0.0
  OS Loader Version:	540.120.3~22
  SMC Version (system):	2.20f18
  Panel Illumination Version:	1.4a6
  Serial Number (system):	F5KX103LF694
  Hardware UUID:	BD776231-69B6-5FEE-BE49-E9D5BA4BDE8E
  Provisioning UDID:	BD776231-69B6-5FEE-BE49-E9D5BA4BDE8E
</pre>

###  Bluetooth Controller
<pre>
  Address:	10:94:BB:F2:06:09
  State:	On
  Chipset:	BCM_20702B0
  Discoverable:	Off
  Firmware Version:	v150 c9317
  Product ID:	0x0001
  Supported services:	0x382039 < HFP AVRCP A2DP HID Braille AACP GATT Serial >
  Transport:	USB
  Vendor ID:	0x004C (Apple)
  Not Connected:
  Will Setchell’s Mouse #1:
  Address:	24:1B:7A:6C:DA:1F
  Vendor ID:	0x004C
  Product ID:	0x0269
  Firmware Version:	0.0.0
  Minor Type:	Mouse
</pre>

### Broadcom 57762-A0
<pre>
  Bus:	PCI
  Vendor ID:	0x14e4
  Device ID:	0x1682
  Subsystem Vendor ID:	0x14e4
  Subsystem ID:	0x1682
  Revision ID:	0x0000
  PCIe Link Speed:	2.5 GT/s
  PCIe Link Width:	x1
  Driver:	com.apple.iokit.AppleBCM5701Ethernet
  BSD Device Name:	en1
  MAC Address:	00:3e:e1:ce:cd:a1
  AVB Support:	Yes
  Maximum Link Speed:	1 Gb/s
</pre>

### AMD FirePro D700
<pre>
  Chipset Model:	AMD FirePro D700
  Type:	GPU
  Bus:	PCIe
  Slot:	Slot-1
  PCIe Lane Width:	x16
  VRAM (Total):	6 GB
  Vendor:	AMD (0x1002)
  Device ID:	0x6798
  Revision ID:	0x0000
  ROM Revision:	113-C3861J-687
  VBIOS Version:	113-C3861XA-028
  EFI Driver Version:	01.0D.687
  Automatic Graphics Switching:	Supported
  gMux Version:	4.0.11 [3.2.8]
  Metal Family:	Supported, Metal GPUFamily macOS 2
  Connection Type:	No Display Connected
</pre>

### Apple SSD Controller
<pre>
  Vendor:	Apple
  Product:	SSD Controller
  Physical Interconnect:	PCI
  Link Width:	x4
  Link Speed:	5.0 GT/s
  Description:	AHCI Version 1.30 Supported

APPLE SSD SM1024G:

  Capacity:	1 TB (1,000,555,581,440 bytes)
  Model:	APPLE SSD SM1024G                       
  Revision:	BXZ83A0Q
  Serial Number:	S32YNY0K401951      
  Native Command Queuing:	Yes
  Queue Depth:	32
  Removable Media:	No
  Detachable Drive:	No
  BSD Name:	disk0
  Medium Type:	Solid State
  TRIM Support:	Yes
  Partition Map Type:	GPT (GUID Partition Table)
  S.M.A.R.T. status:	Verified
  Volumes:
EFI:
  Capacity:	209.7 MB (209,715,200 bytes)
  File System:	MS-DOS FAT32
  BSD Name:	disk0s1
  Content:	EFI
  Volume UUID:	0E239BC6-F960-3107-89CF-1C97F78BB46B
disk0s2:
  Capacity:	1 TB (1,000,345,825,280 bytes)
  BSD Name:	disk0s2
  Content:	Apple_APFS
</pre>

### sysctl machdep.cpu
<pre>
machdep.cpu.cache.linesize: 64
machdep.cpu.cache.L2_associativity: 8
machdep.cpu.cache.size: 256
machdep.cpu.mwait.linesize_min: 64
machdep.cpu.mwait.linesize_max: 64
machdep.cpu.mwait.extensions: 3
machdep.cpu.mwait.sub_Cstates: 4384
machdep.cpu.tlb.inst.small: 64
machdep.cpu.tlb.inst.large: 8
machdep.cpu.tlb.data.small: 64
machdep.cpu.tlb.shared: 512
machdep.cpu.address_bits.physical: 46
machdep.cpu.address_bits.virtual: 48
machdep.cpu.tsc_ccc.numerator: 0
machdep.cpu.tsc_ccc.denominator: 0
machdep.cpu.xsave.extended_state: 7 832 832 0
machdep.cpu.xsave.extended_state1: 1 0 0 0
machdep.cpu.arch_perf.version: 3
machdep.cpu.arch_perf.number: 4
machdep.cpu.arch_perf.width: 48
machdep.cpu.arch_perf.events_number: 7
machdep.cpu.arch_perf.events: 0
machdep.cpu.arch_perf.fixed_number: 3
machdep.cpu.arch_perf.fixed_width: 48
machdep.cpu.thermal.sensor: 1
machdep.cpu.thermal.dynamic_acceleration: 1
machdep.cpu.thermal.invariant_APIC_timer: 1
machdep.cpu.thermal.thresholds: 2
machdep.cpu.thermal.ACNT_MCNT: 1
machdep.cpu.thermal.core_power_limits: 1
machdep.cpu.thermal.fine_grain_clock_mod: 1
machdep.cpu.thermal.package_thermal_intr: 1
machdep.cpu.thermal.hardware_feedback: 0
machdep.cpu.thermal.energy_policy: 1
machdep.cpu.max_basic: 13
machdep.cpu.max_ext: 2147483656
machdep.cpu.vendor: GenuineIntel
machdep.cpu.brand_string: Intel(R) Xeon(R) CPU E5-1650 v2 @ 3.50GHz
machdep.cpu.family: 6
machdep.cpu.model: 62
machdep.cpu.extmodel: 3
machdep.cpu.extfamily: 0
machdep.cpu.stepping: 4
machdep.cpu.feature_bits: 9205045375967951871
machdep.cpu.leaf7_feature_bits: 641 0
machdep.cpu.leaf7_feature_bits_edx: 2617246720
machdep.cpu.extfeature_bits: 5034215680
machdep.cpu.signature: 198372
machdep.cpu.brand: 0
machdep.cpu.features: FPU VME DE PSE TSC MSR PAE MCE CX8 APIC SEP MTRR PGE MCA CMOV PAT PSE36 CLFSH DS ACPI MMX FXSR SSE SSE2 SS HTT TM PBE SSE3 PCLMULQDQ DTES64 MON DSCPL VMX SMX EST TM2 SSSE3 CX16 TPR PDCM SSE4.1 SSE4.2 x2APIC POPCNT AES PCID XSAVE OSXSAVE TSCTMR AVX1.0 RDRAND F16C
machdep.cpu.leaf7_features: RDWRFSGS SMEP ERMS MDCLEAR IBRS STIBP L1DF SSBD
machdep.cpu.extfeatures: SYSCALL XD 1GBPAGE EM64T LAHF RDTSCP TSCI
machdep.cpu.logical_per_package: 32
machdep.cpu.cores_per_package: 16
machdep.cpu.microcode_version: 1070
machdep.cpu.processor_flag: 0
machdep.cpu.core_count: 6
machdep.cpu.thread_count: 12
</pre>

# Links
* [Full GPU Acceleration for Ollama on Mac Pro 2013 (Dual FirePro D700) - Linux](https://www.reddit.com/r/ollama/comments/1rd5ely/full_gpu_acceleration_for_ollama_on_mac_pro_2013/)
```
                    c.'          root@Earth-Dog 
                 ,xNMM.          -------------- 
               .OMMMMo           OS: macOS 15.8.1 (24H32) x86_64 
               lMM"              Host: Mac mini (2018) 
     .;loddo:.  .olloddol;.      Kernel: 24.6.0 
   cKMMMMMMMMMMNWMMMMMMMMMM0:    Uptime: 28 days, 17 hours, 35 mins 
 .KMMMMMMMMMMMMMMMMMMMMMMMWd.    Packages: 1 (npm), 17 (brew) 
 XMMMMMMMMMMMMMMMMMMMMMMMX.      Shell: sh 
;MMMMMMMMMMMMMMMMMMMMMMMM:       Resolution: 2560x1080 @ 60Hz 
:MMMMMMMMMMMMMMMMMMMMMMMM:       DE: Aqua 
.MMMMMMMMMMMMMMMMMMMMMMMMX.      WM: Quartz Compositor 
 kMMMMMMMMMMMMMMMMMMMMMMMMWd.    WM Theme: Blue (Dark) 
 'XMMMMMMMMMMMMMMMMMMMMMMMMMMk   Terminal: /dev/ttys001 
  'XMMMMMMMMMMMMMMMMMMMMMMMMK.   CPU: Intel Core i7-8700B (12) @ 3.20GHz 
    kMMMMMMMMMMMMMMMMMMMMMMd     GPU: Intel UHD Graphics 630 
     ;KMMMMMMMWXXWMMMMMMMk.      Memory: 54.72 GiB / 64.00 GiB (85%) 
       "cooc*"    "*coo'"        Network: en0: Ethernet @ 1000baseT <full-duplex,flow-control,energy-efficient-ethernet> 
```
<img width="348" height="595" alt="image" src="https://github.com/user-attachments/assets/6fff9bde-e1e4-49fc-be4e-3125cd00bd72" />

* [[Mac OS]] 15.8.1
* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/mac_mini/specs/mac-mini-core-i7-3.2-late-2018-specs.html)
* [HDMI KVM](Switches#ekl81hk) channel 6
* [Geekbench 4](Geekbench#geekbench-4) --- 5633 / 24595
* [Geekbench 5](Geekbench#geekbench-5) --- 1191 / 5876
* [Geekbench 6](Geekbench#geekbench-6) --- 1469 / 6087
* [Geekbench 7](Geekbench#geekbench-7) --- 1506 / 6952

<img width="696" height="719" alt="DiskSpeedTest" src="https://github.com/user-attachments/assets/59f60918-ed7a-4694-8fec-79fe8ad2b489" />

### Hardware Overview:
<pre>
  Model Name:	Mac mini
  Model Identifier:	Macmini8,1
  Processor Name:	6-Core Intel Core i7
  Processor Speed:	3.2 GHz
  Number of Processors:	1
  Total Number of Cores:	6
  L2 Cache (per Core):	256 KB
  L3 Cache:	12 MB
  Hyper-Threading Technology:	Enabled
  Memory:	64 GB
  System Firmware Version:	2022.100.22.0.0 (iBridge: 21.16.4222.0.0,0)
  OS Loader Version:	580~1337
  Serial Number (system):	C07Y31NWJYW0
  Hardware UUID:	69DF5B30-8A34-5D08-99D0-FDFB5E212936
  Provisioning UDID:	69DF5B30-8A34-5D08-99D0-FDFB5E212936
  Activation Lock Status:	Enabled
</pre>
### Intel UHD Graphics 630:
<pre>
  Chipset Model:	Intel UHD Graphics 630
  Type:	GPU
  Bus:	Built-In
  VRAM (Dynamic, Max):	1536 MB
  Vendor:	Intel
  Device ID:	0x3e9b
  Revision ID:	0x0000
  Metal Support:	Metal 3
  Displays:
DELL U2415:
  Resolution:	1920 x 1200 (WUXGA - Widescreen Ultra eXtended Graphics Array)
  UI Looks like:	1920 x 1200 @ 60.00Hz
  Framebuffer Depth:	30-Bit Color (ARGB2101010)
  Display Serial Number:	CFV9N87R12JU
  Main Display:	Yes
  Mirror:	Off
  Online:	Yes
  Rotation:	Supported
  Adapter Type:	DVI or HDMI
  Adapter Firmware Version:	 2.0a
</pre>
### sysctl machdep.cpu
<pre>
machdep.cpu.mwait.linesize_min: 64
machdep.cpu.mwait.linesize_max: 64
machdep.cpu.mwait.extensions: 3
machdep.cpu.mwait.sub_Cstates: 286531872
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
machdep.cpu.xsave.extended_state: 31 832 1088 0
machdep.cpu.xsave.extended_state1: 15 832 256 0
machdep.cpu.arch_perf.version: 4
machdep.cpu.arch_perf.number: 4
machdep.cpu.arch_perf.width: 48
machdep.cpu.arch_perf.events_number: 7
machdep.cpu.arch_perf.events: 0
machdep.cpu.arch_perf.fixed_number: 3
machdep.cpu.arch_perf.fixed_width: 48
machdep.cpu.cache.linesize: 64
machdep.cpu.cache.L2_associativity: 4
machdep.cpu.cache.size: 256
machdep.cpu.tlb.inst.large: 8
machdep.cpu.tlb.data.small: 64
machdep.cpu.tlb.data.small_level1: 64
machdep.cpu.address_bits.physical: 39
machdep.cpu.address_bits.virtual: 48
machdep.cpu.tsc_ccc.numerator: 266
machdep.cpu.tsc_ccc.denominator: 2
machdep.cpu.max_basic: 22
machdep.cpu.max_ext: 2147483656
machdep.cpu.vendor: GenuineIntel
machdep.cpu.brand_string: Intel(R) Core(TM) i7-8700B CPU @ 3.20GHz
machdep.cpu.family: 6
machdep.cpu.model: 158
machdep.cpu.extmodel: 9
machdep.cpu.extfamily: 0
machdep.cpu.stepping: 10
machdep.cpu.feature_bits: 9221960262849657855
machdep.cpu.leaf7_feature_bits: 43806655 1073741824
machdep.cpu.leaf7_feature_bits_edx: 3154128384
machdep.cpu.extfeature_bits: 1241984796928
machdep.cpu.signature: 591594
machdep.cpu.brand: 0
machdep.cpu.features: FPU VME DE PSE TSC MSR PAE MCE CX8 APIC SEP MTRR PGE MCA CMOV PAT PSE36 CLFSH DS ACPI MMX FXSR SSE SSE2 SS HTT TM PBE SSE3 PCLMULQDQ DTES64 MON DSCPL VMX SMX EST TM2 SSSE3 FMA CX16 TPR PDCM SSE4.1 SSE4.2 x2APIC MOVBE POPCNT AES PCID XSAVE OSXSAVE SEGLIM64 TSCTMR AVX1.0 RDRAND F16C
machdep.cpu.leaf7_features: RDWRFSGS TSC_THREAD_OFFSET SGX BMI1 HLE AVX2 SMEP BMI2 ERMS INVPCID RTM FPU_CSDS MPX RDSEED ADX SMAP CLFSOPT IPT SGXLC MDCLEAR TSXFA IBRS STIBP L1DF ACAPMSR SSBD
machdep.cpu.extfeatures: SYSCALL XD 1GBPAGE EM64T LAHF LZCNT PREFETCHW RDTSCP TSCI
machdep.cpu.logical_per_package: 16
machdep.cpu.cores_per_package: 8
machdep.cpu.microcode_version: 246
machdep.cpu.processor_flag: 5
machdep.cpu.core_count: 6
machdep.cpu.thread_count: 12
</pre>

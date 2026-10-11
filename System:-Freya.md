# Freya
* Motherboard: [P2L97-DS](Logic%3a-ASUS-P2L97-DS)
* RAM: 4x 128M 168 pin DIMM
* IDE0-M: [Quantum Fireball+ LM30](ATA#fireball-plus-lm)
* IDE1-M: LG DVD
* Debian 12

### neofetch
<pre>
       _,met$$$$$gg.          root@freya 
    ,g$$$$$$$$$$$$$$$P.       ---------- 
  ,g$$P"     """Y$$.".        OS: Debian GNU/Linux 12 (bookworm) i686 
 ,$$P'              `$$$.     Host: System Name 
',$$P       ,ggs.     `$$b:   Kernel: 6.1.0-45-686-pae 
`d$$'     ,$P"'   .    $$$    Uptime: 33 mins 
 $$P      d$'     ,    $$P    Packages: 1398 (dpkg) 
 $$:      $$.   -    ,d$$'    Shell: bash 5.2.15 
 $$;      Y$b._   _,d$P'      CPU: Pentium II (Klamath) (2) @ 300MHz 
 Y$$.    `.`"Y$$$$P"'         GPU: 00:0c.0 Matrox Electronics Systems Ltd. MGA 2164W [Millennium II] 
 `$$b      "-.__              Memory: 201MiB / 490MiB 
  `Y$$
   `Y$$.                                              
     `$$b.                                            
       `Y$$b.
          `"Y$b._
              `"""
</pre>

<img width="419" height="177" alt="image" src="https://github.com/user-attachments/assets/ee33ff17-b9a6-4e34-90b0-1b33670ad4fd" />

### llsblk -o NAME,FSTYPE,FSVER,LABEL,SIZE,MOUNTPOINT,UUID
```
NAME   FSTYPE FSVER LABEL        SIZE MOUNTPOINT   UUID
sda                            476.9G              
├─sda1                             1K              
├─sda3 vfat   FAT16 MSDOS-6V22 448.4M /mnt/msdos   3A55-1A24
├─sda4 vfat   FAT32              3.9G /mnt/win98se 094C-1B18
├─sda5 swap   1                  953M [SWAP]       72d0d3ee-d020-4321-a4da-93e3fff1b9b9
└─sda6 ext4   1.0              279.4G /            dac746b8-3738-48a5-b630-34395dd09884
sr0                              3.7G              
```

## Benchmarks
* [Coremark](Benchmark%3a-Coremark) 531
* [CrystalMark](Benchmark%3a-CrystalMark#freya) 
* [[Geekbench]] Versions 2-4 crash due  to invalid op-code.

### lspci
<pre>
00:00.0 Host bridge: Intel Corporation 440LX/EX - 82443LX/EX Host bridge (rev 03)
00:01.0 PCI bridge: Intel Corporation 440LX/EX - 82443LX/EX AGP bridge (rev 03)
00:04.0 ISA bridge: Intel Corporation 82371AB/EB/MB PIIX4 ISA (rev 01)
00:04.1 IDE interface: Intel Corporation 82371AB/EB/MB PIIX4 IDE (rev 01)
00:04.2 USB controller: Intel Corporation 82371AB/EB/MB PIIX4 USB (rev 01)
00:04.3 Bridge: Intel Corporation 82371AB/EB/MB PIIX4 ACPI (rev 01)
00:06.0 SCSI storage controller: Adaptec AIC-7880U
00:09.0 Ethernet controller: 3Com Corporation 3c900 10Mbps Combo [Boomerang]
00:0c.0 VGA compatible controller: Matrox Electronics Systems Ltd. MGA 2164W [Millennium II]
</pre>

### lscpu
<pre>
Architecture:                i686
  CPU op-mode(s):            32-bit
  Address sizes:             36 bits physical, 32 bits virtual
  Byte Order:                Little Endian
CPU(s):                      2
  On-line CPU(s) list:       0,1
Vendor ID:                   GenuineIntel
  Model name:                Pentium II (Klamath)
    CPU family:              6
    Model:                   3
    Thread(s) per core:      1
    Core(s) per socket:      1
    Socket(s):               2
    Stepping:                4
    BogoMIPS:                601.37
    Flags:                   fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov mmx cpuid pti
Vulnerabilities:             
  Gather data sampling:      Not affected
  Indirect target selection: Not affected
  Itlb multihit:             KVM: Mitigation: VMX unsupported
  L1tf:                      Mitigation; PTE Inversion
  Mds:                       Vulnerable: Clear CPU buffers attempted, no microcode; SMT disabled
  Meltdown:                  Mitigation; PTI
  Mmio stale data:           Unknown: No mitigations
  Reg file data sampling:    Not affected
  Retbleed:                  Not affected
  Spec rstack overflow:      Not affected
  Spec store bypass:         Vulnerable
  Spectre v1:                Mitigation; usercopy/swapgs barriers and __user pointer sanitization
  Spectre v2:                Mitigation; Retpolines; STIBP disabled; RSB filling; PBRSB-eIBRS Not affected; BHI Not affected
  Srbds:                     Not affected
  Tsa:                       Not affected
  Tsx async abort:           Not affected
  Vmscape:                   Not affected
</pre>
```
       _,met$$$$$gg.             enospc@Thor 
    ,g$$$$$$$$$$$$$$$P.          ----------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 8.11 () x86_64 
 ,$$P'              `$$$.        Host: 4157CTO ThinkStation S20 
',$$P       ,ggs.     `$$b:      Kernel: 3.16.0-6-amd64 
`d$$'     ,$P"'   .    $$$       Uptime: 2 days, 20 hours, 39 mins 
 $$P      d$'     ,    $$P       Packages: 1117 (dpkg) 
 $$:      $$.   -    ,d$$'       Shell: bash 4.3.30 
 $$;      Y$b._   _,d$P'         Terminal: /dev/pts/0 
 Y$$.    `.`"Y$$$$P"'            CPU: Intel Xeon W3520 (8) @ 2.6GHz 
 `$$b      "-.__                 GPU: NVIDIA Corporation Quadro FX 5800 
  `Y$$                           Memory: 0.21 GiB / 11.75 GiB (1%) 
   `Y$$.                         Network: 1 Gbps 
     `$$b.                       BIOS: LENOVO (04/03/2013) 
       `Y$$b.
          `"Y$b._                                        
              `"""                                       
```
# Raison d'etre
nVIDIA Quadro FX 5800 has Compute Capability 1.3.  CUDA dropped support at 6.5.  Debian 8 supports working video driver and CUDA 6.

### nvidia-smi
```
+------------------------------------------------------+                       
| NVIDIA-SMI 340.106    Driver Version: 340.106        |                       
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  Quadro FX 5800      Off  | 0000:03:00.0     N/A |                  N/A |
| 35%   60C    P8    N/A /  N/A |     61MiB /  4095MiB |     N/A      Default |
+-------------------------------+----------------------+----------------------+
```
### nvcc --version
```
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2013 NVIDIA Corporation
Built on Thu_Mar_13_11:58:58_PDT_2014
Cuda compilation tools, release 6.0, V6.0.1
```

# Notes
Initially neofetch was not resolving GPU name
```
       _,met$$$$$gg.             enospc@Thor 
    ,g$$$$$$$$$$$$$$$P.          ----------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 8.11 () x86_64 
 ,$$P'              `$$$.        Host: 4157CTO ThinkStation S20 
',$$P       ,ggs.     `$$b:      Kernel: 3.16.0-6-amd64 
`d$$'     ,$P"'   .    $$$       Uptime: 2 days, 20 hours, 24 mins 
 $$P      d$'     ,    $$P       Packages: 1101 (dpkg) 
 $$:      $$.   -    ,d$$'       Shell: bash 4.3.30 
 $$;      Y$b._   _,d$P'         Terminal: /dev/pts/0 
 Y$$.    `.`"Y$$$$P"'            CPU: Intel Xeon W3520 (8) @ 2.6GHz 
 `$$b      "-.__                 GPU: NVIDIA Corporation Device 0593 
  `Y$$                           Memory: 0.21 GiB / 11.75 GiB (1%) 
   `Y$$.                         Network: 1 Gbps 
     `$$b.                       BIOS: LENOVO (04/03/2013) 
       `Y$$b.
          `"Y$b._                                        
              `"""                                       
```
`neofetch` gets GPU info using
```
lspci -nnk
```
`pci.ids` does not include reference to subsystem 0593.  This can be added, second line below with 2 leading tabs.
```
	05fd  GT200GL [Quadro FX 5800]
		10de 0593  Quadro FX 5800
```
## Future steps
Why It Makes Sense to Submit

• Upstream encourages missing subsystem entries. The [pci.ids(5) manual page](https://www.google.com/goto?url=CAESbAHEIkXXD872zcAkhLn5GJxCUQjKofpgljQQyikamv-AGEwNJy7Wf4YKRiUsotf9qn1fo92xRJpmeeGpBjffCc0roQwDqErm1t4UCCtdtL0GbPwSgTjR4pZZw37t__AoASxwFAQ8mdwDZWeD9g) explicitly asks users to contribute missing vendor, device, and subsystem IDs so hardware databases stay accurate.
• Even Neofetch's own FAQ recommends it. The Neofetch FAQ specifically advises users whose GPUs show raw hex IDs to submit their verified subsystem ID to pci-ids.ucw.cz.
• It benefits legacy hardware archiving. Workstations running older Quadro cards (like the FX 5800) still use lspci and hardware inventory tools, so having the board-level subsystem ([1](https://www.google.com/goto?url=CAESbAHEIkXXD872zcAkhLn5GJxCUQjKofpgljQQyikamv-AGEwNJy7Wf4YKRiUsotf9qn1fo92xRJpmeeGpBjffCc0roQwDqErm1t4UCCtdtL0GbPwSgTjR4pZZw37t__AoASxwFAQ8mdwDZWeD9g)0de:0593 under 10de:05fd) documented helps everyone with that exact reference card.

How to Submit It Properly

1. Do not open a GitHub PR. The pciutils/pciids GitHub mirror is read-only and automatically generated from the central database.
2. Use the web form or email.
	• Go to The PCI ID Repository, browse to Vendor [1](https://www.google.com/goto?url=CAESfgHEIkXXAjig322qZBNj_m_T4PlEnKt036rjbBHe2UxaNBg02cUJjqh9KEaZivo4B7QiZkMOeFC7qmJDYKfWjW8wEH_MgIU5aeWPvDgZYqNucr683Ds1zeb5j1cydBOtRs2SuCpn88ifBRw-H-Cm9e_sIQ9NNt05otlfzYDd0g)0de (NVIDIA Corporation) → Device 05fd (GT200GL [Quadro FX 5800]), and submit a new subsystem entry (10de 0593 → Quadro FX 5800).
	• Alternatively, email a unified diff or description to pci-ids@ucw.cz.
3. Follow naming conventions. Keep the subsystem name concise—Quadro FX 5800 (without repeating NVIDIA or the chip codename GT200GL, since lspci already prints the vendor and primary device name alongside it).

# Links
* [Thor](System%3a-Thor)
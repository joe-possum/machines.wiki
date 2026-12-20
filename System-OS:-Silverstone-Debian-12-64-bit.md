```
       _,met$$$$$gg.          root@silverstone 
    ,g$$$$$$$$$$$$$$$P.       ---------------- 
  ,g$$P"     """Y$$.".        OS: Debian GNU/Linux 12 (bookworm) x86_64 
 ,$$P'              `$$$.     Host: P5W DH Deluxe 
',$$P       ,ggs.     `$$b:   Kernel: 6.1.0-59-amd64 
`d$$'     ,$P"'   .    $$$    Uptime: 7 mins 
 $$P      d$'     ,    $$P    Packages: 1444 (dpkg) 
 $$:      $$.   -    ,d$$'    Shell: bash 5.2.15 
 $$;      Y$b._   _,d$P'      CPU: Intel Pentium 4 3.20GHz (2) @ 3.211GHz 
 Y$$.    `.`"Y$$$$P"'         GPU: NVIDIA Quadro K5000 
 `$$b      "-.__              Memory: 326MiB / 7940MiB 
  `Y$$
   `Y$$.                                              
     `$$b.                                            
       `Y$$b.
          `"Y$b._
              `"""
```

# Raison d'etre
Quadro K5000 requires nVidia 470 driver, which in turn requires Linux 6.1 kernel.  Debian 12 is last version with this kernel.  Geforce GTX 960 will require 580 driver, which is native to Debian 12, but which can be installed on Debian 13.

# Notes
### Installing nVidia 470 driver
Add contrib non-free to apt sources.
```
apt install linux-headers-$(uname -r) nvidia-tesla-470-driver
```

# Links
* [Silverstone](System%3a-Silverstone)
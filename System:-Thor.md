Lenovo ThinkStation S20.  Released 2009.
* [User Guide](https://github.com/user-attachments/files/33308754/User_Guide-Thinkstation_S20.pdf)
* [Hardware Maintenance Manual](https://github.com/user-attachments/files/33308970/Hardware_Maintenance_Manual-ThinkStation_S20.pdf)
### PCIe
* 2.0 16x : [nVidia Quadro FX 5800](Graphics-Cards#fx-5800)

# Multiboot
* [Debian 8.11](System-OS%3a-Thor-Jessie)

### neowofetch
``` 
       _,met$$$$$gg.             root@thor 
    ,g$$$$$$$$$$$$$$$P.          --------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 13.7 (trixie) x86_64 
 ,$$P'              `$$$.        Host: 4157CTO ThinkStation S20 
',$$P       ,ggs.     `$$b:      Kernel: 6.12.111+deb13-amd64 
`d$$'     ,$P"'   .    $$$       Uptime: 3 days, 6 hours, 1 min 
 $$P      d$'     ,    $$P       Packages: 1425 (dpkg) 
 $$:      $$.   -    ,d$$'       Shell: bash 5.2.37 
 $$;      Y$b._   _,d$P'         Resolution: 1920x1200 
 Y$$.    `.`"Y$$$$P"'            CPU: Intel Xeon W3520 (8) @ 2.6GHz 
 `$$b      "-.__                 GPU: NVIDIA Quadro FX 5800 
  `Y$$                           Memory: 0.88 GiB / 11.67 GiB (7%) 
   `Y$$.                         Network: 1 Gbps 
     `$$b.                       BIOS: LENOVO 1.46 (04/03/2013) 
       `Y$$b.
          `"Y$b._                                        
              `"""                                       
```

### Benchmarks
* [Geekbench 3](Geekbench#geekbench-3) --- 2308 / 4828
* [Geekbench 4](Geekbench#geekbench-4) --- 2658 / 8864
* [Geekbench 5](Geekbench#geekbench-5) --- 562 / 2279
* [Geekbench 6](Geekbench#geekbench-6) --- 491 / 1695
* [Geekbench 7](Geekbench#geekbench-7) --- 585 / 1843
* [Geekbench AI](Geekbench#geekbench-ai) --- CPU TensorFlow Lite 16 /16 / 13
* [gl2mark2](Benchmark%3a-glmark2) --- 390

<img width="603" height="821" alt="image" src="https://github.com/user-attachments/assets/2e57d33a-e1fb-4aa8-b33f-94b4869596db" />
<img width="631" height="641" alt="image" src="https://github.com/user-attachments/assets/141f3b8a-4ce7-4ac5-970f-5aece508bb7d" />

# Notes
nVidia Quadro FX 5800 is Compute Capability 1.3.  The last version of CUDA to support 1.3 was CUDA version 6.5.  Debian 8 (Jessie) is most compatible
* nvidia-legacy-340xx-driver in non-free
* GCC 4.9
Login crashes.  Add `nouveau.noaccel=1` to kernel command-line.
### Install script
[thor.sh](http://192.168.0.5/install/thor.sh)
```
wget http://192.168.0.5/install/thor.sh
```

# Links
* [[IBM PC Compatible and Wintel Computers]]

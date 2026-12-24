```
# neowofetch 
       _,met$$$$$gg.             root@odin 
    ,g$$$$$$$$$$$$$$$P.          --------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 13.8 (trixie) x86_64 
 ,$$P'              `$$$.        Kernel: 6.12.117+deb13-amd64 
',$$P       ,ggs.     `$$b:      Uptime: 6 mins 
`d$$'     ,$P"'   .    $$$       Packages: 1424 (dpkg) 
 $$P      d$'     ,    $$P       Shell: bash 5.2.37 
 $$:      $$.   -    ,d$$'       Resolution: 1920x1200 
 $$;      Y$b._   _,d$P'         Terminal: /dev/pts/4 
 Y$$.    `.`"Y$$$$P"'            CPU: Intel i7-6850K (12) @ 4.0GHz 
 `$$b      "-.__                 GPU: AMD ATI Radeon RX 580 ARMOR 8G OC 
  `Y$$                           Memory: 1.72 GiB / 125.71 GiB (1%) 
   `Y$$.                         Network: 100 Mbps 
     `$$b.                       BIOS: American Megatrends Inc. 5.11 (08/08/201 
       `Y$$b.
          `"Y$b._                                        
              `"""                                       
```

### Benchmarks
* [Geekbench 4](Geekbench#geekbench-4) --- 4874 / 25252
* [Geekbench 5](Geekbench#geekbench-5) --- 1072 / 6433
* [Geekbench 6](Geekbench#geekbench-6) --- 1310 / 6495
* [Geekbench 7](Geekbench#geekbench-7) --- 1279 / 7262

### lsblk -o NAME,SERIAL,PTTYPE,SIZE,PARTTYPENAME,MOUNTPOINT
```
NAME        SERIAL       PTTYPE   SIZE PARTTYPENAME         MOUNTPOINT
sda         2K1020085300 dos    476.9G                      
├─sda1                   dos     97.7G HPFS/NTFS/exFAT      
├─sda2                   dos        1K Extended             
├─sda5                   dos    363.3G Linux                /mnt/debian10
└─sda6                   dos       16G Linux swap / Solaris 
sdb         2K1020085299 dos    476.9G                      
└─sdb1                   dos    476.9G Linux                /mnt/Customers
sdc         2K1120196980 dos    476.9G                      
└─sdc1                   dos     23.3G Linux                
sdd         2L03292B76Y2 dos    476.9G                      
└─sdd1                   dos    476.9G Linux                /mnt/asus-data
nvme0n1     23423K800384 dos    931.5G                      
├─nvme0n1p1              dos    915.6G Linux                /
├─nvme0n1p2              dos        1K W95 Ext'd (LBA)      
└─nvme0n1p5              dos       16G Linux swap / Solaris [SWAP]
```
# Links
* [[IBM PC Compatible and Wintel Computers]]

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

# Links
* [Thor](System%3a-Thor)
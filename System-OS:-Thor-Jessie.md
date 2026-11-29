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
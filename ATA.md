# PATA/SATA Adapters, Drives and Emulators

# Adaptors
## LSI Logic 
### MegaRAID i4 Series 511
* [Quick Hardware Setup Guide](https://github.com/user-attachments/files/26971940/352_mr_i4_qhsg.pdf)
* PCI
* 4 channel IDE raid
* Has Silicon Image SiI0649 controllers, Ultra ATA/100

## Sonnet
### Tempo Ultra ATA66
* [Data Sheet](https://github.com/user-attachments/files/35783898/tempoa66_datasheet.pdf)
* PCI
* Ordered 12/2 for [Earth Tiger](System%3a-Earth-Tiger)

## Unbranded
### USB 3.0 to SATA&IDE Hard Drive Converter
<img width="480" height="320" alt="image" src="https://github.com/user-attachments/assets/0472a234-4182-4eee-8e18-b195ac2c3070" />
<img width="435" height="320" alt="image" src="https://github.com/user-attachments/assets/8f86d17d-64bb-4d42-9d54-fed5295a1a86" />
* Requires a USB male A cable

### CF-IDE40 V.EO
* CF card to IDE adapter

# Internal Drives
## ADATA
### ASU800SS-128GT
* 2.5in
* SATA 6Gb/s
* 128 GB

## Fujitsu
### MTH2080AT
* [Datasheet](https://github.com/user-attachments/files/33932634/MTH2080AT.pdf)
* 80 GB
* ATA-6
* G3 drive drawer

## Intel
### SSDSC2BB120G7R
* [Data sheet](https://github.com/user-attachments/files/33932125/ssd-dc-s3500-spec.pdf)
* 2.5in
* SATA 6Gb/s
* 120 GB

## LG
### GSA-4163B
Super Multi DVD Drive
* ATAPI
* ROM VER A104
* May 2005
* [Freya](System%3a-Freya)

## Maxtor
### 51023H2
* 10.2 GB
* [Earth-Tiger](System%3a-Earth-Tiger)

## Quantum
### Fireball EX6.4
* 6.4 GB
* ATA-5 / Ultra ATA/66
* [Earth-Tiger](System%3a-Earth-Tiger)

### Fireball Plus LM
* 30.0 G
* hdparm reports C/H/S 28629/64/32

## Samsung
### PM871b
* 256 GB
* SATA
* SSD
* Location: [Loki](System%3a-Loki)

## Seagate
### Barracuda LP
* 2 TB
* SATA
* Disk crate

### Barracuda 7200.10 PATA
* [Product Manual](https://github.com/user-attachments/files/35777313/100402369f.pdf)
* [Installation Guide](https://github.com/user-attachments/files/35777342/100402370a.pdf)
* [Data Sheet](https://github.com/user-attachments/files/35777366/ds_barracuda_7200_10.pdf)
* 160 GB (ST3160215A)
* IDE/100
* Ordered 12/2 for [Earth Tiger](System%3a-Earth-Tiger)

### Barracuda 7200.12
* 250 GB
* SATA
* Disk crate

### Momentus 5400.2 ST96812AS
* [Product Manual](https://github.com/user-attachments/files/26874279/st9100824as.pdf)
* 60 GB
* SATA II
* 5400 RPM
* [Fire Pig](System%3a-Fire-Pig)

### Momentus 5400.2 ST9100824AS
* [Product Manual](https://github.com/user-attachments/files/26874279/st9100824as.pdf)
* 100 GB
* SATA II
* 5400 RPM
* [Futrus](System%3a-Futrus)

### Momentus 5400.2 ST9120821AS
* [Product Manual](https://github.com/user-attachments/files/26874279/st9100824as.pdf)
* 120 GB
* SATA II
* 5400 RPM
* ordered 10/24

### Momentus 7200.3 ST9320421ASG
* 320 GB
* SATA 2.6
* Bad

### Momentus 7200.4 ST9500420ASG
* [Data sheet](https://github.com/user-attachments/files/33932374/ds_momentus_7200_4.pdf)
* 500 GB
* SATA 2.6
* Location: G3 Drive drawer 

## Toshiba
### THNSNH512GCST
* 512 GB
* G3 drive drawer

## Western Digital
### WD800
* 80 GB
* ATA/100 / ATA-6
* 2x [Water-Sheep](System%3a-Water-Sheep)

# Emulation
## OWC
### OWCSSDMXLE120
* 120 GB
* SATA via IDE2SATA adapter

# External Drives
### LaCie Quadra
* 1 TB
* USB 2.0 / Firewire 800 / Firewire 400 / eSATA
* Location: by desk

# Notes
## TRIM
Data Set Management Command (with the TRIM attribute).  Instruct SSD to erase freed sectors.
### Linux
#### Verification of support
```
$ lsblk --discard
NAME        DISC-ALN DISC-GRAN DISC-MAX DISC-ZERO
sda                0      512B       2G         0
└─sda1             0      512B       2G         0
sde                0        0B       0B         0
```
Non-zero DISC-GRAN and DISC-MAX indicate drive supports TRIM.
#### Periodic execution
```bash
$ systemctl status fstrim.timer
● fstrim.timer - Discard unused filesystem blocks once a week
     Loaded: loaded (/usr/lib/systemd/system/fstrim.timer; enabled; preset: enabled)
     Active: active (waiting) since Wed 2026-10-21 15:57:13 CDT; 2 weeks 0 days ago
 Invocation: cfbd30cf6db94759b1a86a69baf0eec8
    Trigger: Mon 2026-11-09 00:18:43 CST; 4 days left
   Triggers: ● fstrim.service
       Docs: man:fstrim
```
#### Immediate execution
```bash
# fstrim -va
```

### MacOS
By default TRIM is only enabled for Apple authorized SSD.  Introduced in OS X 10.6.8.  In 10.10.0 kext signing was introduced which potentially broke enabling via trim enabler until `trimforce` was introduced.
#### Verify Status
```bash
$ system_profiler SPSerialATADataType | grep "TRIM"
          TRIM Support: No
```
For NVMe
```
$ system_profiler SPNVMeDataType | grep "TRIM"
```

#### Enable
From OS X 10.10.4 this command was added:
```bash
# trimforce enable
```
This will require reboot to take effect.
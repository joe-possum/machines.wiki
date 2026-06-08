# SCSI Adapters, Drives and Emulators

## Adapters
### Adaptec
Adaptec BIOS maps SCSI LBA to CHS with 1 !MB cylinders of 64 heads and 32 sectors per track.  Given BIOS limit of 1024 cylinder, this allows up to 1 GB access.  For larger disks, there is an optional mode using 255 heads, 63 sectors/track for 8.2 MB/cylinder, up to 8 GB.

Bochs allows a maximum of 16 heads, however does allow greater than 1024 cylinders.  2048/16/32 will map to 1024/32/32; 4096/15/32 will map to 1024/64/32 which matches Adaptec mapping.
* [Adaptec AHA-1542C](SCSI%3a-AHA1542C) ISA
* [Adaptec AVA 2906](SCSI%3a-AVA2906) PCI
* [Adaptec AHA-2940U2W](SCSI%3a-AVA2940U2W) PCI
* [Adaptec AHA-2940UW](SCSI%3a-AVA2940UW) PCI
### Intra Server Technologies
* [Intra Server 2105-00](SCSI%3a-Intra-Server-2105)

## Emulators
* [ZuluSCSI Blaster](SCSI%3a-ZuluSCSI-Blaster)
* [LM PiSCSI](SCSI%3a-LM-PiSCSI))

## Cables
### 68 pin
* 5 ft 6 connector: taps at 19, 29, 39, 49 & 59 inches

## Adapters
### 68 pin wide to SCA 80
* 1x
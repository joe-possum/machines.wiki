![MetalSnake](https://github.com/user-attachments/assets/659eed46-af23-4865-b605-fc7b5239360f)
* [[Mac OS]] 10.4.11
* [Apple](Apple-Computers) iBook
# Hardware Overview
|||
|---|---|
|  Machine Name|	iBook|
|  Machine Model|	PowerBook4,1|
|  CPU Type|	PowerPC 750  (22.14)|
|  Number Of CPUs|	1|
|  CPU Speed|	500 MHz|
|  L2 Cache (per CPU)|	256 KB|
|  Memory|	640 MB|
|  Bus Speed|	67 MHz|
|  Boot ROM Version|	4.2.0f4|

* [[Open Firmware]]
* [VGA KVM](Switches#eKL81UA) channel 7
* [[Apple Computers]]
* [Everymac](https://everymac.com/systems/apple/ibook/specs/ibook_500.html)

### Open Firmware
Press [option][command][o][f] during boot

### Installing from DVD
Drive is CD-RW. dd Install DVD to USB drive. Pressing [c] during boot works, but only if no OS is installed.

The following worked with Flash drive image of DVD inserted in frontmost USB slot (beside display port) :
<pre>
boot usb0/disk1:3,\\:tbxi
</pre>
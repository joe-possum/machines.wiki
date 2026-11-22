* USB 1.1; female [Type-B](USB-Connectors#type-b)

# Notes
Power supply dead.
* 30 V, 400 mA
* negative core (stripe), positive shell

Somewhat indeterminate startup.
* Initial high current initialization, eventually drops to sleep state
* Remains in high current with light on

# Supported software
These look pretty minimal and probably not worth the effort.
* Windows 2000
* Windows XP

# Third Party Software
* [VueScan](https://www.hamrick.com/vuescan/vuescan.htm)
This installs on [Mac OS 15.8.1](MacOS).  Looks good.  Untried.

# Linux
Supported by Sane.  Provide user permissions:
```
# usermod -aG scanner <username>
```
Default mode appears to be monochrome; default file format [PNM](https://en.wikipedia.org/wiki/Netpbm):
```
scanimage > image.pnm
```
Color image
```
scanimage --mode Color > color-image.pnm
```

# Links
* [[Audio Video Hardware]]

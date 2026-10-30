# Debian
## Potato
* Version 2.2
* [Archive of 2.2 CD images](https://archive.org/details/Debian-GNULinux-2.2-arch-i386-CD)

## Woody
* Version 3.0
* [Archive of 3.01r6 DVD](https://archive.org/details/debian_3.0r6_i386)

## Sarge
* Version 3.1
* [Archive of 3.1r8 DVD images](https://archive.org/details/debian_3.1r8_i386)

## Squeeze
* Version 6
* [Archive of CD/DVD images](https://archive.org/details/debian-squeeze-6010-32bit)
* Last release to support 80386?


# Links
* [Releases](https://www.debian.org/releases/)

# Local Mirror
Hosting a local mirror of an older Debian distribution (such as Wheezy, Jessie, Stretch, or Buster) requires pulling packages from the [Debian Archive](https://www.google.com/goto?url=CAESXgHrOzAVD4p3D-iQD2R0XtEHBz4NsF0NsVQzJpg5rrLwhw9Zybpx-ye6H2BMNkr6fwzkdEDjM2GT2_EwSmIOV3P-6SYnFjet2sqV-ciyuO5xuLwc075ajRjTeOTrC68) (archive.debian.org) rather than the main modern mirrors, because older releases are moved out of active repositories.

## Step [1](https://www.google.com/goto?url=CAESXwHrOzAV8AjwXwYMft26fFrmspecYkzJ-oXt9P7nlRQP05r0hzN4fy_noOEwWB5PR9DRvzY0xPEoOsI0d7ZI-mM3kURLvIVDT-RDs_skcrxBSb9YycOPlwlzfxPDyVSG): Install Required Tools

Install the necessary package tools on your mirror server using apt:
```bash
sudo apt update
sudo apt install debmirror apache2 rsync gnupg -y
```
Use code with caution.

## Step 2: Create a Local Storage Directory

Create a directory to hold the archived distribution files. Ensure you have adequate disk space (older releases like Wheezy take roughly 80GB+ depending on selected architectures and components):
```bash
sudo mkdir -p /srv/debian-archive
```
Use code with caution.

## Step 3: Use debmirror to Pull the Older Distribution

Older Debian releases must pull from archive.debian.org. Use debmirror and specify the codename of the old distribution (e.g., stretch or wheezy) along with the archive base path:
```bash
debmirror \
  --host=archive.debian.org \
  --root=/debian \
  --method=http \
  --dist=stretch \
  --section=main,contrib,non-free \
  --arch=amd64 \
  --nosource \
  --progress \
  --keyring=/usr/share/keyrings/debian-archive-keyring.pgp \
  /srv/debian-archive
```
Use code with caution.
• --dist: Replace stretch with the target codename of the older release you need.
• --arch: Limit architectures (e.g., amd64, i386) to save disk space.
• --nosource: Skip source packages to reduce download size.
• --keyring: Use Debian's official archive keyring to validate GPG signatures for historical releases.

## Step 4: Configure the Web Server (Apache or Nginx)

Expose the local directory over HTTP so client machines on your network can access it.
If using Apache, create or update a configuration file under /etc/apache2/sites-available/debian-archive.conf:
```apache
<VirtualHost *:80>
    DocumentRoot /srv/debian-archive
    <Directory /srv/debian-archive>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
</VirtualHost>
```
Use code with caution.
Enable the site and reload Apache:
```bash
sudo a2ensite debian-archive
sudo systemctl reload apache2
```
Use code with caution.

## Step 5: Configure Client Machines

On the target machines that need to pull packages from your local mirror, update their /etc/apt/sources.list to point to your mirror server's IP address or local hostname:
```text
deb http://<YOUR-MIRROR-IP>/ stretch main contrib non-free
```
Use code with caution.
Run sudo apt update on the client machine to start using the local archive mirror.
Learn how the apt-mirror tool creates a local copy of upstream sources:
[1](https://www.google.com/goto?url=CAEShQEB6zswFb8BY2bleEPi5HFYKFkPN-02RRkeaArjYHvLKYJ5jYSFNKQeJ3lDVjCEvy0qVPVuw2Ia3DELz8SCoJ_mnfw9n1MFkaF7PMZur3Q0_pWMPe_uThL2zOfUQjNxdsJUxVhKw1tq1gcBn9Nmrl6d6VdSEUg1nTBNhPslZmTxR_wW7lRV)0m
Debian Tool Apt Mirror Creates A Local Copy Of Upstream ...
2 years ago
YouTube · Bhaskar Chowdhury  ...Musing with GNU_Linux!!

Further Exploration

Debian details official rules and scriptsets for running an archive mirror.
Apr 4, 2025About this result

# Use with netinst
To use a Debian netinstaller (netinst) with a local mirror, you need to manually specify the custom hostname/IP and directory path of your local mirror during the Configure the package manager step of the Debian Installer.

## Step-by-Step Instructions

1. Boot into the Debian Netinstaller:
	• Start your machine using your bootable Debian netinst USB or ISO.
	• Proceed through initial steps (language, location, keyboard layout, network configuration).
	• If your local mirror is on the local network (LAN), ensure the machine gets a valid IP address via DHCP or configure a static IP so it can reach your mirror server.
2. Reach the Package Manager Configuration:
	• Continue through disk partitioning and base system installation steps until you reach the screen titled Configure the package manager (asking where your packages should come from).
3. Select "enter information manually":
	• When asked to choose a country and a mirror from the official list, scroll past the standard list or choose enter information manually (or switch to expert mode if the standard menu does not show the custom option for your release version).
	• Enter the hostname or IP address of your local mirror server (e.g., [1](https://www.google.com/goto?url=CAESaQHrOzAVpRbr9ApVKtD9GWPAzuAt-0ATw4Ehi5XmaV9EwBiRUHPwukJOBhG-fMibFlYni-2-BIc-C406QyVgkl_mFW9hjM35K07by1cFzQVrZkTw2X3-nDME2bB6Fvc_AeHZ_rwCVbQ6qQ)92.168.1.50 or mirror.internal.local).
4. Specify the Mirror Directory Path:
	• Enter the directory path where the Debian archive is hosted on your local server. By default, Debian expects /debian unless you configured your web server differently.
5. Configure HTTP Proxy (if applicable):
	• If your local mirror requires an HTTP proxy or caching proxy (like Squid or apt-cacher-ng), input the proxy URL; otherwise, leave the HTTP proxy field blank and continue.
6. Complete the Installation:
	• Proceed through the popularity contest prompt and select your software tasks (such as choosing a desktop environment or a standard system utilities / SSH server). The installer will fetch all packages directly from your local network mirror instead of downloading them over the internet.


It is entirely possible to customize a Debian netinst ISO to hardcode your local mirror.
To do this, you inject an automated configuration file known as a preseed file (preseed.cfg) directly into the ISO. When the customized installer boots, it reads this file and automatically configures your network mirror without asking you to type it in manually.
Here is how to set up the preseed parameters and remaster the ISO.

## Step [1](https://www.google.com/goto?url=CAESXwHrOzAVABgD1F3R80qsMOGRwUqgjjSBaJ9E1CKjk_JASXRguwUIxpCIZk6ELF-MI6wm3_wt-SKE5UL12uB0d7o_5aOAjyJv9sVJ1p9pFUbVS6XpHZFB64pbXap2sKC7): Create your preseed.cfg

Create a plain text file named preseed.cfg. Paste the following configuration lines into it, replacing the hostname and directory with your actual local mirror's details:
```text
# Tells the installer to bypass the country mirror list and enter manually
d-i mirror/country string manual

# The IP or hostname of your local mirror
d-i mirror/http/hostname string 192.168.1.50

# The path to your debian repository directory on the mirror (usually /debian)
d-i mirror/http/directory string /debian

# Optional: If you don't use a proxy, leave this blank
d-i mirror/http/proxy string
```
(Note: If your local mirror uses HTTPS, swap out http for https in the keys above).

## Step 2: Remaster the netinst ISO

You will need a Linux machine with bsdtar (from libarchive-tools) and xorriso installed to unpack and rebuild the ISO.

1. Extract the original ISO

Download your official Debian netinst ISO and extract its contents into a working directory:
```bash
mkdir isofiles
bsdtar -C isofiles -xf debian-1[2](https://www.google.com/goto?url=CAESowEB6zswFUzvND0znI-mcZdhmAfcS0HftB_Vo8KfBIchyihaTuyQ1KcXw6np9YCoMdozUUdQJj8oBUZGKxO8bBWaJp5E4b7JOuBn3wZYb0HOtrnnIfdjHtkQXzBqE5M75-6k1ZzNryyrsQyv34-AkXoSXKjhbrBH_eOfmNoPjb8hqiW-SeDMcj8PNxJTUc690yhtuOw4hrR78GwOl2akbKwc7aWa)-amd64-netinst.iso
```

2. Make the directory writable

```bash
chmod -R +w isofiles
```

3. Add the preseed file to the core installer (initrd.gz)

The safest and most reliable way for a network installation is appending your preseed.cfg directly to the root of the installer's RAM disk (initrd.gz):
```bash
# Uncompress, append the preseed file via cpio, and recompress
chmod +w isofiles/install.amd/initrd.gz
gunzip isofiles/install.amd/initrd.gz
echo preseed.cfg | cpio -H newc -o -A -F isofiles/install.amd/initrd
gzip -9 isofiles/install.amd/initrd
```

4. Regenerate the MD5 sums

The installer checks file integrity upon booting, so you must update the checksum catalog:
```bash
cd isofiles
chmod +w md5sum.txt
find . -type f -not -name "md5sum.txt" -not -path "./isolinux/*" | xorriso -as mkisofs -r . > ../md5sum.txt
mv ../md5sum.txt md5sum.txt
chmod -w md5sum.txt
cd ..
```

5. Pack the new hybrid ISO

Use xorriso to rebuild a bootable hybrid ISO that works flawlessly for both legacy BIOS/UEFI systems and USB flashing (dd):
```bash
xorriso -as mkisofs \
  -r -V "Debian-Custom-Netinst" \
  -o custom-debian-netinst.iso \
  -J -joliet-long -cache-inodes \
  -isohybrid-mbr /usr/lib/ISOLINUX/isohdpfx.bin \
  -b isolinux/isolinux.bin \
  -c isolinux/boot.cat \
  -boot-load-size 4 -boot-info-table -no-emul-boot \
  -eltorito-alt-boot \
  -e boot/grub/efi.img \
  -no-emul-boot -isohybrid-gpt-basdat \
  isofiles
```

Step 3: Flash and Deploy

Flash your newly generated custom-debian-netinst.iso to a USB drive using dd or BalenaEtcher. When you boot up the machine, the installer will quietly read your baked-in preseed.cfg and route all repository requests to your localized network mirror completely automatically.

To turn your customized ISO into a completely hands-off, automated installer, you can expand your preseed.cfg file.
Below is a comprehensive, production-ready preseed configuration that automates everything from localization and account creation to disk partitioning and software selection.

## Fully Automated preseed.cfg

Replace your previous preseed.cfg file with the following content. Make sure to update the mirror parameters, root/user passwords, and time zone to match your network.
```text
### 1. Localization (Language, Country, Keyboard)
d-i debian-installer/locale string en_US
d-i keyboard-configuration/xkb-keymap select us

### 2. Network Configuration
# Automatically pick the first active network interface via DHCP
d-i netcfg/get_hostname string debian-node
d-i netcfg/get_domain string internal.local
d-i netcfg/choose_interface select auto

### 3. Local Mirror Settings (Hardcoded)
d-i mirror/country string manual
d-i mirror/http/hostname string 192.168.1.50
d-i mirror/http/directory string /debian
d-i mirror/http/proxy string

### 4. Account Setup (Passwords are unencrypted for simplicity; swap for hashes in production)
# Root password
d-i passwd/root-login boolean true
d-i passwd/root-password password SuperSecretRootPassword
d-i passwd/root-password-again password SuperSecretRootPassword

# Standard User Account
d-i passwd/user-fullname string Debian Administrator
d-i passwd/username string debadmin
d-i passwd/user-password password SuperSecretUserPassword
d-i passwd/user-password-again password SuperSecretUserPassword

### 5. Clock and Time Zone
d-i clock-setup/utc boolean true
d-i time/zone string America/Chicago
d-i clock-setup/ntp boolean true

### 6. Disk Partitioning (WARNING: This will wipe the target drive without prompting!)
d-i partman-auto/method string regular
d-i partman-auto/choose_recipe select atomic
d-i partman-partitioning/confirm_write_new_label boolean true
d-i partman/choose_partition select finish
d-i partman/confirm boolean true
d-i partman/confirm_nochanges boolean true

### 7. Package Manager and Security Updates
# Turn off the secondary security mirror lookup so it pulls solely from your local mirror
d-i apt-setup/services-select multiselect 
d-i apt-setup/non-free-firmware boolean true
d-i apt-setup/non-free boolean true
d-i apt-setup/contrib boolean true
d-i popularity-contest/participate boolean false

### 8. Software Selection
# Select your environment (e.g., standard system tools and SSH server only)
tasksel tasksel/first multiselect standard, ssh-server

### 9. Boot Loader Installation
# Install GRUB automatically to the main MBR block
d-i grub-installer/only_debian boolean true
d-i grub-installer/bootdev string default

### 10. Finish Installation and Reboot
# Eject the installation media and reboot when finished
d-i finish-install/reboot_in_progress note
```

## Crucial Change: Update Your Boot Menu For True Automation

Even with a perfect preseed.cfg baked into the initrd.gz, the Debian boot menu will still halt and wait for you to press Enter on "Graphical Install" or "Install". To bypass this and make it genuinely hands-off, you must alter the default boot loader configurations inside your isofiles directory before you package the ISO back up with xorriso.

For Legacy BIOS Booting (isofiles/isolinux/isolinux.cfg or txt.cfg)

Edit the file to drop the menu timeout to [1](https://www.google.com/goto?url=CAESeQHrOzAVeMsBtDkY7tTA05d6CBGTwfo4vdE_xn4IbK2DKx601VV2RcQnBwiHsPTiSjd2SbLASFkERqFzXPdSLzZNdBIQ5B7Krh39qwIDSie9vUedBktTecp-Yzi3EghdC7VDP0grsu5ioxAUs7MxjJnzwlJ_njoag-c) (one-tenth of a second) and force it to default to the standard automated text installer:
```text
timeout 1
default install
Use code with caution.

For UEFI Booting (isofiles/boot/grub/grub.cfg)

Open the file, set the timeout to 0 or 1, and move the set default="..." option to target the automated installation entry:
text
set timeout=1
set default="0"
```
Once those configuration paths are modified, proceed back to Step 2 (Sub-steps 4 & 5) of the remastering instructions to generate your MD5 check-sums and run xorriso. When you boot a bare-metal machine or VM from the resulting ISO, it will start up, format the drive, download everything from your LAN mirror, and reboot into a login screen without a single keystroke required.
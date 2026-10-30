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
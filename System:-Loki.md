# Lenovo ThinkCenter M920q
* [User Guide](https://github.com/user-attachments/files/34601261/m920q_ughmm_en.pdf)

```
neowofetch 
       _,met$$$$$gg.             root@Loki 
    ,g$$$$$$$$$$$$$$$P.          --------- 
  ,g$$P"        """Y$$.".        OS: Debian GNU/Linux 13.7 (trixie) x86_64 
 ,$$P'              `$$$.        Host: 10RRS1GC17 ThinkCentre M920q 
',$$P       ,ggs.     `$$b:      Kernel: 6.12.111+deb13-amd64 
`d$$'     ,$P"'   .    $$$       Uptime: 13 mins 
 $$P      d$'     ,    $$P       Packages: 581 (dpkg) 
 $$:      $$.   -    ,d$$'       Shell: bash 5.2.37 
 $$;      Y$b._   _,d$P'         Resolution: 2560x1080 
 Y$$.    `.`"Y$$$$P"'            Terminal: /dev/pts/1 
 `$$b      "-.__                 CPU: Intel i5-8500T (6) @ 3.5GHz 
  `Y$$                           GPU: Intel CoffeeLake-S GT2 [UHD Graphics 630] 
   `Y$$.                         Memory: 0.45 GiB / 7.60 GiB (5%) 
     `$$b.                       Network: 100 Mbps 
       `Y$$b.                    BIOS: LENOVO 1.69 (07/11/2019) 
          `"Y$b._
              `"""                                       
```

Enter BIOS by repeatedly pressing \[F1\] during Lenovo logo display.

### ip link show
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether e8:6a:64:bc:13:43 brd ff:ff:ff:ff:ff:ff
    altname enp0s31f6
    altname enxe86a64bc1343
```

# Packages
```
apt install avahi-daemon libnss-mdns neowofetch lynx git git-lfs sqlite3
```

# Suspect power management
Due to multiple unexpected loss of connectivity, suspect power management of dropping to unescapable sleep.  Try
```
# systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```
Set GRUB kernel options
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_idle.max_cstate=1 processor.max_cstate=1 pcie_aspm=off"
```
Disabled Devices / PCI Express Configuration / ASPM Support.

# Forgejo
Working from [Installation from binary](https://forgejo.org/docs/latest/admin/installation/binary/)
```
wget https://code.forgejo.org/forgejo/forgejo/releases/download/v17.0.1/forgejo-17.0.1-linux-amd64
chmod 755 forgejo-17.0.1-linux-amd64 
mv forgejo-17.0.1-linux-amd64  /usr/local/bin/forgejo
adduser --system --shell /bin/bash --gecos 'Git Version Control' \
  --group --disabled-password --home /home/git git
mkdir /var/lib/forgejo
chown git:git /var/lib/forgejo && chmod 750 /var/lib/forgejo
mkdir /etc/forgejo
chown root:git /etc/forgejo && chmod 770 /etc/forgejo
wget -O /etc/systemd/system/forgejo.service https://codeberg.org/forgejo/forgejo/raw/branch/forgejo/contrib/systemd/forgejo.service
systemctl daemon-reload
systemctl enable forgejo.service
systemctl start forgejo.service
```
At [Web UI](http://loki.local:3000/) set database as SQLite3 and bofh as administrator.

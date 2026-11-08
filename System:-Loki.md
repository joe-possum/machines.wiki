Lenovo ThinkCenter M920q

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
apt install avahi-daemon libnss-mdns
```

# Suspect power management
Due to multiple unexpected loss of connectivity, suspect power management of dropping to unescapable sleep.  Try
```
# systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

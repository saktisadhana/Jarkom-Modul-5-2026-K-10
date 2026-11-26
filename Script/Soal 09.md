### Soal 9

##### `Shigeru` : diagnosis

```bash
sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter
ip -br addr
ip route
ip rule
iptables -S
iptables -t nat -S
iptables -t mangle -S
```

##### `Shigeru` : perbaikan

```bash
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
iptables -t nat -F
iptables -t mangle -F
sysctl -w net.ipv4.conf.all.rp_filter=0
ip link set eth0 up
ip link set eth1 up
ip link set eth2 up
sh /root/shigeru.sh
```

##### `Lilith` : uji

```bash
ping -c 3 192.216.4.83
```

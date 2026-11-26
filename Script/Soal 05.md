### Soal 5

##### `Gendou` : gendo.sh lengkap

```bash
cat > /root/gendo.sh <<'EOF'
#!/bin/sh
INTERNAL=192.216.0.0/16
sysctl -w net.ipv4.ip_forward=1
ip route replace 192.216.0.0/23 via 192.216.4.118
ip route replace 192.216.3.0/25 via 192.216.4.118
ip route replace 192.216.4.0/27 via 192.216.4.118
ip route replace 192.216.4.32/28 via 192.216.4.118
ip route replace 192.216.4.108/30 via 192.216.4.118
ip route replace 192.216.4.132/30 via 192.216.4.118
ip route replace 192.216.4.136/30 via 192.216.4.118
ip route replace 192.216.2.0/24 via 192.216.4.114
ip route replace 192.216.3.224/27 via 192.216.4.114
ip route replace 192.216.4.128/30 via 192.216.4.114
ip route replace 192.216.3.128/26 via 192.216.4.166
ip route replace 192.216.4.48/29 via 192.216.4.166
ip route replace 192.216.4.96/30 via 192.216.4.166
ip route replace 192.216.4.120/30 via 192.216.4.166
ip route replace 192.216.4.140/30 via 192.216.4.166
ip route replace 192.216.4.100/30 via 192.216.4.170
ip route replace 192.216.4.64/29 via 192.216.4.150
ip route replace 192.216.4.80/28 via 192.216.4.158
ip route replace 192.216.4.160/30 via 192.216.4.158
ip route replace 192.216.3.192/27 via 192.216.4.146
ip route replace 192.216.4.56/29 via 192.216.4.146
ip route replace 192.216.4.72/29 via 192.216.4.146
ip route replace 192.216.4.124/30 via 192.216.4.146
ip route replace 192.216.4.152/30 via 192.216.4.146
iptables -t nat -F
iptables -t nat -A POSTROUTING -s $INTERNAL -o eth0 -j MASQUERADE
iptables -t mangle -F
iptables -F
iptables -X
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
iptables -A INPUT ! -i eth0 -s $INTERNAL -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD ! -i eth0 -s $INTERNAL -o eth0 -j ACCEPT
iptables -A FORWARD ! -i eth0 ! -o eth0 -j ACCEPT
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
EOF
chmod +x /root/gendo.sh
sh /root/gendo.sh
```

##### `Gendou` : bukti rule

```bash
iptables -S
```

##### `Armisael` : uji internet

```bash
ping -c 3 8.8.8.8
```

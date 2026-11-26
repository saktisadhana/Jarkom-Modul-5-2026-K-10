### Soal 18

##### `Shigeru` : firewall zona

```bash
cat > /root/shigeru.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.157
ip route replace 192.216.4.88/29 via 192.216.4.162
TERMINAL=192.216.4.56/29
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth0 -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i eth0 -j DROP
EOF
chmod +x /root/shigeru.sh
sh /root/shigeru.sh
ip route
```

##### `Magi-Casper` dan `Lilith` : ping ke Zeruel

```bash
ping -c 3 -W 2 192.216.4.82
```

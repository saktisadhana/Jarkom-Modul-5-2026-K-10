### Soal 19

##### `Shigeru` : blokir Armisael

```bash
cat > /root/shigeru.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.157
ip route replace 192.216.4.88/29 via 192.216.4.162
TERMINAL=192.216.4.56/29
ARMISAEL=192.216.4.83
iptables -F INPUT
iptables -F OUTPUT
iptables -F FORWARD
iptables -A INPUT -s $ARMISAEL -j DROP
iptables -A OUTPUT -d $ARMISAEL -j DROP
iptables -A FORWARD -s $ARMISAEL -j DROP
iptables -A FORWARD -d $ARMISAEL -j DROP
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth0 -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i eth0 -j DROP
EOF
chmod +x /root/shigeru.sh
sh /root/shigeru.sh
ip route
```

##### `Zeruel` : blokir Armisael

```bash
cat > /root/zeruel.sh <<'EOF'
#!/bin/sh
ARMISAEL=192.216.4.83
command -v iptables > /dev/null || { printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf; { apk update && apk add iptables; } || { apt-get update && apt-get install -y iptables; }; }
iptables -D INPUT -s $ARMISAEL -j DROP 2> /dev/null
iptables -D OUTPUT -d $ARMISAEL -j DROP 2> /dev/null
iptables -A INPUT -s $ARMISAEL -j DROP
iptables -A OUTPUT -d $ARMISAEL -j DROP
EOF
chmod +x /root/zeruel.sh
sh /root/zeruel.sh
iptables -S
```

##### `Armisael`, `Zeruel`, `Lilith` : listener 9000

```bash
pkill -f 'nc -l -p 9000' 2> /dev/null
( while true; do nc -l -p 9000 >> /root/nc-9000.log 2>&1; sleep 1; done ) > /dev/null 2>&1 &
```

##### `Armisael` : semua harus gagal

```bash
ping -c 2 -W 2 8.8.8.8
echo tes | nc -w 3 8.8.8.8 53; echo "seele: exit=$?"
ping -c 2 -W 2 192.216.4.82
echo tes | nc -w 3 192.216.4.82 9000; echo "zeruel: exit=$?"
ping -c 2 -W 2 192.216.4.74
echo tes | nc -w 3 192.216.4.74 9000; echo "lilith: exit=$?"
```

##### `Zeruel` : semua harus berhasil

```bash
ping -c 2 8.8.8.8
echo tes | nc -w 3 8.8.8.8 53; echo "seele: exit=$?"
ping -c 2 192.216.4.74
echo tes | nc -w 3 192.216.4.74 9000; echo "lilith: exit=$?"
```

### Soal 17

##### `Fuyutsuki` : DNAT

```bash
cat > /root/fuyutsuki.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.145
ip route replace 192.216.3.192/27 via 192.216.4.126
ip route replace 192.216.4.72/29 via 192.216.4.154
CASPER=192.216.4.58
ZERUEL=192.216.4.82
PENPEN=192.216.3.195
iptables -t nat -F PREROUTING
iptables -t nat -A PREROUTING -s $CASPER -d $ZERUEL -p tcp -j DNAT --to-destination $PENPEN
EOF
chmod +x /root/fuyutsuki.sh
sh /root/fuyutsuki.sh
ip route
```

##### `Pen-Pen` dan `Zeruel` : listener 9000

```bash
nc -l -p 9000
```

##### `Magi-Casper` : kirim pesan ke Zeruel

```bash
echo "Pesan rahasia dari Casper" | nc.traditional -q 1 192.216.4.82 9000
```

##### `Fuyutsuki` : tabel conntrack

```bash
command -v conntrack > /dev/null || { apt-get update && apt-get install -y conntrack; }
conntrack -L -p tcp --dport 9000
```

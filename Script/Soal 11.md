### Soal 11

##### `Magi-Casper` : tolak ping masuk

```bash
cat > /root/magi-casper.sh <<'EOF'
#!/bin/bash
printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf
command -v nc.traditional > /dev/null || { apt-get update && apt-get install -y iptables netcat-traditional; }
command -v nc.traditional > /dev/null || { echo "GAGAL: netcat-traditional belum terpasang, cek ping 8.8.8.8 dan DNS"; exit 1; }
listen() {
    port=$1
    pidfile=/root/nc-$port.pid
    [ -f "$pidfile" ] && kill "$(cat "$pidfile")" 2> /dev/null
    pkill -f "nc.traditional -l -p $port" 2> /dev/null
    ( while true; do nc.traditional -l -p "$port" >> "/root/nc-$port.log" 2>&1; done ) > /dev/null 2>&1 &
    echo $! > "$pidfile"
}
listen 5000
iptables -F INPUT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
EOF
chmod +x /root/magi-casper.sh
bash /root/magi-casper.sh
```

##### `Magi-Balthasar` dan `Lilith` : ping ke Casper

```bash
ping -c 3 -W 2 192.216.4.58
```

##### `Magi-Casper` : ping ke Balthasar dan Lilith

```bash
ping -c 3 192.216.4.59
ping -c 3 192.216.4.74
```

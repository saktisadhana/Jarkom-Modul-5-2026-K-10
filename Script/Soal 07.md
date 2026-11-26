### Soal 7

##### `Magi-Casper` : listener 5000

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
EOF
chmod +x /root/magi-casper.sh
bash /root/magi-casper.sh
```

##### `Magi-Balthasar` : listener 5000 dan 5001

```bash
cat > /root/magi-balthasar.sh <<'EOF'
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
listen 5001
EOF
chmod +x /root/magi-balthasar.sh
bash /root/magi-balthasar.sh
```

##### `Magi-Melchior` : listener 5000

```bash
cat > /root/magi-melchior.sh <<'EOF'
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
EOF
chmod +x /root/magi-melchior.sh
bash /root/magi-melchior.sh
```

##### `Lilith` : kirim pesan

```bash
echo "Halo Casper dari Lilith" | nc -w 2 192.216.4.58 5000
echo "Halo Balthasar 5000 dari Lilith" | nc -w 2 192.216.4.59 5000
echo "Halo Balthasar 5001 dari Lilith" | nc -w 2 192.216.4.59 5001
echo "Halo Melchior dari Lilith" | nc -w 2 192.216.4.60 5000
```

##### Ketiga MAGI : tampilkan pesan

```bash
tail -n 5 /root/nc-*.log
```

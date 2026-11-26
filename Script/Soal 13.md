### Soal 13

##### `Magi-Balthasar` : pembatasan port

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
ALLOW="192.216.4.58 192.216.4.66 192.216.4.67 192.216.4.68 192.216.3.130"
iptables -F INPUT
for src in $ALLOW; do
    iptables -A INPUT -s "$src" -p tcp -m multiport --dports 5000,5001 -j ACCEPT
done
iptables -A INPUT -p tcp -m multiport --dports 5000,5001 -j REJECT --reject-with tcp-reset
EOF
chmod +x /root/magi-balthasar.sh
bash /root/magi-balthasar.sh
```

##### `Unit-01` : harus berhasil

```bash
echo "Unit-01 ke 5000" | nc -w 2 192.216.4.59 5000; echo "exit=$?"
echo "Unit-01 ke 5001" | nc -w 2 192.216.4.59 5001; echo "exit=$?"
```

##### `Lilith` dan `Magi-Melchior` : harus ditolak seketika

```bash
for p in 5000 5001; do s=$(date +%s); echo tes | nc -w 5 192.216.4.59 $p; echo "port $p: exit=$? durasi=$(( $(date +%s) - s ))s"; done
```

##### `Magi-Balthasar` : ping internet

```bash
ping -c 3 8.8.8.8
```

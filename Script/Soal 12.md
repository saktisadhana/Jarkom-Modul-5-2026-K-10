### Soal 12

##### `Magi-Casper` : jalankan break_fw.sh

```bash
sh /root/break_fw.sh
```

##### `Magi-Casper` : gejala

```bash
ping -c 2 -W 2 8.8.8.8
apt-get update
```

##### `Unit-00` : gejala

```bash
s=$(date +%s); echo "tes sebelum perbaikan" | nc -w 3 192.216.4.58 5000; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
```

##### `Magi-Casper` : diagnosis

```bash
iptables -S
iptables -L -v -n
iptables -t nat -S
```

##### `Magi-Casper` : perbaikan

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
iptables -t nat -F
iptables -t mangle -F
iptables -F
iptables -X
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
iptables -A INPUT -p tcp --dport 5000 -j ACCEPT
iptables -P OUTPUT ACCEPT
iptables -P FORWARD DROP
iptables -P INPUT DROP
EOF
chmod +x /root/magi-casper.sh
bash /root/magi-casper.sh
```

##### `Unit-00` : uji TCP 5000

```bash
echo "Halo Casper dari Unit-00" | nc -w 2 192.216.4.58 5000; echo "exit=$?"
```

##### `Magi-Casper` : uji apt dan pesan masuk

```bash
apt-get update
tail -n 3 /root/nc-5000.log
```

##### `Magi-Balthasar` : ping masuk tetap ditolak

```bash
ping -c 2 -W 2 192.216.4.58
```

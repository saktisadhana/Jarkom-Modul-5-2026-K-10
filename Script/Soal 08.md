### Soal 8

##### `Pen-Pen` : layanan port 80

```bash
cat > /root/pen-pen.sh <<'EOF'
#!/bin/bash
printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf
command -v nc.traditional > /dev/null || { apt-get update && apt-get install -y iptables netcat-traditional; }
command -v nc.traditional > /dev/null || { echo "GAGAL: netcat-traditional belum terpasang, cek ping 8.8.8.8 dan DNS"; exit 1; }
serve() {
    port=$1
    msg=$2
    pidfile=/root/nc-$port.pid
    [ -f "$pidfile" ] && kill "$(cat "$pidfile")" 2> /dev/null
    pkill -f "nc.traditional -l -p $port" 2> /dev/null
    ( while true; do printf '%s\n' "$msg" | nc.traditional -l -p "$port" -q 1; done ) > /dev/null 2>&1 &
    echo $! > "$pidfile"
}
serve 80 "Welcome to $(hostname)"
EOF
chmod +x /root/pen-pen.sh
bash /root/pen-pen.sh
```

##### `Tokyo3-Core` : layanan port 80 dan 8080

```bash
cat > /root/tokyo3-core.sh <<'EOF'
#!/bin/bash
printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf
command -v nc.traditional > /dev/null || { apt-get update && apt-get install -y iptables netcat-traditional; }
command -v nc.traditional > /dev/null || { echo "GAGAL: netcat-traditional belum terpasang, cek ping 8.8.8.8 dan DNS"; exit 1; }
serve() {
    port=$1
    msg=$2
    pidfile=/root/nc-$port.pid
    [ -f "$pidfile" ] && kill "$(cat "$pidfile")" 2> /dev/null
    pkill -f "nc.traditional -l -p $port" 2> /dev/null
    ( while true; do printf '%s\n' "$msg" | nc.traditional -l -p "$port" -q 1; done ) > /dev/null 2>&1 &
    echo $! > "$pidfile"
}
serve 80 "Welcome to $(hostname)"
serve 8080 "syifa imutz"
EOF
chmod +x /root/tokyo3-core.sh
bash /root/tokyo3-core.sh
```

##### `Lilith` : uji layanan

```bash
nc -w 3 192.216.3.195 80
nc -w 3 192.216.4.106 80
nc -w 3 192.216.4.106 8080
s=$(date +%s); nc -w 5 192.216.4.106 22 < /dev/null; echo "port 22: exit=$? durasi=$(( $(date +%s) - s ))s"
```

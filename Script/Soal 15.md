### Soal 15

##### `Tokyo3-Core` : batas ping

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
iptables -F INPUT
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
EOF
chmod +x /root/tokyo3-core.sh
bash /root/tokyo3-core.sh
```

##### `Lilith` : ping rapat dan ping biasa

```bash
ping -i 0.1 -c 50 192.216.4.106
ping -i 3 -c 5 192.216.4.106
```

##### `Tokyo3-Core` : counter rule

```bash
iptables -L INPUT -v -n --line-numbers
```

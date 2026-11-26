### Soal 16

##### `Tokyo3-Core` : catat dan tolak scan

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
DUMMY=192.216.4.51
iptables -F INPUT
iptables -A INPUT -s $DUMMY -p tcp --syn -m multiport --dports 22,23,3306 -j LOG --log-prefix "SCAN-NERV: "
iptables -A INPUT -s $DUMMY -p tcp -m multiport --dports 22,23,3306 -j REJECT --reject-with tcp-reset
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 5 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
EOF
chmod +x /root/tokyo3-core.sh
bash /root/tokyo3-core.sh
```

##### `Dummy-Plug` : uji port

```bash
for p in 22 23 3306 80 8080; do s=$(date +%s); nc -w 5 192.216.4.106 $p < /dev/null; echo "port $p: exit=$? durasi=$(( $(date +%s) - s ))s"; done
```

##### `Tokyo3-Core` : counter pencatatan

```bash
iptables -L INPUT -v -n --line-numbers
```

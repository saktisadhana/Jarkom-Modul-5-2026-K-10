### Soal 14

##### `Pen-Pen` : jadwal

```bash
cat > /root/pen-pen.sh <<'EOF'
#!/bin/bash
# Jadwal dalam WIB. iptables membaca UTC, jadi script mengurangi 7 jam.
PILOT_START="08:00"
PILOT_STOP="16:00"
PILOT_DAYS="Mon,Tue,Wed,Thu,Fri"
STAF_START="17:00"
STAF_STOP="23:00"
PILOT="192.216.4.66 192.216.4.67 192.216.4.68 192.216.3.130"
STAF="192.216.4.74 192.216.4.75"
DUMMY="192.216.4.50 192.216.4.51 192.216.4.102"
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
# ponytail: hari tidak ikut digeser; cukup selama jam WIB - 7 tidak melewati tengah malam
utc() { h=${1%%:*}; m=${1#*:}; printf '%02d:%s' $(( (10#$h + 17) % 24 )) "$m"; }
iptables -N JADWAL 2> /dev/null || iptables -F JADWAL
iptables -F INPUT
iptables -A INPUT -p icmp --icmp-type echo-request -j JADWAL
iptables -A INPUT -p tcp --dport 80 -j JADWAL
for src in $DUMMY; do
    iptables -A JADWAL -s "$src" -j REJECT
done
for src in $PILOT; do
    iptables -A JADWAL -s "$src" -m time --timestart "$(utc $PILOT_START)" --timestop "$(utc $PILOT_STOP)" --weekdays "$PILOT_DAYS" -j ACCEPT
    iptables -A JADWAL -s "$src" -j REJECT
done
for src in $STAF; do
    iptables -A JADWAL -s "$src" -m time --timestart "$(utc $STAF_START)" --timestop "$(utc $STAF_STOP)" -j ACCEPT
    iptables -A JADWAL -s "$src" -j REJECT
done
EOF
chmod +x /root/pen-pen.sh
bash /root/pen-pen.sh
```

##### `Pen-Pen` : cek jam sekarang

```bash
date -u
TZ=Asia/Jakarta date
```

##### `Unit-01`, `Lilith`, dan `Spy` : uji di kedua kondisi

```bash
ping -c 2 -W 2 192.216.3.195
nc -w 3 192.216.3.195 80; echo "exit=$?"
```

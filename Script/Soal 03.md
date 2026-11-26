### Soal 3

##### `Gendou` : routing statis

```bash
cat > /root/gendo.sh <<'EOF'
#!/bin/sh
INTERNAL=192.216.0.0/16
sysctl -w net.ipv4.ip_forward=1
ip route replace 192.216.0.0/23 via 192.216.4.118
ip route replace 192.216.3.0/25 via 192.216.4.118
ip route replace 192.216.4.0/27 via 192.216.4.118
ip route replace 192.216.4.32/28 via 192.216.4.118
ip route replace 192.216.4.108/30 via 192.216.4.118
ip route replace 192.216.4.132/30 via 192.216.4.118
ip route replace 192.216.4.136/30 via 192.216.4.118
ip route replace 192.216.2.0/24 via 192.216.4.114
ip route replace 192.216.3.224/27 via 192.216.4.114
ip route replace 192.216.4.128/30 via 192.216.4.114
ip route replace 192.216.3.128/26 via 192.216.4.166
ip route replace 192.216.4.48/29 via 192.216.4.166
ip route replace 192.216.4.96/30 via 192.216.4.166
ip route replace 192.216.4.120/30 via 192.216.4.166
ip route replace 192.216.4.140/30 via 192.216.4.166
ip route replace 192.216.4.100/30 via 192.216.4.170
ip route replace 192.216.4.64/29 via 192.216.4.150
ip route replace 192.216.4.80/28 via 192.216.4.158
ip route replace 192.216.4.160/30 via 192.216.4.158
ip route replace 192.216.3.192/27 via 192.216.4.146
ip route replace 192.216.4.56/29 via 192.216.4.146
ip route replace 192.216.4.72/29 via 192.216.4.146
ip route replace 192.216.4.124/30 via 192.216.4.146
ip route replace 192.216.4.152/30 via 192.216.4.146
EOF
chmod +x /root/gendo.sh
sh /root/gendo.sh
```

##### `Yui` : routing statis

```bash
cat > /root/yui.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.117
ip route replace 192.216.0.0/23 via 192.216.4.110
ip route replace 192.216.4.0/27 via 192.216.4.134
ip route replace 192.216.4.32/28 via 192.216.4.138
EOF
chmod +x /root/yui.sh
sh /root/yui.sh
ip route
```

##### `Rei` : routing statis

```bash
cat > /root/rei.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.109
EOF
chmod +x /root/rei.sh
sh /root/rei.sh
ip route
```

##### `Shinji` : routing statis

```bash
cat > /root/shinji.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.133
EOF
chmod +x /root/shinji.sh
sh /root/shinji.sh
ip route
```

##### `Mari` : routing statis

```bash
cat > /root/mari.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.137
EOF
chmod +x /root/mari.sh
sh /root/mari.sh
ip route
```

##### `Hikari` : routing statis

```bash
cat > /root/hikari.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.113
ip route replace 192.216.3.224/27 via 192.216.4.130
EOF
chmod +x /root/hikari.sh
sh /root/hikari.sh
ip route
```

##### `Kaworu` : routing statis

```bash
cat > /root/kaworu.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.129
EOF
chmod +x /root/kaworu.sh
sh /root/kaworu.sh
ip route
```

##### `Asuka` : routing statis

```bash
cat > /root/asuka.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.165
ip route replace 192.216.3.128/26 via 192.216.4.122
ip route replace 192.216.4.48/29 via 192.216.4.142
EOF
chmod +x /root/asuka.sh
sh /root/asuka.sh
ip route
```

##### `Kensuke` : routing statis

```bash
cat > /root/kensuke.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.121
EOF
chmod +x /root/kensuke.sh
sh /root/kensuke.sh
ip route
```

##### `Ritsuko` : routing statis

```bash
cat > /root/ritsuko.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.141
EOF
chmod +x /root/ritsuko.sh
sh /root/ritsuko.sh
ip route
```

##### `Kaji` : routing statis

```bash
cat > /root/kaji.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.169
EOF
chmod +x /root/kaji.sh
sh /root/kaji.sh
ip route
```

##### `Misato` : routing statis

```bash
cat > /root/misato.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.149
EOF
chmod +x /root/misato.sh
sh /root/misato.sh
ip route
```

##### `Shigeru` : routing statis

```bash
cat > /root/shigeru.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.157
ip route replace 192.216.4.88/29 via 192.216.4.162
EOF
chmod +x /root/shigeru.sh
sh /root/shigeru.sh
ip route
```

##### `Makoto` : routing statis

```bash
cat > /root/makoto.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.161
EOF
chmod +x /root/makoto.sh
sh /root/makoto.sh
ip route
```

##### `Fuyutsuki` : routing statis

```bash
cat > /root/fuyutsuki.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.145
ip route replace 192.216.3.192/27 via 192.216.4.126
ip route replace 192.216.4.72/29 via 192.216.4.154
EOF
chmod +x /root/fuyutsuki.sh
sh /root/fuyutsuki.sh
ip route
```

##### `Maya` : routing statis

```bash
cat > /root/maya.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.125
EOF
chmod +x /root/maya.sh
sh /root/maya.sh
ip route
```

##### `Toji` : routing statis

```bash
cat > /root/toji.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.153
EOF
chmod +x /root/toji.sh
sh /root/toji.sh
ip route
```

##### `Armisael` : IP sementara

```bash
ip addr add 192.216.4.83/29 dev eth0
ip link set eth0 up
ip route add default via 192.216.4.81
```

##### `Lilith` : IP sementara

```bash
ip addr add 192.216.4.74/29 dev eth0
ip link set eth0 up
ip route add default via 192.216.4.73
```

##### `Sachiel` : IP sementara

```bash
ip addr add 192.216.3.130/26 dev eth0
ip link set eth0 up
ip route add default via 192.216.3.129
```

##### `Comm-Net` : IP sementara

```bash
ip addr add 192.216.2.2/24 dev eth0
ip link set eth0 up
ip route add default via 192.216.2.1
```

##### `Armisael` : uji koneksi

```bash
ping -c 3 192.216.4.74
ping -c 3 192.216.3.130
ping -c 3 192.216.2.2
```

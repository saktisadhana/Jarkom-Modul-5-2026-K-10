### Soal 10

##### `Misato` dan `Gendou` : diagnosis

```bash
iptables -t nat -S
iptables -S
iptables -t mangle -S
ip route
```

##### `Misato` : perbaikan

```bash
iptables -t nat -F
iptables -t mangle -F
iptables -F
iptables -P FORWARD ACCEPT
sh /root/misato.sh
```

##### `Gendou` : perbaikan

```bash
sh /root/gendo.sh
iptables -t nat -L POSTROUTING -v -n
```

##### `Unit-01` : uji

```bash
ping -c 3 8.8.8.8
```

### Soal 20

##### `Asuka` : hancurkan dan pulihkan dua kali

```bash
NAMA=asuka
iptables-save > /root/$NAMA.rules
echo "awal    : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X
grep '^ip route replace' /root/$NAMA.sh | sed 's/ replace / del /' | sh
echo "hancur  : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-1 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-2 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
```

##### `Fuyutsuki` : hancurkan dan pulihkan dua kali

```bash
NAMA=fuyutsuki
iptables-save > /root/$NAMA.rules
echo "awal    : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X
grep '^ip route replace' /root/$NAMA.sh | sed 's/ replace / del /' | sh
echo "hancur  : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-1 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-2 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
```

##### `Shigeru` : hancurkan dan pulihkan dua kali

```bash
NAMA=shigeru
iptables-save > /root/$NAMA.rules
echo "awal    : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
iptables -X
iptables -t nat -F
iptables -t nat -X
grep '^ip route replace' /root/$NAMA.sh | sed 's/ replace / del /' | sh
echo "hancur  : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-1 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
iptables-restore < /root/$NAMA.rules
sh /root/$NAMA.sh > /dev/null
echo "pulih-2 : filter=$(iptables -S | wc -l) nat=$(iptables -t nat -S | wc -l)"
ip route
```

##### Ketiga node : uji berfungsi lagi

```bash
ping -c 2 8.8.8.8
ping -c 2 192.216.4.74
```

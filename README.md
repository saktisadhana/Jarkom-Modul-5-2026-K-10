## Identitas Praktikan

| Nama                     | NRP        | Kelas |
| ------------------------ | ---------- | ----- |
| Putu Putra Sakti Sadhana | 5027251101 | B     |
| Danish Faeyza Rusmawan   | 5027251028 | B     |
## Reporting
### Soal 1
#### Brief Overview

Membagi prefix `192.216.0.0/16` dengan VLSM untuk 17 LAN dan 16 link antar-router, dari kebutuhan terbesar, memakai prefix terkecil yang muat.

#### Step by Step

##### Perhitungan satu subnet

Contoh perhitungan untuk `Switch-Quarters`:

	Quarters = 500 host + 1 gateway = 501 IP

Berfungsi untuk menentukan jumlah IP yang harus muat. Prefix `/24` hanya punya 2^8 - 2 = 254 IP usable, tidak cukup. Prefix `/23` punya 2^9 - 2 = 510 IP usable, cukup, jadi dipakai `/23`. Subnet ini adalah yang terbesar sehingga dialokasikan pertama, mulai dari `192.216.0.0`:

	Network   : 192.216.0.0/23
	Gateway   : 192.216.0.1   (IP usable pertama)
	Broadcast : 192.216.1.255
	Sisa      : 510 - 501 = 9 IP

Subnet berikutnya dimulai tepat setelah broadcast subnet sebelumnya. Subnet dengan ukuran sama diurutkan LAN dulu, lalu link, lalu urutan tabel.

##### Tabel VLSM

| Subnet           | Jenis | Need IP | Prefix | Network       | Gateway       | Broadcast     | Used IP | Sisa |
| ---------------- | ----- | ------- | ------ | ------------- | ------------- | ------------- | ------- | ---- |
| Switch-Quarters  | LAN   | 501     | /23    | 192.216.0.0   | 192.216.0.1   | 192.216.1.255 | 501     | 9    |
| Switch-Comm      | LAN   | 201     | /24    | 192.216.2.0   | 192.216.2.1   | 192.216.2.255 | 201     | 53   |
| Switch-Hangar    | LAN   | 101     | /25    | 192.216.3.0   | 192.216.3.1   | 192.216.3.127 | 101     | 25   |
| Switch-Bunker    | LAN   | 56      | /26    | 192.216.3.128 | 192.216.3.129 | 192.216.3.191 | 56      | 6    |
| Switch-Medic     | LAN   | 27      | /27    | 192.216.3.192 | 192.216.3.193 | 192.216.3.223 | 27      | 3    |
| Switch-Relay     | LAN   | 26      | /27    | 192.216.3.224 | 192.216.3.225 | 192.216.3.255 | 26      | 4    |
| Switch-Garden    | LAN   | 15      | /27    | 192.216.4.0   | 192.216.4.1   | 192.216.4.31  | 15      | 15   |
| Switch-Dock      | LAN   | 13      | /28    | 192.216.4.32  | 192.216.4.33  | 192.216.4.47  | 13      | 1    |
| Switch-Lab       | LAN   | 6       | /29    | 192.216.4.48  | 192.216.4.49  | 192.216.4.55  | 6       | 0    |
| Switch-Terminal  | LAN   | 4       | /29    | 192.216.4.56  | 192.216.4.57  | 192.216.4.63  | 4       | 2    |
| Switch-Cage      | LAN   | 4       | /29    | 192.216.4.64  | 192.216.4.65  | 192.216.4.71  | 4       | 2    |
| Switch-Dogma     | LAN   | 3       | /29    | 192.216.4.72  | 192.216.4.73  | 192.216.4.79  | 3       | 3    |
| Switch-Monolith  | LAN   | 3       | /29    | 192.216.4.80  | 192.216.4.81  | 192.216.4.87  | 3       | 3    |
| Switch-Radar     | LAN   | 5       | /29    | 192.216.4.88  | 192.216.4.89  | 192.216.4.95  | 5       | 1    |
| Switch-Archive   | LAN   | 2       | /30    | 192.216.4.96  | 192.216.4.97  | 192.216.4.99  | 2       | 0    |
| Switch-Intel     | LAN   | 2       | /30    | 192.216.4.100 | 192.216.4.101 | 192.216.4.103 | 2       | 0    |
| Switch-Cmd       | LAN   | 2       | /30    | 192.216.4.104 | 192.216.4.105 | 192.216.4.107 | 2       | 0    |
| Yui-Rei          | Link  | 2       | /30    | 192.216.4.108 | 192.216.4.109 | 192.216.4.111 | 2       | 0    |
| Gendou-Hikari    | Link  | 2       | /30    | 192.216.4.112 | 192.216.4.113 | 192.216.4.115 | 2       | 0    |
| Gendou-Yui       | Link  | 2       | /30    | 192.216.4.116 | 192.216.4.117 | 192.216.4.119 | 2       | 0    |
| Asuka-Kensuke    | Link  | 2       | /30    | 192.216.4.120 | 192.216.4.121 | 192.216.4.123 | 2       | 0    |
| Fuyutsuki-Maya   | Link  | 2       | /30    | 192.216.4.124 | 192.216.4.125 | 192.216.4.127 | 2       | 0    |
| Hikari-Kaworu    | Link  | 2       | /30    | 192.216.4.128 | 192.216.4.129 | 192.216.4.131 | 2       | 0    |
| Yui-Shinji       | Link  | 2       | /30    | 192.216.4.132 | 192.216.4.133 | 192.216.4.135 | 2       | 0    |
| Yui-Mari         | Link  | 2       | /30    | 192.216.4.136 | 192.216.4.137 | 192.216.4.139 | 2       | 0    |
| Asuka-Ritsuko    | Link  | 2       | /30    | 192.216.4.140 | 192.216.4.141 | 192.216.4.143 | 2       | 0    |
| Gendou-Fuyutsuki | Link  | 2       | /30    | 192.216.4.144 | 192.216.4.145 | 192.216.4.147 | 2       | 0    |
| Gendou-Misato    | Link  | 2       | /30    | 192.216.4.148 | 192.216.4.149 | 192.216.4.151 | 2       | 0    |
| Fuyutsuki-Toji   | Link  | 2       | /30    | 192.216.4.152 | 192.216.4.153 | 192.216.4.155 | 2       | 0    |
| Gendou-Shigeru   | Link  | 2       | /30    | 192.216.4.156 | 192.216.4.157 | 192.216.4.159 | 2       | 0    |
| Shigeru-Makoto   | Link  | 2       | /30    | 192.216.4.160 | 192.216.4.161 | 192.216.4.163 | 2       | 0    |
| Gendou-Asuka     | Link  | 2       | /30    | 192.216.4.164 | 192.216.4.165 | 192.216.4.167 | 2       | 0    |
| Gendou-Kaji      | Link  | 2       | /30    | 192.216.4.168 | 192.216.4.169 | 192.216.4.171 | 2       | 0    |

##### Pohon IP

Subnet yang dilalui jalur `Dummy-Plug` ke `Armisael` (`Switch-Lab`, `Asuka-Ritsuko`, `Gendou-Asuka`, `Gendou-Shigeru`, `Switch-Monolith`) digambar sebagai lingkaran merah.

```mermaid
graph TD
    n1["192.216.0.0/21"]
    n2["192.216.0.0/22"]
    n3["Switch-Quarters<br/>192.216.0.0/23"]
    n2 --> n3
    n4["192.216.2.0/23"]
    n5["Switch-Comm<br/>192.216.2.0/24"]
    n4 --> n5
    n6["192.216.3.0/24"]
    n7["Switch-Hangar<br/>192.216.3.0/25"]
    n6 --> n7
    n8["192.216.3.128/25"]
    n9["Switch-Bunker<br/>192.216.3.128/26"]
    n8 --> n9
    n10["192.216.3.192/26"]
    n11["Switch-Medic<br/>192.216.3.192/27"]
    n10 --> n11
    n12["Switch-Relay<br/>192.216.3.224/27"]
    n10 --> n12
    n8 --> n10
    n6 --> n8
    n4 --> n6
    n2 --> n4
    n1 --> n2
    n13["192.216.4.0/22"]
    n14["192.216.4.0/23"]
    n15["192.216.4.0/24"]
    n16["192.216.4.0/25"]
    n17["192.216.4.0/26"]
    n18["Switch-Garden<br/>192.216.4.0/27"]
    n17 --> n18
    n19["192.216.4.32/27"]
    n20["Switch-Dock<br/>192.216.4.32/28"]
    n19 --> n20
    n21["192.216.4.48/28"]
    n22(("Switch-Lab<br/>192.216.4.48/29"))
    class n22 jalur
    n21 --> n22
    n23["Switch-Terminal<br/>192.216.4.56/29"]
    n21 --> n23
    n19 --> n21
    n17 --> n19
    n16 --> n17
    n24["192.216.4.64/26"]
    n25["192.216.4.64/27"]
    n26["192.216.4.64/28"]
    n27["Switch-Cage<br/>192.216.4.64/29"]
    n26 --> n27
    n28["Switch-Dogma<br/>192.216.4.72/29"]
    n26 --> n28
    n25 --> n26
    n29["192.216.4.80/28"]
    n30(("Switch-Monolith<br/>192.216.4.80/29"))
    class n30 jalur
    n29 --> n30
    n31["Switch-Radar<br/>192.216.4.88/29"]
    n29 --> n31
    n25 --> n29
    n24 --> n25
    n32["192.216.4.96/27"]
    n33["192.216.4.96/28"]
    n34["192.216.4.96/29"]
    n35["Switch-Archive<br/>192.216.4.96/30"]
    n34 --> n35
    n36["Switch-Intel<br/>192.216.4.100/30"]
    n34 --> n36
    n33 --> n34
    n37["192.216.4.104/29"]
    n38["Switch-Cmd<br/>192.216.4.104/30"]
    n37 --> n38
    n39["Yui-Rei<br/>192.216.4.108/30"]
    n37 --> n39
    n33 --> n37
    n32 --> n33
    n40["192.216.4.112/28"]
    n41["192.216.4.112/29"]
    n42["Gendou-Hikari<br/>192.216.4.112/30"]
    n41 --> n42
    n43["Gendou-Yui<br/>192.216.4.116/30"]
    n41 --> n43
    n40 --> n41
    n44["192.216.4.120/29"]
    n45["Asuka-Kensuke<br/>192.216.4.120/30"]
    n44 --> n45
    n46["Fuyutsuki-Maya<br/>192.216.4.124/30"]
    n44 --> n46
    n40 --> n44
    n32 --> n40
    n24 --> n32
    n16 --> n24
    n15 --> n16
    n47["192.216.4.128/25"]
    n48["192.216.4.128/26"]
    n49["192.216.4.128/27"]
    n50["192.216.4.128/28"]
    n51["192.216.4.128/29"]
    n52["Hikari-Kaworu<br/>192.216.4.128/30"]
    n51 --> n52
    n53["Yui-Shinji<br/>192.216.4.132/30"]
    n51 --> n53
    n50 --> n51
    n54["192.216.4.136/29"]
    n55["Yui-Mari<br/>192.216.4.136/30"]
    n54 --> n55
    n56(("Asuka-Ritsuko<br/>192.216.4.140/30"))
    class n56 jalur
    n54 --> n56
    n50 --> n54
    n49 --> n50
    n57["192.216.4.144/28"]
    n58["192.216.4.144/29"]
    n59["Gendou-Fuyutsuki<br/>192.216.4.144/30"]
    n58 --> n59
    n60["Gendou-Misato<br/>192.216.4.148/30"]
    n58 --> n60
    n57 --> n58
    n61["192.216.4.152/29"]
    n62["Fuyutsuki-Toji<br/>192.216.4.152/30"]
    n61 --> n62
    n63(("Gendou-Shigeru<br/>192.216.4.156/30"))
    class n63 jalur
    n61 --> n63
    n57 --> n61
    n49 --> n57
    n48 --> n49
    n64["192.216.4.160/27"]
    n65["192.216.4.160/28"]
    n66["192.216.4.160/29"]
    n67["Shigeru-Makoto<br/>192.216.4.160/30"]
    n66 --> n67
    n68(("Gendou-Asuka<br/>192.216.4.164/30"))
    class n68 jalur
    n66 --> n68
    n65 --> n66
    n69["192.216.4.168/29"]
    n70["Gendou-Kaji<br/>192.216.4.168/30"]
    n69 --> n70
    n71["192.216.4.172/30<br/>bebas"]
    class n71 bebas
    n69 --> n71
    n65 --> n69
    n64 --> n65
    n72["192.216.4.176/28<br/>bebas"]
    class n72 bebas
    n64 --> n72
    n48 --> n64
    n47 --> n48
    n73["192.216.4.192/26<br/>bebas"]
    class n73 bebas
    n47 --> n73
    n15 --> n47
    n14 --> n15
    n74["192.216.5.0/24<br/>bebas"]
    class n74 bebas
    n14 --> n74
    n13 --> n14
    n75["192.216.6.0/23<br/>bebas"]
    class n75 bebas
    n13 --> n75
    n1 --> n13
    classDef jalur fill:#ffd6d6,stroke:#d00000,stroke-width:3px
    classDef bebas fill:#eeeeee,stroke:#999999,color:#777777
```

### Soal 2
#### Brief Overview

Memberi IP ke setiap interface router sesuai Soal 1, mengaktifkan IP forwarding di semua router, dan membuktikan setiap link router ke router tersambung.

#### Step by Step

##### Semua router : konfigurasi interface

Config berikut diisi di GNS3 (klik kanan router, Configure, Network configuration), lalu router di-restart. Hanya `eth0` milik `Gendou` yang memakai DHCP dari `NAT1`.

###### Gendou

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp

auto eth1
iface eth1 inet static
    address 192.216.4.105
    netmask 255.255.255.252

auto eth2
iface eth2 inet static
    address 192.216.4.117
    netmask 255.255.255.252

auto eth3
iface eth3 inet static
    address 192.216.4.113
    netmask 255.255.255.252

auto eth4
iface eth4 inet static
    address 192.216.4.165
    netmask 255.255.255.252

auto eth5
iface eth5 inet static
    address 192.216.4.169
    netmask 255.255.255.252

auto eth6
iface eth6 inet static
    address 192.216.4.149
    netmask 255.255.255.252

auto eth7
iface eth7 inet static
    address 192.216.4.157
    netmask 255.255.255.252

auto eth8
iface eth8 inet static
    address 192.216.4.145
    netmask 255.255.255.252
```

###### Yui

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.118
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.3.1
    netmask 255.255.255.128

auto eth2
iface eth2 inet static
    address 192.216.4.109
    netmask 255.255.255.252

auto eth3
iface eth3 inet static
    address 192.216.4.133
    netmask 255.255.255.252

auto eth4
iface eth4 inet static
    address 192.216.4.137
    netmask 255.255.255.252
```

###### Rei

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.110
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.0.1
    netmask 255.255.254.0
```

###### Shinji

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.134
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.1
    netmask 255.255.255.224
```

###### Mari

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.138
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.33
    netmask 255.255.255.240
```

###### Hikari

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.114
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.2.1
    netmask 255.255.255.0

auto eth2
iface eth2 inet static
    address 192.216.4.129
    netmask 255.255.255.252
```

###### Kaworu

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.130
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.3.225
    netmask 255.255.255.224
```

###### Asuka

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.166
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.97
    netmask 255.255.255.252

auto eth2
iface eth2 inet static
    address 192.216.4.121
    netmask 255.255.255.252

auto eth3
iface eth3 inet static
    address 192.216.4.141
    netmask 255.255.255.252
```

###### Kensuke

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.122
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.3.129
    netmask 255.255.255.192
```

###### Ritsuko

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.142
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.49
    netmask 255.255.255.248
```

###### Kaji

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.170
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.101
    netmask 255.255.255.252
```

###### Misato

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.150
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.65
    netmask 255.255.255.248
```

###### Shigeru

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.158
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.81
    netmask 255.255.255.248

auto eth2
iface eth2 inet static
    address 192.216.4.161
    netmask 255.255.255.252
```

###### Makoto

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.162
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.89
    netmask 255.255.255.248
```

###### Fuyutsuki

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.146
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.57
    netmask 255.255.255.248

auto eth2
iface eth2 inet static
    address 192.216.4.125
    netmask 255.255.255.252

auto eth3
iface eth3 inet static
    address 192.216.4.153
    netmask 255.255.255.252
```

###### Maya

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.126
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.3.193
    netmask 255.255.255.224
```

###### Toji

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.154
    netmask 255.255.255.252

auto eth1
iface eth1 inet static
    address 192.216.4.73
    netmask 255.255.255.248
```

##### Semua router : IP forwarding

```bash
sysctl -w net.ipv4.ip_forward=1
```

Dalam step ini kami menyalakan IP forwarding di ke-17 router, supaya router mau meneruskan paket antar-interface. Baris ini juga ada di script routing Soal 3, jadi ikut aktif lagi setiap script dijalankan.

##### `Gendou` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.118    # ke Yui
ping -c 2 192.216.4.114    # ke Hikari
ping -c 2 192.216.4.166    # ke Asuka
ping -c 2 192.216.4.170    # ke Kaji
ping -c 2 192.216.4.150    # ke Misato
ping -c 2 192.216.4.158    # ke Shigeru
ping -c 2 192.216.4.146    # ke Fuyutsuki
```
> ![verif gendou](Asset/Soal%201-10/image.png)
##### `Yui` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.117    # ke Gendou
ping -c 2 192.216.4.110    # ke Rei
ping -c 2 192.216.4.134    # ke Shinji
ping -c 2 192.216.4.138    # ke Mari
```
> ![verif yui](Asset/Soal%201-10/image-1.png)
##### `Rei` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.109    # ke Yui
```
> ![verif rei](Asset/Soal%201-10/image-2.png)
##### `Shinji` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.133    # ke Yui
```
> ![vrif shinji](Asset/Soal%201-10/image-3.png)
##### `Mari` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.137    # ke Yui
```
> ![verif mari](Asset/Soal%201-10/image-4.png)
##### `Hikari` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.113    # ke Gendou
ping -c 2 192.216.4.130    # ke Kaworu
```
> ![verif hikari](Asset/Soal%201-10/image-5.png)
##### `Kaworu` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.129    # ke Hikari
```
> ![verif kaworu](Asset/Soal%201-10/image-6.png)
##### `Asuka` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.165    # ke Gendou
ping -c 2 192.216.4.122    # ke Kensuke
ping -c 2 192.216.4.142    # ke Ritsuko
```
> ![verif asuka](Asset/Soal%201-10/image-7.png)
##### `Kensuke` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.121    # ke Asuka
```
> ![verif kensuke](Asset/Soal%201-10/image-8.png)
##### `Ritsuko` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.141    # ke Asuka
```
> ![verif ritsuko](Asset/Soal%201-10/image-9.png)
##### `Kaji` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.169    # ke Gendou
```
> ![verif kaji](Asset/Soal%201-10/image-10.png)
##### `Misato` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.149    # ke Gendou
```
> ![verif misato](Asset/Soal%201-10/image-11.png)
##### `Shigeru` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.157    # ke Gendou
ping -c 2 192.216.4.162    # ke Makoto
```
> ![verif shigeru](Asset/Soal%201-10/image-12.png)
##### `Makoto` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.161    # ke Shigeru
```
> ![verif makoto](Asset/Soal%201-10/image-13.png)
##### `Fuyutsuki` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.145    # ke Gendou
ping -c 2 192.216.4.126    # ke Maya
ping -c 2 192.216.4.154    # ke Toji
```
> ![verif fuyutsuki](Asset/Soal%201-10/image-14.png)
##### `Maya` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.125    # ke Fuyutsuki
```
> ![verif maya](Asset/Soal%201-10/image-15.png)
##### `Toji` : cek interface dan link

```bash
ip -br addr
ping -c 2 192.216.4.153    # ke Fuyutsuki
```
> ![verif toji](Asset/Soal%201-10/image-16.png)
Dalam step ini setiap router menampilkan interface-nya dengan `ip -br addr`, lalu mem-ping ujung lain dari setiap link-nya. Karena setiap link di-ping dari kedua router, kedua ujungnya terbukti tersambung.

### Soal 3
#### Brief Overview

Menghubungkan semua subnet dengan routing statis dan jumlah rute sesedikit mungkin. Router selain `Gendou` hanya punya default route ke atas dan rute ke subnet di bawahnya.

#### Step by Step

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

Dalam step ini kami membuat `/root/gendo.sh`, yang berisi rute ke semua subnet di bawah `Gendou`. Default route `Gendou` didapat dari DHCP `NAT1`, jadi tidak ditulis di script.

	ip route replace 192.216.4.80/28 via 192.216.4.158

Berfungsi sebagai rute ringkasan. `Switch-Monolith` (`192.216.4.80/29`) dan `Switch-Radar` (`192.216.4.88/29`) ada di satu cabang (`Shigeru`) dan tepat bersebelahan, jadi keduanya digabung menjadi satu `/28`. Subnet cabang lain tidak bisa digabung tepat, karena VLSM mengurutkan subnet berdasarkan ukuran, sehingga subnet satu cabang tersebar. `ip route replace` dipakai supaya script aman dijalankan berulang tanpa rute ganda.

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

Dalam step ini setiap router lain mendapat script `/root/<nama>.sh` berisi IP forwarding, default route ke router induk, dan rute ke LAN router di bawahnya. Router paling bawah cukup punya default route.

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

Dalam step ini kami memberi IP dan gateway sementara ke node uji. IP permanen baru dibuat di Soal 6.

##### `Armisael` : uji koneksi

```bash
ping -c 3 192.216.4.74
ping -c 3 192.216.3.130
ping -c 3 192.216.2.2
```
> ![armisael](Asset/Soal%201-10/image-18.png)
Ketiga ping harus berhasil. Jalurnya melewati `Shigeru`, `Gendou`, lalu turun ke cabang tujuan.

### Soal 4
#### Brief Overview

Memberi seluruh jaringan akses internet lewat `Gendou` dengan NAT yang tidak perlu diubah walaupun IP `NAT1` berganti, dan memastikan node bisa me-resolve nama domain.

#### Step by Step

##### `Gendou` : NAT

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
iptables -t nat -F
iptables -t nat -A POSTROUTING -s $INTERNAL -o eth0 -j MASQUERADE
EOF
chmod +x /root/gendo.sh
sh /root/gendo.sh
```
> ![perbarui gendou.sh](Asset/Soal%201-10/image-19.png)


	iptables -t nat -A POSTROUTING -s $INTERNAL -o eth0 -j MASQUERADE

Berfungsi untuk menerjemahkan alamat sumber hanya untuk traffic dari prefix internal (`192.216.0.0/16`) yang keluar lewat `eth0` ke `NAT1`. `MASQUERADE` selalu memakai IP `eth0` yang sedang aktif, jadi config tidak perlu diubah saat IP dari DHCP berganti. Traffic antar-LAN tidak keluar lewat `eth0`, sehingga tetap membawa alamat asli pengirimnya.

##### Semua node yang memasang paket : resolver

```bash
printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf
```

Dalam step ini kami mengisi DNS di setiap node yang akan memasang paket, termasuk router. `1.1.1.1` menjadi cadangan kalau `192.168.122.1` tidak menjawab.

##### `Armisael` dan `Lilith` : uji internet

```bash
ping -c 3 8.8.8.8
ping -c 3 deb.debian.org
```
> ![armisael2](Asset/Soal%201-10/image-20.png)
> ![lilith](Asset/Soal%201-10/image-21.png)
##### `Gendou` : counter NAT

```bash
iptables -t nat -L POSTROUTING -v -n
```
> ![gendou4](Asset/Soal%201-10/image-22.png)
Kolom `pkts` dan `bytes` pada rule `MASQUERADE` harus naik setelah ping di atas.

### Soal 5
#### Brief Overview

Mengunci `Gendou`: policy `INPUT` dan `FORWARD` menjadi `DROP`, lalu hanya mengizinkan balasan koneksi, traffic internal ke internet, traffic antar-LAN, traffic internal ke `Gendou`, loopback, dan DHCP dari `NAT1`.

#### Step by Step

##### `Gendou` : gendo.sh lengkap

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
iptables -t nat -F
iptables -t nat -A POSTROUTING -s $INTERNAL -o eth0 -j MASQUERADE
iptables -t mangle -F
iptables -F
iptables -X
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT
iptables -A INPUT ! -i eth0 -s $INTERNAL -j ACCEPT
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD ! -i eth0 -s $INTERNAL -o eth0 -j ACCEPT
iptables -A FORWARD ! -i eth0 ! -o eth0 -j ACCEPT
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
EOF
chmod +x /root/gendo.sh
sh /root/gendo.sh
```

Dalam step ini `gendo.sh` berisi routing (Soal 3), NAT (Soal 4), dan firewall. Semua chain dikosongkan dulu, sehingga script aman dijalankan ulang tanpa rule ganda.

	iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
	iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

Berfungsi untuk poin (a), yaitu mengizinkan balasan dari koneksi yang sudah ada.

	iptables -A FORWARD ! -i eth0 -s $INTERNAL -o eth0 -j ACCEPT

Berfungsi untuk poin (b): traffic dari jaringan internal boleh keluar ke internet.

	iptables -A FORWARD ! -i eth0 ! -o eth0 -j ACCEPT

Berfungsi untuk poin (c): traffic antar-LAN, yang masuk dan keluar bukan lewat `eth0`.

	iptables -A INPUT ! -i eth0 -s $INTERNAL -j ACCEPT

Berfungsi untuk poin (d): jaringan internal boleh menghubungi `Gendou` sendiri. Sedangkan:

	iptables -A INPUT -i eth0 -p udp --sport 67 --dport 68 -j ACCEPT

Berfungsi agar balasan DHCP dari `NAT1` tetap masuk. Koneksi baru dari sisi `NAT1` tidak cocok dengan rule mana pun, sehingga jatuh ke policy `DROP`. Policy `DROP` dipasang paling akhir supaya tidak ada jeda yang memutus koneksi saat script berjalan.

##### `Gendou` : bukti rule

```bash
iptables -S
```
> ![gendou5](Asset/Soal%201-10/image-23.png)
##### `Armisael` : uji internet

```bash
ping -c 3 8.8.8.8
```
> ![armisael5](Asset/Soal%201-10/image-24.png)
### Soal 6
#### Brief Overview

Memberi IP statis dan gateway ke semua node non-router sesuai aturan glosarium, dan menyimpannya agar bertahan setelah restart.

#### Step by Step

##### Semua node non-router : konfigurasi interface

| Node | Switch | IP | Prefix | Gateway |
| --- | --- | --- | --- | --- |
| `Quarters` | Switch-Quarters | 192.216.0.2 | /23 | 192.216.0.1 |
| `Comm-Net` | Switch-Comm | 192.216.2.2 | /24 | 192.216.2.1 |
| `Hangar-Crew` | Switch-Hangar | 192.216.3.2 | /25 | 192.216.3.1 |
| `Sachiel` | Switch-Bunker | 192.216.3.130 | /26 | 192.216.3.129 |
| `Medic-Bay` | Switch-Medic | 192.216.3.194 | /27 | 192.216.3.193 |
| `Pen-Pen` | Switch-Medic | 192.216.3.195 | /27 | 192.216.3.193 |
| `Relay-Node` | Switch-Relay | 192.216.3.226 | /27 | 192.216.3.225 |
| `Garden-Staff` | Switch-Garden | 192.216.4.2 | /27 | 192.216.4.1 |
| `Dock-Crew` | Switch-Dock | 192.216.4.34 | /28 | 192.216.4.33 |
| `Entry-Plug` | Switch-Lab | 192.216.4.50 | /29 | 192.216.4.49 |
| `Dummy-Plug` | Switch-Lab | 192.216.4.51 | /29 | 192.216.4.49 |
| `Magi-Casper` | Switch-Terminal | 192.216.4.58 | /29 | 192.216.4.57 |
| `Magi-Balthasar` | Switch-Terminal | 192.216.4.59 | /29 | 192.216.4.57 |
| `Magi-Melchior` | Switch-Terminal | 192.216.4.60 | /29 | 192.216.4.57 |
| `Unit-01` | Switch-Cage | 192.216.4.66 | /29 | 192.216.4.65 |
| `Unit-02` | Switch-Cage | 192.216.4.67 | /29 | 192.216.4.65 |
| `Unit-00` | Switch-Cage | 192.216.4.68 | /29 | 192.216.4.65 |
| `Lilith` | Switch-Dogma | 192.216.4.74 | /29 | 192.216.4.73 |
| `Adam` | Switch-Dogma | 192.216.4.75 | /29 | 192.216.4.73 |
| `Zeruel` | Switch-Monolith | 192.216.4.82 | /29 | 192.216.4.81 |
| `Armisael` | Switch-Monolith | 192.216.4.83 | /29 | 192.216.4.81 |
| `Radar-Array` | Switch-Radar | 192.216.4.90 | /29 | 192.216.4.89 |
| `Archive-Vault` | Switch-Archive | 192.216.4.98 | /30 | 192.216.4.97 |
| `Spy` | Switch-Intel | 192.216.4.102 | /30 | 192.216.4.101 |
| `Tokyo3-Core` | Switch-Cmd | 192.216.4.106 | /30 | 192.216.4.105 |

Config berikut diisi di GNS3 (Network configuration), sehingga tetap ada setelah node di-restart. Gateway adalah IP usable pertama subnet, dan node mendapat IP berikutnya dari kiri ke kanan.

###### Quarters

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.0.2
    netmask 255.255.254.0
    gateway 192.216.0.1
```

###### Comm-Net

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.2.2
    netmask 255.255.255.0
    gateway 192.216.2.1
```

###### Hangar-Crew

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.3.2
    netmask 255.255.255.128
    gateway 192.216.3.1
```

###### Sachiel

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.3.130
    netmask 255.255.255.192
    gateway 192.216.3.129
```

###### Medic-Bay

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.3.194
    netmask 255.255.255.224
    gateway 192.216.3.193
```

###### Pen-Pen

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.3.195
    netmask 255.255.255.224
    gateway 192.216.3.193
```

###### Relay-Node

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.3.226
    netmask 255.255.255.224
    gateway 192.216.3.225
```

###### Garden-Staff

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.2
    netmask 255.255.255.224
    gateway 192.216.4.1
```

###### Dock-Crew

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.34
    netmask 255.255.255.240
    gateway 192.216.4.33
```

###### Entry-Plug

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.50
    netmask 255.255.255.248
    gateway 192.216.4.49
```

###### Dummy-Plug

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.51
    netmask 255.255.255.248
    gateway 192.216.4.49
```

###### Magi-Casper

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.58
    netmask 255.255.255.248
    gateway 192.216.4.57
```

###### Magi-Balthasar

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.59
    netmask 255.255.255.248
    gateway 192.216.4.57
```

###### Magi-Melchior

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.60
    netmask 255.255.255.248
    gateway 192.216.4.57
```

###### Unit-01

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.66
    netmask 255.255.255.248
    gateway 192.216.4.65
```

###### Unit-02

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.67
    netmask 255.255.255.248
    gateway 192.216.4.65
```

###### Unit-00

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.68
    netmask 255.255.255.248
    gateway 192.216.4.65
```

###### Lilith

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.74
    netmask 255.255.255.248
    gateway 192.216.4.73
```

###### Adam

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.75
    netmask 255.255.255.248
    gateway 192.216.4.73
```

###### Zeruel

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.82
    netmask 255.255.255.248
    gateway 192.216.4.81
```

###### Armisael

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.83
    netmask 255.255.255.248
    gateway 192.216.4.81
```

###### Radar-Array

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.90
    netmask 255.255.255.248
    gateway 192.216.4.89
```

###### Archive-Vault

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.98
    netmask 255.255.255.252
    gateway 192.216.4.97
```

###### Spy

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.102
    netmask 255.255.255.252
    gateway 192.216.4.101
```

###### Tokyo3-Core

```ini
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet static
    address 192.216.4.106
    netmask 255.255.255.252
    gateway 192.216.4.105
```

##### `Unit-01` : uji

```bash
ip -br addr
ping -c 3 192.216.4.65
```
> ![unit-01 hasil](Asset/Soal%201-10/image-25.png)
### Soal 7
#### Brief Overview

Memasang `iptables` dan `netcat-traditional` di ketiga MAGI lewat `/root/<nama>.sh`, menyalakan listener sesuai port di glosarium, lalu mengirim pesan dari `Lilith`.

#### Step by Step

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
> ![magi-casper7](Asset/Soal%201-10/image-26.png)
Dalam step ini kami menginstal paket hanya kalau `nc.traditional` belum ada, lalu menyalakan listener.

	( while true; do nc.traditional -l -p "$port" >> "/root/nc-$port.log" 2>&1; done ) &

Berfungsi untuk menjalankan listener terus-menerus di background. Setiap pesan yang masuk dicatat ke `/root/nc-<port>.log`. PID loop disimpan, jadi saat script dijalankan ulang listener lama dihentikan dulu dan tidak ada listener ganda. `nc.traditional` dipanggil langsung supaya tidak tertukar dengan versi `nc` lain.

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
> ![7.2](Asset/Soal%201-10/image-27.png)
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
> ![7.3](Asset/Soal%201-10/image-28.png)
##### `Lilith` : kirim pesan

```bash
echo "Halo Casper dari Lilith" | nc -w 2 192.216.4.58 5000
echo "Halo Balthasar 5000 dari Lilith" | nc -w 2 192.216.4.59 5000
echo "Halo Balthasar 5001 dari Lilith" | nc -w 2 192.216.4.59 5001
echo "Halo Melchior dari Lilith" | nc -w 2 192.216.4.60 5000
```
> ![lilith8](Asset/Soal%201-10/image-29.png)
##### Ketiga MAGI : tampilkan pesan

```bash
tail -n 5 /root/nc-*.log
```
> ![71](Asset/Soal%201-10/image-30.png)
> ![72](Asset/Soal%201-10/image-31.png)
> ![73](Asset/Soal%201-10/image-32.png)
### Soal 8
#### Brief Overview

Menyalakan layanan di `Pen-Pen` dan `Tokyo3-Core` supaya kondisi normalnya diketahui: port 80 menjawab `Welcome to {hostname}` dan port 8080 di `Tokyo3-Core` menjawab `syifa imutz`.

#### Step by Step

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

	printf '%s\n' "$msg" | nc.traditional -l -p "$port" -q 1

Berfungsi untuk mengirim pesan ke setiap koneksi yang masuk. `-q 1` menutup koneksi satu detik setelah pesan terkirim, lalu loop menyalakan listener lagi untuk koneksi berikutnya.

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
> ![lilith8](Asset/Soal%201-10/image-33.png)
> ![lilith8.1](Asset/Soal%201-10/image-34.png)
Port 22 tidak dilayani, jadi kernel `Tokyo3-Core` langsung membalas dengan TCP reset. Exit code bukan 0 dan durasinya 0 detik, artinya gagal seketika, bukan menggantung sampai timeout.

### Soal 9
#### Brief Overview

Menjalankan `break_routing.sh` dari asisten di `Shigeru` tanpa membaca isinya, menemukan semua penyebab `Lilith` tidak mendapat jawaban dari `Armisael`, lalu memperbaikinya.
> ![break](Asset/Soal%201-10/image-35.png)
#### Step by Step

##### `Shigeru` : diagnosis

```bash
sysctl net.ipv4.ip_forward net.ipv4.conf.all.rp_filter
ip -br addr
ip route
ip rule
iptables -S
iptables -t nat -S
iptables -t mangle -S
```

Dalam step ini kami membandingkan kondisi `Shigeru` dengan kondisi normalnya. IP interface harus sesuai tabel Persiapan, `ip_forward` harus `1`, rute harus sama dengan `/root/shigeru.sh`, `ip rule` hanya berisi tiga rule bawaan (`0`, `32766`, `32767`), dan belum ada rule iptables di `Shigeru` pada tahap ini. Gejala `Armisael` masih bisa ping gateway, tetapi jawabannya tidak sampai ke `Lilith`, menunjukkan masalah ada di jalur balik dari `Shigeru` ke atas.

##### `Shigeru` : perbaikan

```bash
iptables -P INPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -P OUTPUT ACCEPT
iptables -F
iptables -t nat -F
iptables -t mangle -F
sysctl -w net.ipv4.conf.all.rp_filter=0
ip link set eth0 up
ip link set eth1 up
ip link set eth2 up
sh /root/shigeru.sh
```

Kalau `ip rule` berisi rule tambahan, hapus dengan `ip rule del pref <nomor>`. Kalau IP interface berbeda dari tabel, pasang ulang dengan `ip addr`.

Penyebab yang kami temukan dan penjelasannya:

- (isi setelah diagnosis)

##### `Lilith` : uji

```bash
ping -c 3 192.216.4.83
```
> ![9](Asset/Soal%201-10/image-36.png)
### Soal 10
#### Brief Overview

Menjalankan `break_nat.sh` di `Misato` dan `Gendou`, mencari penyebab `Unit-01`, `Unit-02`, dan `Unit-00` tidak bisa ping `8.8.8.8` padahal `Spy` normal, lalu memperbaikinya.

#### Step by Step

##### `Misato` dan `Gendou` : diagnosis

```bash
iptables -t nat -S
iptables -S
iptables -t mangle -S
ip route
```

Dalam step ini kami membandingkan hasilnya dengan kondisi normal. `Misato` seharusnya tidak punya rule NAT sama sekali, karena penerjemahan alamat hanya dilakukan di `Gendou`. Di `Gendou`, rule harus sama dengan `/root/gendo.sh`. Karena hanya Cage yang terdampak, perhatikan rule yang menyebut `192.216.4.64/29`, IP Unit, atau interface `eth1` milik `Misato`.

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

`gendo.sh` mengosongkan tabel `nat`, `mangle`, dan `filter` sebelum membangun ulang rule, jadi rule sisipan dari script sabotase ikut terhapus.

Alamat sumber hanya diterjemahkan di `Gendou`, oleh rule `MASQUERADE` untuk traffic yang keluar lewat `eth0`.

Penyebab yang kami temukan dan alasan Cage terdampak tetapi Intel tidak:

- (isi setelah diagnosis)

##### `Unit-01` : uji

```bash
ping -c 3 8.8.8.8
```
> ![10](Asset/Soal%201-10/image-37.png)
> ![10.1](Asset/Soal%201-10/image-38.png)
> ![10.2](Asset/Soal%201-10/image-39.png)
### Soal 11
#### Brief Overview

Membuat `Magi-Casper` tidak bisa di-ping oleh siapa pun, termasuk yang satu switch, sementara `Casper` tetap bisa mem-ping siapa saja dan layanan TCP 5000 tetap hidup.

#### Step by Step

##### `Magi-Casper` : tolak ping masuk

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
iptables -F INPUT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
EOF
chmod +x /root/magi-casper.sh
bash /root/magi-casper.sh
```

![](Asset/Soal%2011/magi-casper%20-%20tolak%20ping%20masuk.png)

	iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

Berfungsi untuk membuang permintaan ping yang masuk ke `Casper`. Rule ini dipasang di `Casper` sendiri, jadi berlaku juga untuk node satu switch yang tidak melewati router. Balasan ping milik `Casper` berjenis `echo-reply`, sehingga tidak ikut terbuang.

##### `Magi-Balthasar` dan `Lilith` : ping ke Casper

```bash
ping -c 3 -W 2 192.216.4.58
```

![](Asset/Soal%2011/magi-balthasar%20-%20ping%20ke%20casper.png)

![](Asset/Soal%2011/lilith%20-%20ping%20ke%20casper.png)

Ping dari `Magi-Balthasar` (satu switch) dan `Lilith` (beda subnet) sama-sama 100% packet loss.

##### `Magi-Casper` : ping ke Balthasar dan Lilith

```bash
ping -c 3 192.216.4.59
ping -c 3 192.216.4.74
```

![](Asset/Soal%2011/magi-casper%20-%20ping%20ke%20balthasar%20dan%20lilith.png)

![](Asset/Soal%2011/magi-casper%20-%20counter%20drop%20dan%20ping%20keluar.png)

`Casper` tetap bisa mem-ping `Balthasar` dan `Lilith`, karena yang dibuang hanya `echo-request` yang masuk.

### Soal 12
#### Brief Overview

Menjalankan `break_fw.sh` di `Magi-Casper`, lalu memperbaikinya tanpa membatalkan tujuan hardening: policy `INPUT` tetap `DROP`, ping masuk tetap ditolak, tetapi `Casper` bisa `apt-get update` dan TCP 5000 bisa diakses.

#### Step by Step

##### `Magi-Casper` : jalankan break_fw.sh

```bash
sh /root/break_fw.sh
```
![](Asset/Soal%2012/magi-casper%20-%20jalankan%20break_fw.png)
Dalam step ini kami menjalankan script dari asisten tanpa membaca isinya, sesuai ketentuan soal.

##### `Magi-Casper` : gejala

```bash
ping -c 2 -W 2 8.8.8.8
apt-get update
```

![](Asset/Soal%2012/magi-casper%20-%20gejala.png)

##### `Unit-00` : gejala

```bash
s=$(date +%s); echo "tes sebelum perbaikan" | nc -w 3 192.216.4.58 5000; echo "exit=$? durasi=$(( $(date +%s) - s ))s"
```

![](Asset/Soal%2012/unit-00%20-%20gejala.png)

Dalam step ini kami mencatat gejalanya. `Casper` tidak bisa ping `8.8.8.8` dan tidak bisa `apt-get update`, sedangkan koneksi `Unit-00` ke TCP 5000 menggantung sampai timeout.

##### `Magi-Casper` : diagnosis

```bash
iptables -S
iptables -L -v -n
iptables -t nat -S
```

![](Asset/Soal%2012/magi-casper%20-%20diagnosis.png)

Dalam step ini kami melihat rule hasil script hardening. Setelah `break_fw.sh` dijalankan, `iptables -S` menampilkan:

	-P INPUT DROP
	-A INPUT -i lo -j ACCEPT
	-A INPUT -p icmp -j DROP
	-A OUTPUT -p udp -m udp --dport 53 -j DROP

Berfungsi sebagai bukti kondisi rusak. Policy `INPUT` adalah `DROP`, tetapi yang diizinkan hanya loopback. Tidak ada rule untuk balasan koneksi dan tidak ada rule untuk TCP 5000, semua ICMP masuk dibuang, dan query DNS keluar diblok di chain `OUTPUT`.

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

	iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

Berfungsi agar balasan dari koneksi yang dimulai `Casper` (ping keluar, DNS, `apt`) boleh masuk. Sedangkan:

	iptables -A INPUT -p tcp --dport 5000 -j ACCEPT

Berfungsi untuk membuka layanan TCP 5000. Lalu lintas masuk lain tetap jatuh ke policy `DROP`, dan ping masuk tetap dibuang.

Penyebab yang kami temukan:

- Chain `INPUT` tidak punya rule `ESTABLISHED,RELATED`. Dengan policy `DROP`, balasan dari koneksi yang dimulai `Casper` sendiri ikut dibuang, misalnya respons HTTP `apt`, sehingga `Casper` tidak bisa `apt-get update`.
- Rule `-A INPUT -p icmp -j DROP` membuang semua ICMP, bukan hanya `echo-request`. `echo-reply` dari `8.8.8.8` ikut terbuang, jadi `Casper` tidak bisa ping keluar. Perbaikannya membatasi rule menjadi `--icmp-type echo-request`, sehingga ping masuk tetap ditolak dan balasan ping keluar diterima lewat rule `ESTABLISHED`.
- Rule `-A OUTPUT -p udp --dport 53 -j DROP` memblok DNS. `Casper` tidak bisa me-resolve `deb.debian.org`, jadi `apt-get update` gagal dengan pesan `Temporary failure resolving`. `iptables -F` di perbaikan mengosongkan semua chain, termasuk `OUTPUT`, sehingga rule ini hilang.
- Tidak ada rule yang mengizinkan TCP 5000, jadi koneksi `Unit-00` jatuh ke policy `DROP`. Karena paketnya dibuang tanpa balasan, `nc` dari `Unit-00` menggantung sampai timeout, lalu keluar dengan `exit=1`.

##### `Unit-00` : uji TCP 5000

```bash
echo "Neon Genesis Larp" | nc -w 2 192.216.4.58 5000; echo "exit=$?"
```

![](Asset/Soal%2012/unit-00%20-%20uji%20tcp%205000.png)

Setelah perbaikan, koneksi `Unit-00` ke TCP 5000 berhasil dengan `exit=0`, padahal sebelumnya menggantung sampai timeout.

##### `Magi-Casper` : uji apt dan pesan masuk

```bash
apt-get update
tail -n 3 /root/nc-5000.log
```

![](Asset/Soal%2012/magi-casper%20-%20uji%20apt%20dan%20pesan%20masuk.png)

`apt-get update` berhasil, karena DNS tidak lagi diblok di `OUTPUT` dan balasan dari server diterima lewat rule `ESTABLISHED`. Pesan dari `Unit-00` juga tercatat di log listener.

##### `Magi-Balthasar` : ping masuk tetap ditolak

```bash
ping -c 2 -W 2 192.216.4.58
```

![](Asset/Soal%2012/magi-balthasar%20-%20ping%20masuk%20tetap%20ditolak.png)

Dalam step ini kami memastikan perbaikan tidak membatalkan tujuan hardening. Ping masuk ke `Casper` tetap ditolak, dan policy `INPUT` tetap `DROP`.

### Soal 13
#### Brief Overview

Membatasi TCP 5000 dan 5001 di `Magi-Balthasar` hanya untuk `Casper` dan semua Pilot. Node lain langsung ditolak, dan lalu lintas lain tidak terganggu.

#### Step by Step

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

	iptables -A INPUT -p tcp -m multiport --dports 5000,5001 -j REJECT --reject-with tcp-reset

Berfungsi untuk menolak koneksi ke kedua port dari sumber yang tidak diizinkan dengan TCP reset, sehingga client langsung gagal dan tidak menggantung sampai timeout. Rule izin untuk `Casper` dan Pilot ada di atasnya. Policy `INPUT` tetap `ACCEPT`, jadi lalu lintas lain, termasuk balasan ping ke `8.8.8.8`, tidak terganggu.

##### `Unit-01` : harus berhasil

```bash
echo "Unit-01 ke 5000" | nc -w 2 192.216.4.59 5000; echo "exit=$?"
echo "Unit-01 ke 5001" | nc -w 2 192.216.4.59 5001; echo "exit=$?"
```

![](Asset/Soal%2013/unit-01%20-%20harus%20berhasil.png)
##### `Lilith` dan `Magi-Melchior` : harus ditolak seketika

```bash
for p in 5000 5001; do s=$(date +%s); echo tes | nc -w 5 192.216.4.59 $p; echo "port $p: exit=$? durasi=$(( $(date +%s) - s ))s"; done
```

![](Asset/Soal%2013/lilith%20-%20ditolak%20seketika.png)
![](Asset/Soal%2013/magi-melchior%20-%20ditolak%20seketika.png)
Di `Magi-Melchior`, ganti `nc` dengan `nc.traditional`.

##### `Magi-Balthasar` : ping internet

```bash
ping -c 3 8.8.8.8
```

![](Asset/Soal%2013/magi-balthasar%20-%20ping%20internet.png)
### Soal 14
#### Brief Overview

Mengatur jadwal ping dan TCP 80 ke `Pen-Pen`: Pilot hanya Senin sampai Jumat pukul 08.00 sampai 16.00 WIB, Staf Geofront setiap hari pukul 17.00 sampai 23.00 WIB, Terduga Dummy System selalu ditolak, dan node lain bebas.

#### Step by Step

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

Dalam step ini jadwal disimpan sebagai variabel di awal script, dalam WIB.

	utc() { h=${1%%:*}; m=${1#*:}; printf '%02d:%s' $(( (10#$h + 17) % 24 )) "$m"; }

Berfungsi untuk mengubah jam WIB menjadi UTC, karena modul `time` di iptables membaca jam UTC. Menambah 17 lalu modulo 24 sama dengan mengurangi 7 jam tanpa hasil negatif. `08:00` WIB menjadi `01:00` UTC.

	iptables -A JADWAL -s "$src" -m time --timestart ... --timestop ... --weekdays "$PILOT_DAYS" -j ACCEPT
	iptables -A JADWAL -s "$src" -j REJECT

Berfungsi untuk mengizinkan Pilot hanya di dalam jadwal, dan menolaknya di luar jadwal. Rule yang sama dipakai untuk Staf tanpa batas hari. Chain `JADWAL` hanya dilewati ping dan TCP 80, jadi layanan lain di `Pen-Pen` (misalnya port 9000 di Soal 17) tidak terpengaruh. Node yang tidak cocok dengan rule mana pun kembali ke `INPUT` dan diterima.

##### `Pen-Pen` : cek jam sekarang

```bash
date -u
TZ=Asia/Jakarta date
```

![](Asset/Soal%2014/pen-pen%20-%20cek%20jam%20sekarang.png)

Jam komputer tidak diubah. Untuk mengganti kondisi, kami mengubah variabel `PILOT_START`/`PILOT_STOP` dan `STAF_START`/`STAF_STOP` di awal script, lalu menjalankan ulang script. Pengujian dilakukan pada hari Kamis sekitar pukul 13.50 WIB.

##### `Unit-01`, `Lilith`, dan `Spy` : uji di kedua kondisi

```bash
ping -c 2 -W 2 192.216.3.195
nc -w 3 192.216.3.195 80; echo "exit=$?"
```

###### Kondisi 1: jam sekarang masuk jadwal Pilot

![](Asset/Soal%2014/unit-01%20-%20kondisi%201.png)

![](Asset/Soal%2014/lilith%20-%20kondisi%201.png)

![](Asset/Soal%2014/spy%20-%20kondisi%201.png)

Dengan jadwal asli, jam sekarang masuk jadwal Pilot dan berada di luar jadwal Staf. `Unit-01` diterima, `Lilith` ditolak, dan `Spy` selalu ditolak.

###### Kondisi 2: jadwal diubah agar jam sekarang masuk jadwal Staf

![](Asset/Soal%2014/unit-01%20-%20kondisi%202.png)

![](Asset/Soal%2014/lilith%20-%20kondisi%202.png)

![](Asset/Soal%2014/spy%20-%20kondisi%202.png)

Setelah variabel jadwal diubah, jam sekarang masuk jadwal Staf dan berada di luar jadwal Pilot. `Lilith` diterima, `Unit-01` ditolak, dan `Spy` tetap ditolak. Penolakan muncul sebagai `Destination Port Unreachable` karena rule `REJECT` di chain `JADWAL`.

### Soal 15
#### Brief Overview

Membatasi `Tokyo3-Core` agar hanya menjawab maksimal 5 ping per detik dan membuang kelebihannya, tanpa mengganggu ping di bawah batas dan tanpa membatasi ping yang dikirim `Tokyo3-Core` sendiri.

#### Step by Step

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

	iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 5 -j ACCEPT
	iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

Berfungsi untuk menerima maksimal 5 permintaan ping per detik, lalu membuang sisanya. Urutannya penting: rule `ACCEPT` dengan limit harus di atas rule `DROP`. Rule hanya mengenai `echo-request` yang masuk, sehingga balasan (`echo-reply`) untuk ping yang dikirim `Tokyo3-Core` sendiri tidak ikut dibatasi.

##### `Lilith` : ping rapat dan ping biasa

```bash
ping -i 0.1 -c 50 192.216.4.106
ping -i 3 -c 5 192.216.4.106
```
![](Asset/Soal%2015/lilith%20-%20ping%20rapat.png)

![](Asset/Soal%2015/lilith%20-%20ping%20biasa.png)

Ping rapat harus kehilangan sebagian paket, sedangkan ping biasa dengan jeda 3 detik semuanya berhasil.

##### `Tokyo3-Core` : counter rule

```bash
iptables -L INPUT -v -n --line-numbers
```

![](Asset/Soal%2015/tokyo3-core%20-%20counter%20rule.png)

Counter rule `DROP` harus naik setelah ping rapat.

### Soal 16
#### Brief Overview

Mencatat dan langsung menolak setiap koneksi TCP dari `Dummy-Plug` ke port 22, 23, dan 3306 `Tokyo3-Core` dengan prefix log `SCAN-NERV:`, sementara port 80 dan 8080 tetap bisa diakses.

#### Step by Step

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

	iptables -A INPUT -s $DUMMY -p tcp --syn -m multiport --dports 22,23,3306 -j LOG --log-prefix "SCAN-NERV: "

Berfungsi untuk mencatat setiap percobaan koneksi baru (paket SYN) dari `Dummy-Plug` ke ketiga port. Sedangkan:

	iptables -A INPUT -s $DUMMY -p tcp -m multiport --dports 22,23,3306 -j REJECT --reject-with tcp-reset

Berfungsi untuk menolaknya seketika. Rule batas ping dari Soal 15 tetap ada di bawahnya.

##### `Dummy-Plug` : uji port

```bash
for p in 22 23 3306 80 8080; do s=$(date +%s); nc -w 5 192.216.4.106 $p < /dev/null; echo "port $p: exit=$? durasi=$(( $(date +%s) - s ))s"; done
```

![](Asset/Soal%2016/dummy-plug%20-%20uji%20port.png)
Port 22, 23, dan 3306 harus gagal seketika. Port 80 dan 8080 menampilkan pesan layanan.

##### `Tokyo3-Core` : counter pencatatan

```bash
iptables -L INPUT -v -n --line-numbers
```

![](Asset/Soal%2016/tokyo3-core%20-%20counter%20pencatatan.png)

Log kernel sering tidak terlihat di container, jadi counter rule `LOG` dipakai sebagai bukti.

### Soal 17
#### Brief Overview

Di `Fuyutsuki`, mengalihkan setiap koneksi TCP dari `Magi-Casper` ke `Zeruel` supaya sampai di `Pen-Pen`, tanpa `Casper` sadar. Ping tidak dialihkan.

#### Step by Step

##### `Fuyutsuki` : DNAT

```bash
cat > /root/fuyutsuki.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.145
ip route replace 192.216.3.192/27 via 192.216.4.126
ip route replace 192.216.4.72/29 via 192.216.4.154
CASPER=192.216.4.58
ZERUEL=192.216.4.82
PENPEN=192.216.3.195
iptables -t nat -F PREROUTING
iptables -t nat -A PREROUTING -s $CASPER -d $ZERUEL -p tcp -j DNAT --to-destination $PENPEN
EOF
chmod +x /root/fuyutsuki.sh
sh /root/fuyutsuki.sh
ip route
```

	iptables -t nat -A PREROUTING -s $CASPER -d $ZERUEL -p tcp -j DNAT --to-destination $PENPEN

Berfungsi untuk mengganti tujuan paket TCP dari `Casper` ke IP `Zeruel` menjadi `Pen-Pen`, sebelum keputusan routing dibuat. Balasan dari `Pen-Pen` kembali lewat `Maya` ke `Fuyutsuki`, lalu conntrack mengembalikan alamat sumbernya menjadi IP `Zeruel`, sehingga `Casper` mengira sedang berbicara dengan `Zeruel`. Rule hanya untuk `-p tcp`, jadi ping tidak dialihkan.

##### `Pen-Pen` dan `Zeruel` : listener 9000

```bash
nc -l -p 9000
```

Di `Pen-Pen`, pakai `nc.traditional -l -p 9000`.

##### `Magi-Casper` : kirim pesan ke Zeruel

```bash
echo "Meow dari Casper" | nc.traditional -q 1 192.216.4.82 9000
```

![](Asset/Soal%2017/pen-pen%20-%20pesan%20diterima.png)
Pesan harus muncul di `Pen-Pen`, bukan di `Zeruel`.

##### `Fuyutsuki` : tabel conntrack

```bash
command -v conntrack > /dev/null || { apt-get update && apt-get install -y conntrack; }
conntrack -L -p tcp --dport 9000
```

![](Asset/Soal%2017/fuyutsuki%20-%20tabel%20conntrack.png)

Entri conntrack menunjukkan tujuan asli `192.216.4.82` dan balasan dari `192.216.3.195`.

### Soal 18
#### Brief Overview

Di `Shigeru`, melindungi zona `Switch-Monolith` dan `Switch-Radar`: node di dalam zona boleh memulai koneksi ke mana saja, node di luar tidak boleh memulai koneksi ke dalam, kecuali ping dari subnet Terminal.

#### Step by Step

##### `Shigeru` : firewall zona

```bash
cat > /root/shigeru.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.157
ip route replace 192.216.4.88/29 via 192.216.4.162
TERMINAL=192.216.4.56/29
iptables -F FORWARD
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth0 -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i eth0 -j DROP
EOF
chmod +x /root/shigeru.sh
sh /root/shigeru.sh
ip route
```

	iptables -A FORWARD -i eth0 -j DROP

Berfungsi untuk menolak koneksi baru yang datang dari sisi `Shigeru` yang menghadap `Gendou` (`eth0`). Penolakan berdasarkan arah datang, bukan daftar subnet, sehingga subnet baru di luar zona langsung ikut terblokir. Di atasnya ada rule `ESTABLISHED,RELATED`, supaya balasan untuk koneksi dari dalam zona tetap masuk, dan rule pengecualian ping dari `Switch-Terminal`.

##### `Magi-Casper` dan `Lilith` : ping ke Zeruel

```bash
ping -c 3 -W 2 192.216.4.82
```

![](Asset/Soal%2018/magi-casper%20-%20ping%20ke%20zeruel.png)

![](Asset/Soal%2018/lilith%20-%20ping%20ke%20zeruel.png)

Dari `Casper` harus berhasil, dari `Lilith` harus gagal.

### Soal 19
#### Brief Overview

Mengisolasi `Armisael` dari semua lalu lintas masuk dan keluar, termasuk ke gateway dan tetangga satu switch, tanpa mengubah apa pun di dalam `Armisael` dan tanpa mengganggu `Zeruel`.

#### Step by Step

##### `Shigeru` : blokir Armisael

```bash
cat > /root/shigeru.sh <<'EOF'
#!/bin/sh
sysctl -w net.ipv4.ip_forward=1
ip route replace default via 192.216.4.157
ip route replace 192.216.4.88/29 via 192.216.4.162
TERMINAL=192.216.4.56/29
ARMISAEL=192.216.4.83
iptables -F INPUT
iptables -F OUTPUT
iptables -F FORWARD
iptables -A INPUT -s $ARMISAEL -j DROP
iptables -A OUTPUT -d $ARMISAEL -j DROP
iptables -A FORWARD -s $ARMISAEL -j DROP
iptables -A FORWARD -d $ARMISAEL -j DROP
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i eth0 -s $TERMINAL -p icmp --icmp-type echo-request -j ACCEPT
iptables -A FORWARD -i eth0 -j DROP
EOF
chmod +x /root/shigeru.sh
sh /root/shigeru.sh
ip route
```

Dalam step ini `Shigeru` membuang semua paket dari dan ke `Armisael` di `INPUT`, `OUTPUT`, dan `FORWARD`. Rule ini ditaruh paling atas, sebelum rule `ESTABLISHED,RELATED`, supaya koneksi yang sudah terbuka pun ikut terputus.

##### `Zeruel` : blokir Armisael

```bash
cat > /root/zeruel.sh <<'EOF'
#!/bin/sh
ARMISAEL=192.216.4.83
command -v iptables > /dev/null || { printf 'nameserver 192.168.122.1\nnameserver 1.1.1.1\n' > /etc/resolv.conf; { apk update && apk add iptables; } || { apt-get update && apt-get install -y iptables; }; }
iptables -D INPUT -s $ARMISAEL -j DROP 2> /dev/null
iptables -D OUTPUT -d $ARMISAEL -j DROP 2> /dev/null
iptables -A INPUT -s $ARMISAEL -j DROP
iptables -A OUTPUT -d $ARMISAEL -j DROP
EOF
chmod +x /root/zeruel.sh
sh /root/zeruel.sh
iptables -S
```

Dalam step ini `Zeruel` juga menolak `Armisael`. `Zeruel` dan `Armisael` ada di satu switch, jadi lalu lintas di antara keduanya langsung lewat switch tanpa melewati `Shigeru`. Karena isolasi tidak boleh dikerjakan di dalam `Armisael`, pemblokiran dilakukan di sisi `Zeruel`. `Zeruel` hanya menolak `Armisael`; lalu lintas lainnya tidak terganggu.

##### `Armisael`, `Zeruel`, `Lilith` : listener 9000

```bash
pkill -f 'nc -l -p 9000' 2> /dev/null
( while true; do nc -l -p 9000 >> /root/nc-9000.log 2>&1; sleep 1; done ) > /dev/null 2>&1 &
```

Dalam step ini listener dijalankan di background, supaya console yang sama masih bisa dipakai untuk menjalankan tes. Pesan yang masuk dicatat di `/root/nc-9000.log`. Kalau `nc -l -p 9000` dijalankan biasa di depan, semua yang diketik setelahnya dianggap data untuk nc, bukan perintah.

##### `Armisael` : semua harus gagal

```bash
ping -c 2 -W 2 8.8.8.8
echo tes | nc -w 3 8.8.8.8 53; echo "seele: exit=$?"
ping -c 2 -W 2 192.216.4.82
echo tes | nc -w 3 192.216.4.82 9000; echo "zeruel: exit=$?"
ping -c 2 -W 2 192.216.4.74
echo tes | nc -w 3 192.216.4.74 9000; echo "lilith: exit=$?"
```

![](Asset/Soal%2019/armisael%20-%20semua%20harus%20gagal.png)

##### `Zeruel` : semua harus berhasil

```bash
ping -c 2 8.8.8.8
echo tes | nc -w 3 8.8.8.8 53; echo "seele: exit=$?"
ping -c 2 192.216.4.74
echo tes | nc -w 3 192.216.4.74 9000; echo "lilith: exit=$?"
```

![](Asset/Soal%2019/zeruel%20-%20semua%20harus%20berhasil.png)

### Soal 20
#### Brief Overview

Menguji pemulihan cepat di tiga node: `Asuka`, `Fuyutsuki`, dan `Shigeru` (semuanya router). Rule disimpan dengan `iptables-save`, semua rule dan rute tambahan dihapus, lalu dipulihkan dengan `iptables-restore` dan `/root/<nama>.sh` dua kali berturut-turut.

#### Step by Step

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

![](Asset/Soal%2020/asuka%20-%20hancurkan%20dan%20pulihkan%20dua%20kali.png)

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

![](Asset/Soal%2020/fuyutsuki%20-%20hancurkan%20dan%20pulihkan%20dua%20kali.png)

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

![](Asset/Soal%2020/shigeru%20-%20hancurkan%20dan%20pulihkan%20dua%20kali.png)

Dalam step ini setiap node menyimpan rule ke `/root/<nama>.rules`, lalu menghapus semua rule termasuk tabel `nat`.

	grep '^ip route replace' /root/$NAMA.sh | sed 's/ replace / del /' | sh

Berfungsi untuk menghapus semua rute yang kami tambahkan sendiri, dengan mengambil daftar rute langsung dari script routing node tersebut. Sedangkan:

	iptables-restore < /root/$NAMA.rules

Berfungsi untuk memulihkan rule. `iptables-restore` mengosongkan tabel sebelum memuat isinya, dan script routing memakai `ip route replace`, sehingga pemulihan kedua tidak membuat rule atau rute ganda. Jumlah baris `pulih-1` dan `pulih-2` harus sama dengan `awal`.

##### Ketiga node : uji berfungsi lagi

```bash
ping -c 2 8.8.8.8
ping -c 2 192.216.4.74
```

![](Asset/Soal%2020/asuka%20-%20uji%20berfungsi%20lagi.png)

![](Asset/Soal%2020/shigeru%20-%20uji%20berfungsi%20lagi.png)

![](Asset/Soal%2020/fuyutsuki%20-%20uji%20berfungsi%20lagi.png)
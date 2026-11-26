### Soal 6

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

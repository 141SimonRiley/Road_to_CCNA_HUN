# Day 31 Lab – IPv6 Configuration Part 1 (dual-stack hálózat)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 31 – IPv6 (Part 1)](../README.md) |
| **Lab fájl** | [`Day31_Lab_IPv6_Configuration_Part_1.pkt`](Day31_Lab_IPv6_Configuration_Part_1.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–30 perc |
| **Cél** | IPv4/IPv6 **dual-stack** hálózat kialakítása: IPv6 routing engedélyezése, IPv6 címek a routeren és a PC-ken, majd ellenőrzés. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day31_Lab_IPv6_Configuration_Part_1.pkt`.
3. Az **IPv4** konfiguráció kész, neked az **IPv6**-ot kell hozzáadnod.

---

## Topológia

```mermaid
flowchart TB
    R1["R1"]
    R1 -- "G0/0<br/>192.168.1.0/24<br/>2001:DB8:0:1::/64" --- SW1["SW1"] --- PC1["PC1<br/>.2 / ::2"]
    R1 -- "G0/1<br/>192.168.2.0/24<br/>2001:DB8:0:2::/64" --- SW2["SW2"] --- PC2["PC2<br/>.2 / ::2"]
    R1 -- "G0/2<br/>192.168.3.0/24<br/>2001:DB8:0:3::/64" --- SW3["SW3"] --- PC3["PC3<br/>.2 / ::2"]
```

| Eszköz | Interfész | IPv4 | IPv6 |
|---|---|---|---|
| R1 | G0/0 | 192.168.1.1/24 | 2001:DB8:0:1::1/64 |
| R1 | G0/1 | 192.168.2.1/24 | 2001:DB8:0:2::1/64 |
| R1 | G0/2 | 192.168.3.1/24 | 2001:DB8:0:3::1/64 |
| PC1 | F0 | 192.168.1.2/24 | 2001:DB8:0:1::2/64 |
| PC2 | F0 | 192.168.2.2/24 | 2001:DB8:0:2::2/64 |
| PC3 | F0 | 192.168.3.2/24 | 2001:DB8:0:3::2/64 |

---

## Feladat

1. Engedélyezd az **IPv6 routingot** R1-en.
2. Állítsd be a megfelelő **IPv6 címeket** R1 interfészein.
3. Ellenőrizd a konfigurációt. Milyen IPv6 címek vannak az egyes interfészeken?
4. Állítsd be az IPv6 címeket és a helyes **default gatewayt** a PC-ken.
5. Pingelj a PC-k között **IPv4-gyel és IPv6-tal** is.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–2. IPv6 routing és címek

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:0:1::1/64
R1(config-if)# interface g0/1
R1(config-if)# ipv6 address 2001:db8:0:2::1/64
R1(config-if)# interface g0/2
R1(config-if)# ipv6 address 2001:db8:0:3::1/64
```

> `ipv6 unicast-routing` nélkül a router **nem továbbít** IPv6 csomagokat (és nem küld Router Advertisementet).

### 3. Ellenőrzés

```text
R1# show ipv6 interface brief
GigabitEthernet0/0         [up/up]
    FE80::xxxx:xxFF:FExx:xxxx
    2001:DB8:0:1::1
GigabitEthernet0/1         [up/up]
    FE80::...
    2001:DB8:0:2::1
...
```

Minden interfészen **két** IPv6 cím van:
- a kézzel megadott **global unicast** cím,
- egy automatikusan generált **link-local** cím (**FE80::/10**, EUI-64 alapon a MAC-címből).

```text
R1# show ipv6 interface g0/0
```

Itt a **multicast csoportok** is látszanak: FF02::1 (all nodes), FF02::2 (all routers), FF02::1:FFxx:xxxx (solicited-node).

### 4. PC-k

*Desktop → IP Configuration → IPv6 Configuration → Static*

| PC | IPv6 Address | Prefix | Default Gateway |
|---|---|---|---|
| PC1 | 2001:DB8:0:1::2 | 64 | 2001:DB8:0:1::1 |
| PC2 | 2001:DB8:0:2::2 | 64 | 2001:DB8:0:2::1 |
| PC3 | 2001:DB8:0:3::2 | 64 | 2001:DB8:0:3::1 |

> Gatewayként a router **link-local** címe is használható (a valós hálózatokban gyakori), de itt egyszerűbb a global címet megadni.

### 5. Ping

```text
PC1> ping 192.168.2.2
PC1> ping 2001:db8:0:2::2
PC1> ping 2001:db8:0:3::2
```

Mindkét protokollal működik: ez a **dual-stack**.

</details>

---

## Ellenőrzés

```text
R1# show ipv6 interface brief
R1# show ipv6 route
PC1> ipv6config
PC1> ping 2001:db8:0:3::2
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| IPv6 ping nem megy routeren át | `show running-config \| include ipv6 unicast` |
| Rossz alhálózat | `show ipv6 interface brief`, a PC prefixe /64? |

---

## Mit tanultam?

- `ipv6 unicast-routing` kell az IPv6 továbbításhoz.
- Minden IPv6 interfész kap egy **link-local** címet (FE80::/10).
- A dual-stack hálózatban az IPv4 és az IPv6 **párhuzamosan**, egymástól függetlenül működik.

> **Saját jegyzet:** írd ide R1 G0/0 link-local címét, és számold vissza belőle a MAC-címet.

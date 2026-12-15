# Day 32 Lab – IPv6 Configuration Part 2 (EUI-64, link-local, statikus route)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 32 – IPv6 (Part 2)](../README.md) |
| **Lab fájl** | [`Day32_Lab_IPv6_Configuration_Part_2.pkt`](Day32_Lab_IPv6_Configuration_Part_2.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | IPv6 címek **EUI-64**-gyel (előre kiszámolva), IPv6 engedélyezése cím nélkül (csak link-local), és statikus IPv6 route-ok a két LAN között. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day32_Lab_IPv6_Configuration_Part_2.pkt`.
3. Az interfészek fel vannak kapcsolva és van IPv4 címük. Az IPv6-ot neked kell beállítanod.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>::2"] --- SW1["SW1"] -- "G0/1<br/>2001:db8::/64" --- R1["R1"]
    R1 -- "G0/0 ↔ G0/0<br/>csak link-local" --- R2["R2"]
    R2 -- "G0/1<br/>2001:db8:0:1::/64" --- SW2["SW2"] --- PC2["PC2<br/>::2"]
```

| Eszköz | Interfész | MAC-cím | IPv6 |
|---|---|---|---|
| R1 | G0/0 | 0030.F236.4501 | csak link-local (`ipv6 enable`) |
| R1 | G0/1 | 0030.F236.4502 | 2001:db8::/64 + EUI-64 |
| R2 | G0/0 | 0001.63B0.B801 | csak link-local (`ipv6 enable`) |
| R2 | G0/1 | 0001.63B0.B802 | 2001:db8:0:1::/64 + EUI-64 |
| PC1 | F0 | – | 2001:db8::2/64 |
| PC2 | F0 | – | 2001:db8:0:1::2/64 |

> A MAC-címeket a saját fájlodban a `show interfaces g0/1` paranccsal ellenőrizd.

---

## Feladat

1. Állíts be IPv6 címet **EUI-64**-gyel R1 és R2 G0/1 interfészén.
   - **Előtte számold ki**, milyen interface ID-t fog generálni az EUI-64 az egyes interfészeken!
2. Állítsd be a megfelelő IPv6 címet és default gatewayt PC1-en és PC2-n.
3. Engedélyezd az IPv6-ot R1 és R2 **G0/0** interfészén **anélkül**, hogy explicit címet adnál neki.
4. Állíts be **statikus route-okat** R1-en és R2-n, hogy PC1 elérje PC2-t. (Az `ipv6 route ?` paranccsal nézd meg a szintaxist; részletesen a Day 33 tárgyalja.)

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. EUI-64 kiszámolása

Lépések: MAC kettévágása → **FFFE** beszúrása középre → az első bájt **7. bitjének** átfordítása.

**R1 G0/1** – MAC `0030.F236.4502`

```text
0030F2 | 364502
0030:F2FF:FE36:4502       ← FFFE beszúrva
00 = 0000 0000 → 0000 0010 = 02
0230:F2FF:FE36:4502       ← 7. bit átfordítva
Cím: 2001:DB8::230:F2FF:FE36:4502/64
```

**R2 G0/1** – MAC `0001.63B0.B802`

```text
000163 | B0B802
0001:63FF:FEB0:B802
00 → 02
0201:63FF:FEB0:B802
Cím: 2001:DB8:0:1:201:63FF:FEB0:B802/64
```

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/1
R1(config-if)# ipv6 address 2001:db8::/64 eui-64

R2(config)# ipv6 unicast-routing
R2(config)# interface g0/1
R2(config-if)# ipv6 address 2001:db8:0:1::/64 eui-64
```

```text
R1# show ipv6 interface brief
GigabitEthernet0/1         [up/up]
    FE80::230:F2FF:FE36:4502
    2001:DB8::230:F2FF:FE36:4502
```

> A link-local cím interface ID-ja is ugyanez az EUI-64 érték.

### 2. PC-k

| PC | IPv6 | Default gateway |
|---|---|---|
| PC1 | 2001:db8::2/64 | 2001:db8::230:F2FF:FE36:4502 (vagy FE80::230:F2FF:FE36:4502) |
| PC2 | 2001:db8:0:1::2/64 | 2001:db8:0:1:201:63FF:FEB0:B802 (vagy FE80::201:63FF:FEB0:B802) |

### 3. IPv6 cím nélkül

```text
R1(config)# interface g0/0
R1(config-if)# ipv6 enable

R2(config)# interface g0/0
R2(config-if)# ipv6 enable
```

Az `ipv6 enable` csak **link-local** címet generál, global címet nem. A két router a link-local címeken keresztül is tud egymással kommunikálni.

```text
R1 G0/0: FE80::230:F2FF:FE36:4501
R2 G0/0: FE80::201:63FF:FEB0:B801
```

### 4. Statikus route-ok

Link-local next-hop esetén **meg kell adni a kimenő interfészt is** (a link-local cím minden linken ugyanaz lehet, ezért önmagában nem egyértelmű):

```text
R1(config)# ipv6 route 2001:db8:0:1::/64 g0/0 FE80::201:63FF:FEB0:B801
R2(config)# ipv6 route 2001:db8::/64 g0/0 FE80::230:F2FF:FE36:4501
```

```text
PC1> ping 2001:db8:0:1::2
```

</details>

---

## Ellenőrzés

```text
R1# show ipv6 interface brief
R1# show ipv6 route static
R1# show ipv6 neighbors
PC1> ping 2001:db8:0:1::2
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| A route nem kerül be a táblába | Link-local next-hop mellé kell a kimenő interfész |
| A ping nem megy | `ipv6 unicast-routing` mindkét routeren? |

---

## Mit tanultam?

- **EUI-64**: MAC felezése + FFFE + 7. bit átfordítása.
- `ipv6 enable`: csak link-local cím, global cím nélkül.
- Link-local next-hopnál kötelező a **kimenő interfész**.

> **Saját jegyzet:** egyezett az általad kiszámolt EUI-64 cím a routerével?

# Day 18 Lab – Multilayer Switching (Inter-VLAN routing SVI-okkal)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 18 – VLANs (Part 3)](../README.md) · [Day 17 – VLANs (Part 2)](../../17-VLANs_2/README.md) |
| **Lab fájl** | [`Day18_Lab_Multilayer_Switching.pkt`](Day18_Lab_Multilayer_Switching.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | A Day 17 lab ROAS-megoldásának lecserélése: SW2 (Catalyst 3650 multilayer switch) **SVI-okkal** routol a VLAN-ok között, R1 felé pedig egy pont-pont **L3 (routed port)** kapcsolat és default route vezet. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day18_Lab_Multilayer_Switching.pkt`.
3. A kiinduló állapot a Day 17 lab vége (SW2 helyén most egy 3650-es multilayer switch van): a hosztok a jó VLAN-okban, SW1–SW2 trunk, R1–SW2 ROAS.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart TB
    INT(("Internet<br/>1.1.1.1"))
    R1(("R1"))
    SW2["SW2 (3650, L3)"]
    SW1["SW1 (2960)"]
    INT -- "1.1.1.0/24" --- R1
    R1 -- "G0/0 .193 ↔ G1/0/2 .194<br/>10.0.0.192/30" --- SW2
    SW1 -- "G0/1 ↔ G1/0/1 (trunk)" --- SW2
    SW1 --- PC1["PC1 .1 / PC2 .2 (VLAN10)"]
    SW1 --- PC3["PC3 .129 / PC4 .130 (VLAN30)"]
    SW2 -- "G1/0/3" --- PC5["PC5 .65 (VLAN20)"]
    SW2 -- "G1/0/4-5" --- PC6["PC6 .4 / PC7 .3 (VLAN10)"]
```

| VLAN | Alhálózat | SVI cím (gateway) |
|---|---|---|
| 10 | 10.0.0.0/26 | 10.0.0.62 |
| 20 | 10.0.0.64/26 | 10.0.0.126 |
| 30 | 10.0.0.128/26 | 10.0.0.190 |
| – | 10.0.0.192/30 (R1–SW2) | R1 .193, SW2 .194 |

---

## Feladat

1. Cseréld le az R1–SW2 **ROAS** konfigurációt egy pont-pont **Layer 3** kapcsolatra (a diagram IP-címeivel). SW2-n állíts be **default route**-ot, next hop: R1 G0/0.
2. Hozz létre SW2-n **VLAN-onként egy SVI-t**, az alhálózat **utolsó használható** címével.
3. Teszteld az **inter-VLAN** kapcsolatot pingekkel.
4. Teszteld az **internetet**: `ping 1.1.1.1` (R1-en és az Internet routeren a route-ok már készen vannak).

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. R1 – ROAS törlése, L3 link

```text
R1(config)# no interface g0/0.10
R1(config)# no interface g0/0.20
R1(config)# no interface g0/0.30
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.0.193 255.255.255.252
R1(config-if)# no shutdown
```

### 1. SW2 – routed port és default route

```text
SW2(config)# ip routing
SW2(config)# default interface g1/0/2
SW2(config)# interface g1/0/2
SW2(config-if)# no switchport
SW2(config-if)# ip address 10.0.0.194 255.255.255.252
SW2(config-if)# exit
SW2(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.193
```

### 2. SW2 – SVI-ok

```text
SW2(config)# interface vlan10
SW2(config-if)# ip address 10.0.0.62 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# interface vlan20
SW2(config-if)# ip address 10.0.0.126 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# interface vlan30
SW2(config-if)# ip address 10.0.0.190 255.255.255.192
SW2(config-if)# no shutdown
```

> A PC-k gateway-címe (.62 / .126 / .190) nem változik – korábban R1 subinterface-ein volt, most SW2 SVI-jain van.

### 3–4. Teszt

- PC1 (VLAN 10) → PC5 (VLAN 20): a routingot **SW2** végzi, a forgalom nem megy R1-ig.
- PC1 → 1.1.1.1: SW2 default route → R1 → Internet.

</details>

---

## Ellenőrzés

```text
SW2# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Vlan10                 10.0.0.62       YES manual up                    up
Vlan20                 10.0.0.126      YES manual up                    up
Vlan30                 10.0.0.190      YES manual up                    up
GigabitEthernet1/0/2   10.0.0.194      YES manual up                    up

SW2# show ip route
S*   0.0.0.0/0 [1/0] via 10.0.0.193
C    10.0.0.0/26 is directly connected, Vlan10
...
```

| Ha nem megy | Mit nézz meg? |
|---|---|
| Az SVI `down` | Létezik a VLAN SW2-n, van benne aktív port vagy engedélyező trunk? `no shutdown`? |
| VLAN-ok között nincs ping | `ip routing` be van kapcsolva? |
| Az internet nem elérhető | SW2 default route; R1 G0/0 címe és `no shutdown` |
| A VLAN 30 nem megy | SW1 trunkje engedi a 30-at? |

---

## Mit tanultam?

- A **multilayer switch** az SVI-okon keresztül routol – gyorsabb, mint a ROAS egy linkje.
- **`ip routing`** nélkül az L3 switch nem routol.
- A **routed port** (`no switchport`) úgy működik, mint egy routerinterfész.
- Az SVI csak akkor **up/up**, ha a VLAN létezik és aktív port van benne.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

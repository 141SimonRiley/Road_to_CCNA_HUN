# Day 52 Lab – STP & HSRP Synchronization (STP és HSRP összehangolása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 52 – LAN Architectures](../README.md) |
| **Lab fájl** | [`Day52_Lab_STP_HSRP_Synchronization.pkt`](Day52_Lab_STP_HSRP_Synchronization.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Kétszintű (collapsed core / distribution–access) LAN-ban az **HSRP active** router és az **STP root bridge** összehangolása VLAN-onként, terheléselosztással. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day52_Lab_STP_HSRP_Synchronization.pkt`.
3. A VLAN-ok, a trunkok és az SVI-k be vannak állítva. A PC-k gatewayje a **.254** virtuális IP.

---

## Topológia

```mermaid
flowchart TB
    DSW1["DSW1 (3650)<br/>SVI .1"] -- "G1/0/3" --- DSW2["DSW2 (3650)<br/>SVI .2"]
    DSW1 -- "G1/0/1 ↔ G0/1" --- ASW1["ASW1"]
    DSW1 -- "G1/0/2 ↔ G0/2" --- ASW2["ASW2"]
    DSW2 -- "G1/0/2 ↔ G0/2" --- ASW1
    DSW2 -- "G1/0/1 ↔ G0/1" --- ASW2
    ASW1 --- PC1["PC1<br/>VLAN10 10.0.10.10"]
    ASW2 --- PC2["PC2<br/>VLAN20 10.0.20.10"]
```

| VLAN | Alhálózat | DSW1 SVI | DSW2 SVI | VIP |
|---|---|---|---|---|
| 10 | 10.0.10.0/24 | .1 | .2 | **.254** |
| 20 | 10.0.20.0/24 | .1 | .2 | **.254** |

---

## Feladat

Állíts be **HSRP**-t DSW1-en és DSW2-n, és hangold össze az **STP**-vel:

| VLAN | HSRP active + STP root | HSRP standby + STP secondary root |
|---|---|---|
| 10 | **DSW1** | DSW2 |
| 20 | **DSW2** | DSW1 |

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Miért kell összehangolni?

Ha egy VLAN-ban az HSRP active switch **nem** az STP root, az access switchtől a gateway felé menő forgalom **kerülőúton** (a másik distribution switchen és a köztük lévő linken át) jut el az active routerhez, mert az STP a közvetlen linket blokkolja. Ha a kettő ugyanaz a switch, a forgalom a legrövidebb úton megy. VLAN-onként váltogatva a két switch között **terheléselosztás** is van.

### STP

```text
DSW1(config)# spanning-tree vlan 10 root primary
DSW1(config)# spanning-tree vlan 20 root secondary

DSW2(config)# spanning-tree vlan 20 root primary
DSW2(config)# spanning-tree vlan 10 root secondary
```

> A `root primary` 24576-ra (vagy a jelenlegi root alá), a `root secondary` 28672-re állítja a priority-t. Kézzel is megadható: `spanning-tree vlan 10 priority 0`.

### HSRP

```text
DSW1(config)# interface vlan 10
DSW1(config-if)# standby version 2
DSW1(config-if)# standby 10 ip 10.0.10.254
DSW1(config-if)# standby 10 priority 200
DSW1(config-if)# standby 10 preempt
DSW1(config)# interface vlan 20
DSW1(config-if)# standby version 2
DSW1(config-if)# standby 20 ip 10.0.20.254
DSW1(config-if)# standby 20 priority 50
DSW1(config-if)# standby 20 preempt

DSW2(config)# interface vlan 10
DSW2(config-if)# standby version 2
DSW2(config-if)# standby 10 ip 10.0.10.254
DSW2(config-if)# standby 10 priority 50
DSW2(config-if)# standby 10 preempt
DSW2(config)# interface vlan 20
DSW2(config-if)# standby version 2
DSW2(config-if)# standby 20 ip 10.0.20.254
DSW2(config-if)# standby 20 priority 200
DSW2(config-if)# standby 20 preempt
```

> A Packet Tracer 3650-esein lehet, hogy `ip routing` is kell, ha a két VLAN közti routingot is ki akarod próbálni (`DSW1(config)# ip routing`).

### Teszt

```text
PC1> tracert 10.0.20.10
```

PC1 forgalma ASW1-ről **közvetlenül DSW1-re** megy (root és active a VLAN 10-ben).

</details>

---

## Ellenőrzés

```text
DSW1# show standby brief
DSW1# show spanning-tree vlan 10
DSW2# show spanning-tree vlan 20
ASW1# show spanning-tree vlan 10      ← a root port DSW1 felé néz?
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Rossz switch az active | Priority és `preempt` mindkét oldalon? |
| Az access switch root portja rossz irányba néz | `show spanning-tree vlan X` – melyik a root bridge? |

---

## Mit tanultam?

- Kétszintű LAN: **access** (végpontok) és **distribution** (gateway, L3) réteg; nagyobb hálózatban **core** réteg is van.
- Az **HSRP active** és az **STP root** legyen ugyanaz a switch VLAN-onként.
- VLAN-onként eltérő root/active → **terheléselosztás** a két distribution switch között.

> **Saját jegyzet:** melyik ASW port lett blokkolt a VLAN 10-ben és a VLAN 20-ban?

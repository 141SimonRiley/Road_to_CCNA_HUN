# Day 23 Lab – EtherChannel

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 23 – EtherChannel](../README.md) |
| **Lab fájl** | [`Day23_Lab_EtherChannel.pkt`](Day23_Lab_EtherChannel.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | LACP és PAgP Layer 2 EtherChannel trunk, statikus Layer 3 EtherChannel beállítása, statikus routing a multilayer switchek között, valamint a load-balancing módszer vizsgálata és módosítása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day23_Lab_EtherChannel.pkt`.
3. A PC-k és SRV1 IP-címei, valamint a DSW-k SVI-jai (Vlan1) már be vannak állítva.
4. Haladj a feladatok sorrendjében, és minden lépés után ellenőrizz (`show etherchannel summary`).

---

## Topológia

```mermaid
flowchart TB
    PC1["PC1<br/>172.16.1.1"] --- ASW1
    PC2["PC2<br/>172.16.1.2"] --- ASW1
    ASW1["ASW1 (2960)"] == "G0/1–2 ↔ G1/0/3–4<br/>LACP, L2 trunk" === DSW1
    DSW1["DSW1 (3650)<br/>Vlan1 172.16.1.254"] == "G1/0/1–2 ↔ G1/0/1–2<br/>static (on), L3<br/>10.0.0.0/30" === DSW2
    DSW2["DSW2 (3650)<br/>Vlan1 172.16.2.254"] == "G1/0/3–4 ↔ G0/1–2<br/>PAgP, L2 trunk" === ASW2["ASW2 (2960)"]
    ASW2 --- SRV1["SRV1<br/>172.16.2.1"]
```

| Kapcsolat | Típus | Protokoll | IP |
|---|---|---|---|
| ASW1 G0/1–2 ↔ DSW1 G1/0/3–4 | Layer 2, trunk | LACP | – |
| ASW2 G0/1–2 ↔ DSW2 G1/0/3–4 | Layer 2, trunk | PAgP | – |
| DSW1 G1/0/1–2 ↔ DSW2 G1/0/1–2 | Layer 3 | statikus (`on`) | DSW1 10.0.0.1/30, DSW2 10.0.0.2/30 |

---

## Feladat

1. Állíts be **LACP** EtherChannelt ASW1 és DSW1 között, **trunk**ként.
2. Állíts be **PAgP** EtherChannelt ASW2 és DSW2 között, **trunk**ként.
3. Állíts be **statikus Layer 3** EtherChannelt DSW1 és DSW2 között (10.0.0.0/30).
4. Engedélyezd a routingot a DSW-ken, és állíts be **statikus route**-okat, hogy PC1/PC2 elérje SRV1-et.
5. Nézd meg, milyen **load-balancing** módszert használnak a switchek, majd állítsd mindegyiken **src-dst-ip**-re.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. LACP – ASW1 ↔ DSW1

```text
ASW1(config)# interface range g0/1 - 2
ASW1(config-if-range)# channel-group 1 mode active
ASW1(config-if-range)# exit
ASW1(config)# interface port-channel 1
ASW1(config-if)# switchport mode trunk

DSW1(config)# interface range g1/0/3 - 4
DSW1(config-if-range)# channel-group 1 mode active
DSW1(config-if-range)# exit
DSW1(config)# interface port-channel 1
DSW1(config-if)# switchport trunk encapsulation dot1q
DSW1(config-if)# switchport mode trunk
```

> A 3650 (multilayer switch) támogatja az ISL-t is, ezért a `switchport mode trunk` előtt meg kell adni az **encapsulation**t. A 2960 csak dot1q-t ismer.
> LACP: `active`/`passive` – legalább az egyik oldal legyen `active`.

### 2. PAgP – ASW2 ↔ DSW2

```text
ASW2(config)# interface range g0/1 - 2
ASW2(config-if-range)# channel-group 1 mode desirable
ASW2(config-if-range)# exit
ASW2(config)# interface port-channel 1
ASW2(config-if)# switchport mode trunk

DSW2(config)# interface range g1/0/3 - 4
DSW2(config-if-range)# channel-group 1 mode desirable
DSW2(config-if-range)# exit
DSW2(config)# interface port-channel 1
DSW2(config-if)# switchport trunk encapsulation dot1q
DSW2(config-if)# switchport mode trunk
```

> PAgP: `desirable`/`auto` – legalább az egyik oldal legyen `desirable`.

### 3. Statikus Layer 3 EtherChannel – DSW1 ↔ DSW2

```text
DSW1(config)# interface range g1/0/1 - 2
DSW1(config-if-range)# no switchport
DSW1(config-if-range)# channel-group 2 mode on
DSW1(config-if-range)# exit
DSW1(config)# interface port-channel 2
DSW1(config-if)# ip address 10.0.0.1 255.255.255.252

DSW2(config)# interface range g1/0/1 - 2
DSW2(config-if-range)# no switchport
DSW2(config-if-range)# channel-group 2 mode on
DSW2(config-if-range)# exit
DSW2(config)# interface port-channel 2
DSW2(config-if)# ip address 10.0.0.2 255.255.255.252
```

> A `no switchport` **a tagportokon, a `channel-group` előtt** kell, így a port-channel is routed (L3) interfész lesz. Az IP-cím a **port-channel** interfészre kerül.

### 4. Routing

```text
DSW1(config)# ip routing
DSW1(config)# ip route 172.16.2.0 255.255.255.0 10.0.0.2

DSW2(config)# ip routing
DSW2(config)# ip route 172.16.1.0 255.255.255.0 10.0.0.1
```

### 5. Load-balancing

```text
ASW1# show etherchannel load-balance
EtherChannel Load-Balancing Operational State (src-mac):
...
DSW1# show etherchannel load-balance
```

Az alapértelmezés modellfüggő (2960: tipikusan **src-mac**; a 3650-en is nézd meg a parancs kimenetét). Beállítás mind a 4 switchen:

```text
ASW1(config)# port-channel load-balance src-dst-ip
DSW1(config)# port-channel load-balance src-dst-ip
DSW2(config)# port-channel load-balance src-dst-ip
ASW2(config)# port-channel load-balance src-dst-ip
```

> Ez **globális** parancs, nem interfész szintű: a switch összes EtherChanneljére érvényes.

</details>

---

## Ellenőrzés

```text
DSW1# show etherchannel summary
Flags:  D - down        P - in port-channel
        S - Layer2      R - Layer3      U - in use
...
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Gig1/0/3(P) Gig1/0/4(P)
2      Po2(RU)            -     Gig1/0/1(P) Gig1/0/2(P)

DSW1# show interfaces trunk
DSW1# show ip route
PC1> ping 172.16.2.1
```

| Ha nem megy… | Valószínű ok |
|---|---|
| Po1 `(SD)` vagy a portok `(I)`/`(s)` | Mode-eltérés (pl. LACP az egyik, PAgP a másik oldalon), vagy eltérő tagport-beállítás |
| `switchport mode trunk` hibát ad a 3650-en | Hiányzik a `switchport trunk encapsulation dot1q` |
| Po2 `(SU)` jelenik meg `(RU)` helyett | A `no switchport` nem került be a tagportokra |
| A ping nem megy SRV1-re | Hiányzik az `ip routing` vagy a statikus route valamelyik oldalon |

---

## Mit tanultam?

- LACP: `active`/`passive`; PAgP: `desirable`/`auto`; statikus: `on` (csak `on`–`on` működik).
- A trunk beállítást a **port-channel** interfészen végzem, ez öröklődik a tagportokra.
- Layer 3 EtherChannel: `no switchport` a tagportokon, IP-cím a port-channelen.
- `port-channel load-balance` globális parancs; `show etherchannel load-balance` mutatja az aktuális módszert.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

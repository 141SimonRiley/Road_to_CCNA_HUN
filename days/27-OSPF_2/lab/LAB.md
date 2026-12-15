# Day 27 Lab – OSPF Part 2

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 27 – OSPF (Part 2)](../README.md) |
| **Lab fájl** | [`Day27_Lab_OSPF_Part_2.pkt`](Day27_Lab_OSPF_Part_2.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 35–45 perc |
| **Cél** | OSPF engedélyezése **közvetlenül az interfészeken** (`ip ospf ... area`), a **reference bandwidth** módosítása a költségek finomításához, ASBR default route, valamint az OSPF Hello üzenet mezőinek vizsgálata Simulation módban. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day27_Lab_OSPF_Part_2.pkt`.
3. A topológia ugyanaz, mint a [Day 26 labban](../../26-OSPF_1/lab/LAB.md). ISPR1-et nem kell beállítani.
4. A 7. feladathoz használd a **Simulation** módot (jobb alsó sarok), szűrőként csak az **OSPF**-et hagyd bekapcsolva.

---

## Topológia

```mermaid
flowchart LR
    ISP["ISPR1<br/>203.0.113.2"] -- "203.0.113.0/30" --- R1
    R1["R1<br/>Lo0 1.1.1.1/32<br/>G3/0 .1"] -- "G0/0 ↔ G0/0 (Gi)<br/>10.0.12.0/30" --- R2["R2<br/>Lo0 2.2.2.2/32"]
    R1 -- "F1/0 ↔ F1/0 (Fa)<br/>10.0.13.0/30" --- R3["R3<br/>Lo0 3.3.3.3/32"]
    R2 -- "F1/0 ↔ F1/0 (Fa)<br/>10.0.24.0/30" --- R4["R4<br/>Lo0 4.4.4.4/32"]
    R3 -- "F2/0 ↔ F2/0 (Fa)<br/>10.0.34.0/30" --- R4
    R4 -- "G0/0 .254" --- PC1["PC1<br/>192.168.4.0/24"]
```

---

## Feladat

1. Állítsd be a **hostname**-eket és **IP-címeket**, kapcsold be az interfészeket.
2. Hozz létre **loopback** interfészt minden routeren (1.1.1.1/32, 2.2.2.2/32, …).
3. Engedélyezd az OSPF-et **közvetlenül az interfészeken**. Állíts be passive interfészeket.
4. Állítsd be a **reference bandwidth**-öt minden routeren úgy, hogy a FastEthernet költsége **100** legyen.
5. Állítsd be R1-et **ASBR**-ként, amely default route-ot hirdet.
6. Nézd meg R4 routing tábláját. Milyen default route(ok) kerültek be?
7. Simulation módban nézz meg egy **OSPF Hello** üzenetet. Milyen mezőket tartalmaz?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 3. OSPF az interfészeken (R1 példa)

```text
R1(config)# interface range g0/0 , f1/0 , loopback0
R1(config-if-range)# ip ospf 1 area 0
R1(config-if-range)# exit
R1(config)# router ospf 1
R1(config-router)# passive-interface loopback0
```

| Router | `ip ospf 1 area 0` interfészek | Passive |
|---|---|---|
| R1 | G0/0, F1/0, Lo0 (**G3/0 nem!**) | Lo0 |
| R2 | G0/0, F1/0, Lo0 | Lo0 |
| R3 | F1/0, F2/0, Lo0 | Lo0 |
| R4 | F1/0, F2/0, G0/0, Lo0 | Lo0, G0/0 |

### 4. Reference bandwidth

Költség = reference bandwidth / interfész sávszélesség. Fa (100 Mbps) = 100 → reference = **10 000 Mbps**.

```text
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 10000
```

Mind a **4 routeren** ugyanígy (különben a költségszámítás inkonzisztens). Eredmény: FastEthernet = **100**, GigabitEthernet = **10**, loopback = 1.

### 5. ASBR

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# router ospf 1
R1(config-router)# default-information originate
```

### 6. R4 default route-jai

Most már csak **egy** `O*E2` route van, **R2-n át**:

| Út R4-től R1-ig | Költség |
|---|---|
| R4 → R2 (Fa 100) → R1 (Gi 10) | **110** |
| R4 → R3 (Fa 100) → R1 (Fa 100) | 200 |

```text
R4# show ip route ospf
O*E2 0.0.0.0/0 [110/1] via 10.0.24.1, FastEthernet1/0
```

> Az E2 route metrikája a routing táblában továbbra is 1 (külső költség), de a router a **forward metric**-et (az ASBR-ig vezető belső költséget) is figyelembe veszi az utak közti döntésben – ezért nincs ECMP.

### 7. OSPF Hello mezők

- **Router ID**
- **Area ID**
- **Network Mask**
- **Hello Interval** és **Router Dead Interval**
- **Router Priority**
- **Designated Router (DR)** és **Backup Designated Router (BDR)**
- **Active Neighbor** lista (a látott szomszédok RID-jei)
- Options, Authentication type/data (az OSPF headerben)

A Hello a **224.0.0.5** (AllSPFRouters) multicast címre megy, IP protocol **89**.

</details>

---

## Ellenőrzés

```text
R1# show ip ospf interface brief
Interface    PID   Area   IP Address/Mask    Cost  State Nbrs F/C
Lo0          1     0      1.1.1.1/32         1     LOOP  0/0
Fa1/0        1     0      10.0.13.1/30       100   DR    1/1
Gi0/0        1     0      10.0.12.1/30       10    DR    1/1

R1# show ip protocols
R4# show ip route
```

| Ha nem megy… | Valószínű ok |
|---|---|
| Fa költsége nem 100 | Nem minden routeren 10000 a reference bandwidth |
| `% OSPF: Reference bandwidth is changed` figyelmeztetés | Normális – emlékeztet, hogy minden routeren állítsd át |
| R4-en két default route | A reference bandwidth nincs átállítva, így minden link költsége 1 |

---

## Mit tanultam?

- `ip ospf <process> area <n>` interfész szinten – nem kell `network` parancs.
- `auto-cost reference-bandwidth <Mbps>` – minden routeren azonosan.
- A Hello sok paramétere (area, hello/dead, mask stb.) **egyezésen** múlik a szomszédsághoz.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

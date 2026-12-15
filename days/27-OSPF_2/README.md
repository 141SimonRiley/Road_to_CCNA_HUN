# Day 27 – OSPF, Part 2 (OSPF, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 27 |
| **Témakör** | IP Connectivity – OSPFv2 (cost, szomszédság) |
| **Forrás** | [Day 27 – OSPF Part 2](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni az OSPF cost számítását és módosítását (reference bandwidth, `ip ospf cost`, `bandwidth`), az OSPF szomszédság kialakulását és állapotait (Down, Init, 2-way, Exstart, Exchange, Loading, Full), az OSPF üzenettípusokat, a legfontosabb `show` parancsokat, valamint az interfész-szintű OSPF-konfigurációt és a `passive-interface default` használatát. |

> **Videó fejezetei:** Introduction · Things we'll cover · OSPF Cost · Changing the reference bandwidth · OSPF Cost (cont.) · OSPF Cost summary · OSPF Neighbors · Neighbor states (Down, Init, 2-way, Exstart, Exchange, Loading, Full) · OSPF Neighbors summary · OSPF Message types chart · OSPF 'show' commands · OSPF Configuration (cont.) · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 27 Lab – OSPF Part 2](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [OSPF Cost – OSPF költség](#1-ospf-cost--ospf-költség)
2. [Changing the reference bandwidth – A referencia-sávszélesség módosítása](#2-changing-the-reference-bandwidth--a-referencia-sávszélesség-módosítása)
3. [Changing the cost – A költség kézi módosítása](#3-changing-the-cost--a-költség-kézi-módosítása)
4. [OSPF Neighbors – Szomszédság](#4-ospf-neighbors--szomszédság)
5. [Neighbor states – Szomszédsági állapotok](#5-neighbor-states--szomszédsági-állapotok)
6. [OSPF Message types – Üzenettípusok](#6-ospf-message-types--üzenettípusok)
7. [OSPF 'show' commands – Ellenőrző parancsok](#7-ospf-show-commands--ellenőrző-parancsok)
8. [OSPF Configuration (cont.) – Interfész-szintű konfiguráció](#8-ospf-configuration-cont--interfész-szintű-konfiguráció)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – OSPF hibakeresés](#10-network-engineer-szempont--ospf-hibakeresés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. OSPF Cost – OSPF költség

```text
  Cost = Reference bandwidth / Interface bandwidth
  Alapértelmezett reference bandwidth = 100 Mbps
```

| Interfész | Számítás | Cost |
|---|---|---|
| 10 Mbps Ethernet | 100 / 10 | **10** |
| FastEthernet (100 Mbps) | 100 / 100 | **1** |
| GigabitEthernet (1000 Mbps) | 100 / 1000 = 0,1 → | **1** |
| 10 GigabitEthernet | 100 / 10 000 → | **1** |
| Loopback | – | **1** |

> **Az 1-nél kisebb érték 1 lesz.** Alapbeállításon tehát a FastEthernet, a GigabitEthernet és a 10G **egyforma** költségű – az OSPF nem tudja megkülönböztetni őket!

### Az útvonal költsége

Az útvonal költsége = a cél felé vezető úton lévő **kimenő** interfészek költségeinek **összege** (a célhálózat interfészét is beleértve).

```text
  R1 ──(G0/0 cost 1)──► R2 ──(G1/0 cost 1)──► R4 ──(G2/0 cost 1)──► 192.168.4.0/24
  Összköltség: 1 + 1 + 1 = 3        → O 192.168.4.0/24 [110/3]
```

---

## 2. Changing the reference bandwidth – A referencia-sávszélesség módosítása

```text
R1(config-router)# auto-cost reference-bandwidth ?
  <1-4294967>  The reference bandwidth in terms of Mbits per second
R1(config-router)# auto-cost reference-bandwidth 100000
% OSPF: Reference bandwidth is changed.
        Please ensure reference bandwidth is consistent across all routers.
```

| Reference bandwidth | FastEthernet | GigabitEthernet | 10G | 100G |
|---|---|---|---|---|
| 100 Mbps (alap) | 1 | 1 | 1 | 1 |
| **100 000 Mbps** | 1000 | 100 | 10 | 1 |

> Az értéket **Mbps-ban** kell megadni, és a hálózat **minden** routerén **ugyanazt** kell beállítani. Ajánlott a legnagyobb sávszélességű linknél nagyobbra állítani.

---

## 3. Changing the cost – A költség kézi módosítása

| Módszer | Parancs | Megjegyzés |
|---|---|---|
| Közvetlenül | `ip ospf cost <1–65535>` (interfész) | A legegyszerűbb, felülír mindent |
| Reference bandwidth | `auto-cost reference-bandwidth <Mbps>` | Az egész routerre, minden interfészre |
| Interfész bandwidth | `bandwidth <kbps>` (interfész) | A költség ebből számolódik; **nem** változtatja a tényleges sebességet! Más protokollokat is befolyásol (EIGRP, QoS) → nem ajánlott |

```text
R1(config)# interface g0/0
R1(config-if)# ip ospf cost 100
R1(config-if)# bandwidth 1000000      ← kbps-ban! (= 1 Gbps)
```

> A `bandwidth` csak az OSPF/EIGRP számításhoz használt érték, a tényleges sebességet a `speed` parancs állítja (Day 9).

---

## 4. OSPF Neighbors – Szomszédság

- Az OSPF-et bekapcsolva az interfészen a router **Hello** üzeneteket küld a **224.0.0.5** multicast címre (minden OSPF router).
- Hello időzítő: **10 mp** (broadcast és point-to-point hálózaton); **dead** időzítő: **40 mp** (4 × hello) – ha ennyi ideig nem jön Hello, a szomszédot elveszettnek tekinti.
- A szomszédság kialakulásához bizonyos paraméterek egyezése szükséges (Day 28).

---

## 5. Neighbor states – Szomszédsági állapotok

```mermaid
sequenceDiagram
    participant R1 as R1 (RID 1.1.1.1)
    participant R2 as R2 (RID 2.2.2.2)
    Note over R1,R2: Down
    R1->>R2: Hello (Neighbor list: üres)
    Note over R2: Init
    R2->>R1: Hello (Neighbor list: 1.1.1.1)
    Note over R1: 2-way
    R1->>R2: Hello (Neighbor list: 2.2.2.2)
    Note over R2: 2-way
    Note over R1,R2: Exstart – master/slave (magasabb RID = master)
    R2->>R1: DBD (LSDB-összefoglaló)
    R1->>R2: DBD
    Note over R1,R2: Exchange
    R1->>R2: LSR (hiányzó LSA-k kérése)
    R2->>R1: LSU (a kért LSA-k)
    R1->>R2: LSAck
    Note over R1,R2: Loading → Full
```

| Állapot | Mi történik? |
|---|---|
| **Down** | Még nem érkezett Hello a szomszédtól (vagy elveszett) |
| **Init** | Hello érkezett, de abban **nincs benne a saját RID** |
| **2-way** | Mindkét router látja a saját RID-jét a másik Hello-jában – kétirányú kapcsolat. Broadcast hálózaton itt történik a **DR/BDR választás** (Day 28) |
| **Exstart** | Master/slave szerep eldöntése a DBD-cseréhez (**magasabb RID = master**) |
| **Exchange** | **DBD**-k cseréje (az LSDB tartalomjegyzéke) |
| **Loading** | **LSR**-rel kéri a hiányzó LSA-kat, **LSU**-ban kapja meg, **LSAck**-kel nyugtáz |
| **Full** | Az LSDB-k szinkronban vannak – **teljes szomszédság** (adjacency) |

> Teljes szomszédság után a routerek továbbra is 10 mp-enként Hello-t küldenek, és változás esetén LSU-val frissítenek.

---

## 6. OSPF Message types – Üzenettípusok

| Típus | Név | Szerep |
|---|---|---|
| **1** | **Hello** | Szomszédok felfedezése és fenntartása |
| **2** | **DBD** (Database Description) | Az LSDB LSA-inak listája (összefoglaló) |
| **3** | **LSR** (Link State Request) | Konkrét LSA-k kérése |
| **4** | **LSU** (Link State Update) | Konkrét LSA-k küldése |
| **5** | **LSAck** (Link State Acknowledgment) | Az LSU nyugtázása |

---

## 7. OSPF 'show' commands – Ellenőrző parancsok

```text
R1# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/DR         00:00:35    10.0.12.2       GigabitEthernet0/0
3.3.3.3           1   FULL/BDR        00:00:32    10.0.13.3       GigabitEthernet1/0

R1# show ip ospf interface brief
Interface    PID   Area            IP Address/Mask    Cost  State Nbrs F/C
Gi2/0        1     0               172.16.1.14/28     1     DR    0/0
Gi1/0        1     0               10.0.13.1/30       1     DROTH 1/1
Gi0/0        1     0               10.0.12.1/30       1     BDR   1/1

R1# show ip ospf interface g0/0
GigabitEthernet0/0 is up, line protocol is up
  Internet Address 10.0.12.1/30, Area 0, Attached via Network Statement
  Process ID 1, Router ID 1.1.1.1, Network Type BROADCAST, Cost: 1
  Transmit Delay is 1 sec, State BDR, Priority 1
  Designated Router (ID) 2.2.2.2, Interface address 10.0.12.2
  Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5
  ...
```

| Parancs | Mit mutat? |
|---|---|
| `show ip ospf neighbor` | Szomszédok RID-je, állapota (FULL/DR…), dead timer |
| `show ip ospf interface brief` | OSPF interfészek, area, cost, szerep, szomszédok száma |
| `show ip ospf interface <if>` | Network type, cost, időzítők, DR/BDR |
| `show ip ospf database` | Az LSDB (LSA-k) |
| `show ip route ospf` | Csak az OSPF útvonalak |

---

## 8. OSPF Configuration (cont.) – Interfész-szintű konfiguráció

A `network` parancs helyett az OSPF **közvetlenül az interfészen** is bekapcsolható:

```text
R1(config)# interface g0/0
R1(config-if)# ip ospf 1 area 0
```

### `passive-interface default`

```text
R1(config)# router ospf 1
R1(config-router)# passive-interface default          ← minden interfész passzív
R1(config-router)# no passive-interface g0/0          ← csak ahol szomszéd kell
R1(config-router)# no passive-interface g1/0
```

> `show ip protocols` kimenetében interfész-szintű aktiválásnál „Routing on Interfaces Configured Explicitly” jelenik meg a „Routing for Networks” mellett.

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

A reference bandwidth 10 000 Mbps. Mennyi egy GigabitEthernet és egy FastEthernet interfész költsége?

<details><summary>Megoldás</summary>

**Gi: 10** (10 000 / 1000), **Fa: 100** (10 000 / 100).

</details>

### Quiz 2

Egy OSPF szomszéd `INIT` állapotban ragadt. Mit jelent?

<details><summary>Megoldás</summary>

A router kap Hello-t a szomszédtól, de abban **nincs benne a saját RID-je** – a szomszéd nem kapja meg a mi Hello-inkat (pl. egyirányú probléma vagy szűrés).

</details>

### Quiz 3

Melyik üzenettípusban kéri a router a hiányzó LSA-kat, és melyikben kapja meg őket?

<details><summary>Megoldás</summary>

Kérés: **LSR** (type 3), válasz: **LSU** (type 4), nyugta: **LSAck** (type 5).

</details>

### Quiz 4

R1 (RID 1.1.1.1) és R2 (RID 2.2.2.2) Exstart állapotban vannak. Ki lesz a master?

<details><summary>Megoldás</summary>

**R2** – a magasabb RID lesz a master.

</details>

### Quiz 5

Mennyi ideig vár alapból egy OSPF router (broadcast hálózaton), mielőtt elveszettnek tekinti a szomszédját?

<details><summary>Megoldás</summary>

**40 mp** (dead timer = 4 × 10 mp hello).

</details>

---

## 10. Network Engineer szempont – OSPF hibakeresés

- Modern hálózatban **mindig** állítsd át a reference bandwidth-et (pl. `auto-cost reference-bandwidth 100000`) – **minden** routeren ugyanarra.
- A költséget inkább `ip ospf cost`-tal hangold, ne a `bandwidth` paranccsal.
- Hibakeresési sorrend: `show ip ospf interface brief` (fut-e az OSPF a jó area-ban) → `show ip ospf neighbor` (milyen állapotban) → `show ip route ospf`.
- Ha egy szomszéd **Exstart/Exchange**-ben ragad: gyakran **MTU** eltérés (Day 28).
- `passive-interface default` biztonságosabb: csak a kifejezetten engedélyezett interfészeken alakulhat ki szomszédság.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Cost | Reference BW / interfész BW; alap ref. 100 Mbps; < 1 → 1 |
| `auto-cost reference-bandwidth` | Mbps-ban, minden routeren azonos |
| `ip ospf cost` | Közvetlen beállítás |
| `bandwidth` | kbps, nem változtat sebességet |
| Út költsége | Kimenő interfészek költségeinek összege |
| Hello / Dead | 10 / 40 mp, 224.0.0.5 |
| Állapotok | Down → Init → 2-way → Exstart → Exchange → Loading → Full |
| Master | Magasabb RID |
| Üzenetek | 1 Hello, 2 DBD, 3 LSR, 4 LSU, 5 LSAck |
| Interfész-szintű | `ip ospf <pid> area <a>` |
| `passive-interface default` | Minden passzív, `no passive-interface` a kivételekre |

### Legfontosabb megjegyzendő ismeretek

- Alapbeállításon a Fa, Gi, 10G költsége egyaránt **1** – a reference bandwidth-et érdemes növelni.
- A szomszédsági állapotokat **sorrendben** és jelentésükkel együtt tudni kell.
- Az öt OSPF üzenettípust számmal együtt kell tudni.

> **Kapcsolódó későbbi tananyag:** Day 28 – OSPF Part 3 (network típusok, DR/BDR, szomszédsági feltételek, LSA típusok) · Day 31–33 – IPv6 (OSPFv3).

> 🧪 **Gyakorold:** [Day 27 Lab – OSPF Part 2](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Alapértelmezett reference bandwidth mellett mennyi egy 10 Gbps-os interfész OSPF költsége?
- A) 0,01
- B) 1
- C) 10
- D) 100

<details><summary>Megoldás</summary>

**B) 1** – az 1-nél kisebb értéket 1-re kerekíti.

</details>

**2.** Melyik állapotban történik a DR/BDR választás?
- A) Init
- B) 2-way
- C) Exstart
- D) Full

<details><summary>Megoldás</summary>

**B) 2-way.**

</details>

**3.** Melyik OSPF üzenettípus tartalmazza az LSDB összefoglalóját?
- A) Hello
- B) DBD
- C) LSR
- D) LSAck

<details><summary>Megoldás</summary>

**B) DBD** (type 2).

</details>

**4.** Milyen mértékegységben kell megadni az `auto-cost reference-bandwidth` értékét?
- A) bps
- B) kbps
- C) Mbps
- D) Gbps

<details><summary>Megoldás</summary>

**C) Mbps.** (A `bandwidth` interfészparancs viszont kbps-ban van!)

</details>

**5.** Melyik paranccsal kapcsolod be az OSPF 1-es folyamatot area 0-ban közvetlenül egy interfészen?
- A) `ospf 1 area 0`
- B) `ip ospf 1 area 0`
- C) `network area 0`
- D) `router ospf 1 area 0`

<details><summary>Megoldás</summary>

**B) `ip ospf 1 area 0`.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 26 – OSPF, Part 1 (OSPF, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 26 |
| **Témakör** | IP Connectivity – OSPFv2 (single area) |
| **Forrás** | [Day 26 – OSPF Part 1](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a link state protokollok működését, az OSPF alapjait (LSA, LSDB, SPF, LSA flooding), az OSPF területeket (area, backbone, ABR, ASBR, intra-/inter-area route) és szabályaikat, valamint az OSPF alapkonfigurációját (`router ospf`, `network … area`, `passive-interface`, default route hirdetése, `show ip protocols`, router ID). |

> **Videó fejezetei:** Introduction · Things we'll cover · Review – Types of Dynamic Routing Protocols · Review – How Link State Protocols work · OSPF intro · LSA Flooding · Basic Process of OSPF · OSPF Areas · OSPF Area Rules · Basic OSPF Configuration · passive-interface command · advertise a default route into OSPF · show ip protocols · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 26 Lab – OSPF Part 1](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Review – Link State protokollok](#1-review--link-state-protokollok)
2. [OSPF intro – Mi az OSPF?](#2-ospf-intro--mi-az-ospf)
3. [LSA Flooding – Az LSA-k terjesztése](#3-lsa-flooding--az-lsa-k-terjesztése)
4. [Basic Process of OSPF – Az OSPF három lépése](#4-basic-process-of-ospf--az-ospf-három-lépése)
5. [OSPF Areas – Területek](#5-ospf-areas--területek)
6. [OSPF Area Rules – Területszabályok](#6-ospf-area-rules--területszabályok)
7. [Basic OSPF Configuration – Alapkonfiguráció](#7-basic-ospf-configuration--alapkonfiguráció)
8. [passive-interface & default route – Passzív interfész, default route](#8-passive-interface--default-route--passzív-interfész-default-route)
9. [show ip protocols & Router ID](#9-show-ip-protocols--router-id)
10. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#10-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – OSPF tervezés](#11-network-engineer-szempont--ospf-tervezés)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Review – Link State protokollok

| Típus | Protokollok | Működés |
|---|---|---|
| Distance Vector | RIP, EIGRP | A szomszédoktól hallott útvonalak + metrika („routing by rumor”) |
| **Link State** | **OSPF**, IS-IS | Minden router a **saját linkjeiről** hirdet; mindenki felépíti a **teljes térképet**, és maga számolja ki a legjobb utakat |

---

## 2. OSPF intro – Mi az OSPF?

| Jellemző | Részlet |
|---|---|
| Teljes név | **Open Shortest Path First** |
| Algoritmus | **Dijkstra** (SPF – Shortest Path First) |
| Szabvány | Nyílt szabvány, minden gyártó támogatja |
| Verziók | OSPFv1 (elavult) · **OSPFv2** (IPv4) · **OSPFv3** (IPv6, de IPv4-re is képes) |
| Metrika | **Cost** (Day 27) |
| AD | **110** |

### Alapfogalmak

| Fogalom | Jelentés |
|---|---|
| **LSA** (Link State Advertisement) | Egy router hirdetése a saját linkjeiről (interfészeiről) |
| **LSDB** (Link State Database) | Az összes LSA gyűjteménye = a hálózat térképe |
| **SPF** | A Dijkstra-algoritmus, amely az LSDB-ből kiszámolja a legjobb utakat |

---

## 3. LSA Flooding – Az LSA-k terjesztése

- A routerek az LSA-kat **elárasztással (flooding)** terjesztik: minden router továbbadja a szomszédainak, amíg az area **összes** routere meg nem kapja.
- Az eredmény: egy area-n belül **minden routernek azonos az LSDB-je**.
- Minden LSA-nak van egy **aging timer**-e (**30 perc**); lejárat előtt a létrehozó router **újrahirdeti** (refresh).

```mermaid
flowchart LR
    R1["R1<br/>LSA: 'G0/0 10.0.12.0/30, G1/0 10.0.13.0/30'"] -- "flood" --> R2["R2"]
    R1 -- "flood" --> R3["R3"]
    R2 -- "flood tovább" --> R4["R4"]
    R3 -- "flood tovább" --> R4
```

---

## 4. Basic Process of OSPF – Az OSPF három lépése

1. **Szomszédság kialakítása** – a routerek Hello üzenetekkel felfedezik egymást (Day 27).
2. **LSA-k cseréje** – a szomszédok kicserélik az LSDB-jüket (flooding).
3. **Útvonalszámítás** – mindegyik router SPF-et futtat, és a legjobb utakat a routing táblába teszi.

---

## 5. OSPF Areas – Területek

Egy nagy hálózatban egyetlen LSDB túl nagy lenne: sok memória, és minden változás az **összes** routeren újra SPF-et indítana. Ezért az OSPF **area**-kat (területeket) használ.

| Fogalom | Jelentés |
|---|---|
| **Area** | Routerek és linkek csoportja, amelyek **ugyanazt az LSDB-t** használják |
| **Backbone area (area 0)** | A központi terület; minden más area-nak ehhez kell kapcsolódnia |
| **Internal router** | Minden interfésze **egy** area-ban van |
| **ABR** (Area Border Router) | Interfészei **több** area-ban vannak; area-nként külön LSDB-t tart fenn |
| **Backbone router** | Legalább egy interfésze area 0-ban van |
| **ASBR** (Autonomous System Boundary Router) | Az OSPF-tartományon **kívülről** (pl. internet, más protokoll) hoz be útvonalakat |
| **Intra-area route** | Útvonal ugyanazon az area-n belüli célhoz |
| **Inter-area route** | Útvonal egy másik area-ban lévő célhoz |

```mermaid
flowchart TB
    subgraph A1["Area 1"]
        R1["R1 (internal)"]
    end
    subgraph A0["Area 0 – backbone"]
        R2["R2 (ABR)"]
        R3["R3 (backbone)"]
        R4["R4 (ABR)"]
    end
    subgraph A2["Area 2"]
        R5["R5 (internal)"]
    end
    R1 --- R2
    R2 --- R3
    R3 --- R4
    R4 --- R5
    R3 --- INT(("Internet"))
```

> Kis hálózatban (kb. < 50 router) elég **egyetlen area** (single-area OSPF) – a CCNA a **single-area OSPFv2**-re fókuszál.

---

## 6. OSPF Area Rules – Területszabályok

| Szabály | Részlet |
|---|---|
| Az area-k legyenek **összefüggők** | Egy area nem lehet „kettévágva” |
| Minden area kapcsolódjon a **backbone-hoz (area 0)** | Ha nem, a forgalom nem jut át |
| Egy alhálózat (link) két végének interfészei **ugyanabban** az area-ban legyenek | Különben nem lesznek szomszédok |

---

## 7. Basic OSPF Configuration – Alapkonfiguráció

```text
R1(config)# router ospf 1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 10.0.13.0 0.0.0.3 area 0
R1(config-router)# network 172.16.1.0 0.0.0.15 area 0
```

| Parancs | Részlet |
|---|---|
| `router ospf <process-ID>` | A process ID **csak helyben érvényes** – a szomszédoknál **nem kell** egyeznie (ellentétben az EIGRP AS-számával) |
| `network <cím> <wildcard> area <area-ID>` | Aktiválja az OSPF-et a tartományba eső interfészeken, a megadott area-ban; azok hálózatát hirdeti |

> Mint RIP/EIGRP-nél: a `network` parancs **interfészeket aktivál**. Pl. `network 0.0.0.0 255.255.255.255 area 0` minden interfészt aktivál.

---

## 8. passive-interface & default route – Passzív interfész, default route

```text
R1(config-router)# passive-interface g2/0
```

- Nem küld OSPF Hello-t a LAN felé, nem alakít ki ott szomszédságot, de a hálózatát hirdeti.
- Loopback interfészek mindig passzívak (nem küldenek Hello-t).

### Default route hirdetése (ASBR)

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# router ospf 1
R1(config-router)# default-information originate
```

A többi routeren: `O*E2 0.0.0.0/0 [110/1] via 10.0.12.1` – az **E2** jelzi, hogy külső útvonal; az R1 ezzel **ASBR** lesz.

---

## 9. show ip protocols & Router ID

```text
R1# show ip protocols
Routing Protocol is "ospf 1"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Router ID 172.16.1.14
  It is an autonomous system boundary router
  Redistributing External Routes from,
  Number of areas in this router is 1. 1 normal 0 stub 0 nssa
  Maximum path: 4
  Routing for Networks:
    10.0.12.0 0.0.0.3 area 0
    10.0.13.0 0.0.0.3 area 0
    172.16.1.0 0.0.0.15 area 0
  Passive Interface(s):
    GigabitEthernet2/0
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.0.24.2            110      00:01:12
    10.0.34.3            110      00:01:12
  Distance: (default is 110)
```

### OSPF Router ID

| Sorrend | Forrás |
|---|---|
| 1. | Kézzel: `router-id 1.1.1.1` |
| 2. | A legmagasabb **loopback** IP-cím |
| 3. | A legmagasabb **fizikai** interfész IP-cím |

```text
R1(config-router)# router-id 1.1.1.1
% OSPF: Reload or use "clear ip ospf process" command, for this to take effect
R1# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
```

> A router ID megváltoztatása csak az OSPF folyamat **újraindítása** (`clear ip ospf process`) vagy reload után lép életbe.

| Egyéb | Parancs |
|---|---|
| ECMP utak száma | `maximum-paths <n>` (alap 4) |
| AD módosítása | `distance <n>` |

---

## 10. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik `network` paranccsal aktiválod az OSPF-et **csak** a 10.0.0.1/30 című interfészen, area 0-ban?

<details><summary>Megoldás</summary>

`network 10.0.0.1 0.0.0.0 area 0` – a 0.0.0.0 wildcard pontos egyezést jelent. (A `network 10.0.0.0 0.0.0.3 area 0` is működik, ha más interfész nincs ebben a /30-ban.)

</details>

### Quiz 2

R1 interfészei: G0/0 area 0, G0/1 area 1. Milyen szerepű router?

<details><summary>Megoldás</summary>

**ABR** (és backbone router is, mert van area 0-s interfésze).

</details>

### Quiz 3

R1 `router ospf 1`, R2 `router ospf 2` – lehetnek szomszédok?

<details><summary>Megoldás</summary>

**Igen** – az OSPF process ID csak helyben érvényes.

</details>

### Quiz 4

R2-n nincs kézzel beállított router ID; Lo0 2.2.2.2, G0/0 192.168.12.2. Mi a router ID?

<details><summary>Megoldás</summary>

**2.2.2.2** – a loopback előnyt élvez a fizikai interfésszel szemben, még ha kisebb is a címe.

</details>

### Quiz 5

R1-en van egy statikus default route az internet felé. Hogyan kapja meg a többi OSPF router, és milyen kóddal jelenik meg náluk?

<details><summary>Megoldás</summary>

R1-en `default-information originate` a `router ospf` alatt → a többi routeren **`O*E2`** 0.0.0.0/0.

</details>

---

## 11. Network Engineer szempont – OSPF tervezés

- **Mindig** állíts be kézzel router ID-t (pl. a loopback címét) – könnyebb a hibakeresés és stabilabb.
- `passive-interface default` + `no passive-interface <uplink>` (Day 27): csak ott fusson OSPF, ahol kell.
- A `network` parancsokat pontos wildcarddal add meg, vagy használd az interfész-szintű `ip ospf <pid> area <a>` parancsot (Day 27).
- Több area-t csak akkor tervezz, ha a hálózat mérete indokolja; minden area kapcsolódjon az area 0-hoz.

```text
show ip protocols
show ip ospf neighbor           ← Day 27
show ip ospf interface brief    ← Day 27
show ip route ospf
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| OSPF | Link state, Dijkstra/SPF, nyílt szabvány, AD 110 |
| Verziók | v2 = IPv4, v3 = IPv6 |
| LSA / LSDB / SPF | Hirdetés / térkép / algoritmus |
| LSA aging | 30 perc |
| Area | Azonos LSDB; area 0 = backbone |
| ABR / ASBR | Több area / külső útvonalakat hoz be |
| Intra- / inter-area | Azonos / másik area |
| `router ospf <pid>` | Process ID helyben érvényes |
| `network … area …` | Wildcard + area |
| `default-information originate` | Default route hirdetése → O*E2 |
| Router ID | Kézi → loopback → fizikai; változás: `clear ip ospf process` |

### Legfontosabb megjegyzendő ismeretek

- Egy area-n belül minden router **azonos LSDB**-vel rendelkezik.
- Minden area-nak az **area 0**-hoz kell kapcsolódnia.
- Az OSPF **process ID** helyben érvényes; az area-nak egyeznie kell a link két végén.
- Router ID kiválasztás: **kézi → legmagasabb loopback → legmagasabb fizikai**.

> **Kapcsolódó későbbi tananyag:** Day 27 – OSPF Part 2 (cost, szomszédság, üzenettípusok) · Day 28 – OSPF Part 3 (network típusok, DR/BDR, LSA típusok).

> 🧪 **Gyakorold:** [Day 26 Lab – OSPF Part 1](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik algoritmust használja az OSPF?
- A) Bellman-Ford
- B) DUAL
- C) Dijkstra (SPF)
- D) Path vector

<details><summary>Megoldás</summary>

**C) Dijkstra (SPF).**

</details>

**2.** Mi a backbone area azonosítója?
- A) 1
- B) 0
- C) 255
- D) Tetszőleges

<details><summary>Megoldás</summary>

**B) Area 0.**

</details>

**3.** Melyik router hoz be az OSPF-tartományon kívüli útvonalakat?
- A) ABR
- B) ASBR
- C) DR
- D) Internal router

<details><summary>Megoldás</summary>

**B) ASBR.**

</details>

**4.** Kell-e egyeznie az OSPF process ID-nak két szomszédos routeren?
- A) Igen, mindig
- B) Nem, csak helyben érvényes
- C) Csak area 0-ban
- D) Csak ha különböző a router ID

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Megváltoztattad egy futó OSPF router router ID-ját. Mi kell ahhoz, hogy érvénybe lépjen?
- A) Semmi, azonnal érvényes
- B) `clear ip ospf process` (vagy reload)
- C) `no router ospf 1`
- D) `copy running-config startup-config`

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

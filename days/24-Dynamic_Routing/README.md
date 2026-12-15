# Day 24 – Dynamic Routing (Dinamikus routing)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 24 |
| **Témakör** | IP Connectivity – Dynamic Routing, Administrative Distance, Metric |
| **Forrás** | [Day 24 – Dynamic Routing](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a dinamikus routing működését és előnyeit a statikussal szemben, a routing protokollok típusait (IGP/EGP, distance vector, link state, path vector), a metric és az ECMP fogalmát, az IGP-k metrikáit, az administrative distance (AD) szerepét és értékeit, valamint a floating static route-ot. |

> **Videó fejezetei:** Introduction · Things we'll cover · Network Topology · Network route/Host route · Dynamic routing · Dynamic vs Static routing · Dynamic routing summary · Dynamic routing protocol types · IGP/EGP algorithm types · Distance Vector · Link State · Metric · ECMP with Static Routes · IGP Metric chart · Administrative Distance · Configure AD of a Static Route · Floating Static Routes · Things we covered · Quiz 1–3

> 🧪 **Lab:** [Day 24 Lab – Floating Static Routes](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Network route / Host route – Hálózati és hoszt útvonal](#1-network-route--host-route--hálózati-és-hoszt-útvonal)
2. [Dynamic routing – Mi a dinamikus routing?](#2-dynamic-routing--mi-a-dinamikus-routing)
3. [Dynamic vs Static routing – Összehasonlítás](#3-dynamic-vs-static-routing--összehasonlítás)
4. [Dynamic routing protocol types – Protokolltípusok](#4-dynamic-routing-protocol-types--protokolltípusok)
5. [Distance Vector & Link State – Algoritmusok](#5-distance-vector--link-state--algoritmusok)
6. [Metric & ECMP – Metrika és egyenlő költségű utak](#6-metric--ecmp--metrika-és-egyenlő-költségű-utak)
7. [IGP Metric chart – IGP-metrikák](#7-igp-metric-chart--igp-metrikák)
8. [Administrative Distance – Adminisztratív távolság](#8-administrative-distance--adminisztratív-távolság)
9. [Floating Static Routes – Tartalék statikus útvonal](#9-floating-static-routes--tartalék-statikus-útvonal)
10. [Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)](#10-quiz-13--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – Routing protokoll választás](#11-network-engineer-szempont--routing-protokoll-választás)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Network route / Host route – Hálózati és hoszt útvonal

| Típus | Prefix | Példa |
|---|---|---|
| **Network route** | /31 vagy rövidebb | `10.0.1.0/24` – egy egész hálózat |
| **Host route** | **/32** | `10.0.1.1/32` – egyetlen cím (pl. a local route-ok, Day 11) |

---

## 2. Dynamic routing – Mi a dinamikus routing?

### Definíció

A **dinamikus routing** során a routerek egy **routing protokoll** segítségével **automatikusan** megosztják egymással a hálózati információkat, és ebből építik fel a routing táblájukat.

```mermaid
flowchart LR
    R1["R1<br/>10.0.1.0/24"] -- "hirdetés" --> R2["R2"]
    R2 -- "hirdetés" --> R3["R3"]
    R3 -- "hirdetés" --> R4["R4<br/>10.0.4.0/24"]
    R4 -- "hirdetés" --> R1
```

**Előny – automatikus átállás:** ha egy link kiesik, a routerek ezt érzékelik, **eltávolítják** a rossz útvonalat, és ha van **alternatív út**, azt telepítik a routing táblába – kézi beavatkozás nélkül.

---

## 3. Dynamic vs Static routing – Összehasonlítás

| | Statikus | Dinamikus |
|---|---|---|
| Konfiguráció | Kézzel, minden útvonalat | Protokoll bekapcsolása, a routerek megtanulják |
| Linkhiba esetén | **Nem** reagál (ha az interfész up marad), kézi módosítás kell | **Automatikusan** átáll |
| Skálázhatóság | Kis hálózat | Nagy hálózat |
| Erőforrás | Nincs extra terhelés | CPU, memória, sávszélesség (hirdetések) |
| Tipikus használat | Default route, stub hálózat, tartalék út | Vállalati és szolgáltatói hálózatok |

---

## 4. Dynamic routing protocol types – Protokolltípusok

| Csoport | Hol? | Protokollok |
|---|---|---|
| **IGP** (Interior Gateway Protocol) | **Egy** autonóm rendszeren (AS – egy szervezet hálózata) belül | **RIP**, **EIGRP**, **OSPF**, **IS-IS** |
| **EGP** (Exterior Gateway Protocol) | **AS-ek között** (pl. az interneten) | **BGP** |

| Algoritmus | Protokollok |
|---|---|
| **Distance Vector** | RIP, EIGRP (EIGRP: „advanced distance vector” / hibrid) |
| **Link State** | OSPF, IS-IS |
| **Path Vector** | BGP |

```mermaid
flowchart TB
    DR["Dinamikus routing protokollok"] --> IGP["IGP"]
    DR --> EGP["EGP"]
    IGP --> DV["Distance Vector<br/>RIP, EIGRP"]
    IGP --> LS["Link State<br/>OSPF, IS-IS"]
    EGP --> PV["Path Vector<br/>BGP"]
```

---

## 5. Distance Vector & Link State – Algoritmusok

### Distance Vector

- A router a szomszédjaival osztja meg az általa ismert **célhálózatokat** és azok **metrikáját** („távolság + irány”).
- A routerek **nem ismerik** a teljes topológiát, csak azt, amit a szomszéd mond → „**routing by rumor**” (pletyka alapú routing).

### Link State

- Minden router információt hirdet a **saját interfészeiről** (linkjeiről) – ezek az **LSA**-k, amelyeket **minden** router megkap.
- Mindegyik router felépíti a hálózat teljes **térképét** (LSDB), és erre az **SPF (Dijkstra)** algoritmust futtatja.
- Több CPU-t és memóriát igényel, de **gyorsabban** reagál a változásokra.

| | Distance Vector | Link State |
|---|---|---|
| Topológia ismerete | Csak a szomszédoktól hallott útvonalak | Teljes térkép |
| Erőforrásigény | Kisebb | Nagyobb |
| Konvergencia | Lassabb | Gyorsabb |

---

## 6. Metric & ECMP – Metrika és egyenlő költségű utak

A **metric** az az érték, amellyel egy protokoll **ugyanazon célhoz vezető** útvonalakat összehasonlítja. **Kisebb metric = jobb út.**

- Ha több útvonal **azonos metrikájú**, a router **mindegyiket** telepíti, és megosztja köztük a forgalmat: **ECMP** (Equal-Cost Multi-Path).

```text
R1# show ip route
O     192.168.4.0/24 [110/3] via 192.168.13.3, 00:00:12, GigabitEthernet1/0
                     [110/3] via 192.168.12.2, 00:00:12, GigabitEthernet0/0
                       ^   ^
                       AD  metric
```

### ECMP statikus útvonalakkal

Két azonos célú statikus route azonos AD-vel (1) → **mindkettő** bekerül, ECMP:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.12.2
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.13.3
```

---

## 7. IGP Metric chart – IGP-metrikák

| Protokoll | Metrika | Megjegyzés |
|---|---|---|
| **RIP** | **Hop count** (routerek száma) | Max. **15**; 16 = elérhetetlen. Nem veszi figyelembe a sávszélességet |
| **EIGRP** | Alapból **bandwidth** (a leglassabb link) + **delay** (az összes link) | Összetett képlet |
| **OSPF** | **Cost** = reference bandwidth / interfész bandwidth | Az út összköltsége (Day 27) |
| **IS-IS** | **Cost** – alapból minden interfész **10** | Kézzel hangolható |

> A RIP egy lassú, 1 hopos út és egy gyors, 2 hopos út közül a **lassút** választja – ezért nem ideális.

---

## 8. Administrative Distance – Adminisztratív távolság

A **metric** csak **egy protokollon belül** hasonlítható. Ha **különböző** forrásokból (pl. OSPF és EIGRP) ismer a router ugyanarra a prefixre útvonalat, az **AD** dönt: **kisebb AD = megbízhatóbb forrás.**

| Útvonal forrása | AD |
|---|---|
| Connected | **0** |
| Static | **1** |
| eBGP | 20 |
| EIGRP (internal) | **90** |
| IGRP | 100 |
| OSPF | **110** |
| IS-IS | 115 |
| RIP | **120** |
| EIGRP (external) | 170 |
| iBGP | 200 |
| Unusable (nem telepíthető) | 255 |

### A döntés sorrendje

1. **Longest prefix match** (Day 11) – a leghosszabb prefix nyer, AD-től függetlenül.
2. Azonos prefixnél: **kisebb AD**.
3. Azonos AD (protokoll) esetén: **kisebb metric** (egyenlőség → ECMP).

> Az AD értékeket **fejből** kell tudni!

---

## 9. Floating Static Routes – Tartalék statikus útvonal

Egy statikus route AD-je kézzel **megemelhető**. Ha nagyobb, mint a dinamikus protokollé, a statikus útvonal **nem kerül** a routing táblába, csak ha a dinamikus útvonal **eltűnik** – ez a **floating static route**.

```text
R1(config)# ip route 10.0.0.0 255.255.255.0 203.0.113.2 111
                                                         ^^^
                                                         AD (OSPF = 110 fölött)
```

```mermaid
flowchart LR
    R1["R1"] -- "OSPF útvonal (AD 110) – elsődleges" --> HQ["10.0.0.0/24"]
    R1 -. "Floating static (AD 111) – csak ha az OSPF út eltűnik" .-> HQ
```

---

## 10. Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

R1 a 192.168.1.0/24-et ismeri OSPF-ből `[110/20]`, EIGRP-ből `[90/30720]` és RIP-ből `[120/2]`. Melyiket telepíti?

<details><summary>Megoldás</summary>

Az **EIGRP**-útvonalat – a legkisebb AD (90) nyer; a metrikák különböző protokollok között nem összehasonlíthatók.

</details>

### Quiz 2

A routing táblában van `S 10.0.0.0/8 [1/0]` és `O 10.1.0.0/16 [110/2]`. Melyik útvonalon megy a 10.1.2.3 felé küldött csomag?

<details><summary>Megoldás</summary>

Az **OSPF** /16-os útvonalon – a **longest prefix match** az első szempont, az AD csak azonos prefixnél dönt.

</details>

### Quiz 3

Tartalék statikus default route-ot szeretnél, ami csak akkor lép életbe, ha az EIGRP-ből tanult default route eltűnik. Milyen AD-t adsz meg?

<details><summary>Megoldás</summary>

**90-nél nagyobbat** (pl. 91): `ip route 0.0.0.0 0.0.0.0 <next-hop> 91`.

</details>

---

## 11. Network Engineer szempont – Routing protokoll választás

- Vállalati hálózatban a leggyakoribb IGP az **OSPF** (szabványos, gyártófüggetlen); Cisco-only környezetben az **EIGRP** is gyakori.
- **BGP** az internetszolgáltatók felé és nagy, több telephelyes hálózatokban.
- A **RIP** ma már főleg laborban és régi eszközökön fordul elő.
- **Floating static route**-tal olcsó tartalék út (pl. LTE / másodlagos ISP) építhető.
- Hibakereséskor a `show ip route` szögletes zárójelét olvasd: **[AD/metric]**.

```text
show ip route                    ← kódok (C, L, S, O, D, R, B), [AD/metric]
show ip route 10.0.0.0           ← egy útvonal részletei
show ip protocols                ← futó routing protokollok
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Host route | /32 |
| IGP / EGP | AS-en belül (RIP, EIGRP, OSPF, IS-IS) / AS-ek között (BGP) |
| Distance Vector | RIP, EIGRP – „routing by rumor” |
| Link State | OSPF, IS-IS – teljes térkép, SPF |
| Path Vector | BGP |
| Metric | Protokollon belül, kisebb jobb; egyenlőség → ECMP |
| RIP / EIGRP / OSPF / IS-IS metrika | Hop count / bandwidth + delay / cost / cost (alap 10) |
| AD | Connected 0, static 1, eBGP 20, EIGRP 90, OSPF 110, IS-IS 115, RIP 120, EIGRP ext. 170, iBGP 200 |
| Döntési sorrend | Longest prefix → AD → metric |
| Floating static | Statikus route megnövelt AD-vel, tartalék |

### Legfontosabb megjegyzendő ismeretek

- A dinamikus routing **automatikusan** reagál a hibákra.
- **IGP vs EGP**, **distance vector vs link state** – a protokollokat be kell tudni sorolni.
- **AD** különböző források között, **metric** protokollon belül dönt; a **longest prefix match** mindkettő előtt.
- A **floating static route** AD-je nagyobb, mint az elsődleges dinamikus útvonalé.

> **Kapcsolódó későbbi tananyag:** Day 25 – RIP & EIGRP · Day 26–28 – OSPF · Day 29 – FHRP.

> 🧪 **Gyakorold:** [Day 24 Lab – Floating Static Routes](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mi az OSPF alapértelmezett administrative distance-e?
- A) 90
- B) 100
- C) 110
- D) 120

<details><summary>Megoldás</summary>

**C) 110.**

</details>

**2.** Melyik protokoll **link state** típusú?
- A) RIP
- B) EIGRP
- C) OSPF
- D) BGP

<details><summary>Megoldás</summary>

**C) OSPF** (és az IS-IS).

</details>

**3.** Mit jelent a `[120/3]` a routing táblában?
- A) Metric 120, AD 3
- B) AD 120, metric 3 (RIP, 3 hop)
- C) 120 ms késleltetés, 3 hop
- D) Prefix /120, 3 útvonal

<details><summary>Megoldás</summary>

**B)** – az első szám az **AD**, a második a **metric**.

</details>

**4.** Melyik metrikát használja a RIP?
- A) Bandwidth
- B) Delay
- C) Hop count
- D) Cost

<details><summary>Megoldás</summary>

**C) Hop count** – max. 15.

</details>

**5.** Mi a floating static route?
- A) Egy /32-es statikus route
- B) Egy statikus route, amelynek AD-je nagyobb a dinamikus útvonalénál, így tartalékként működik
- C) Egy statikus route kimenő interfész nélkül
- D) Egy statikus default route

<details><summary>Megoldás</summary>

**B)** – csak akkor kerül a routing táblába, ha az elsődleges útvonal eltűnik.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

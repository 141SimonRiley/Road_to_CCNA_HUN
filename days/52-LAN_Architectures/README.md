# Day 52 – LAN Architectures (LAN-architektúrák)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 52 |
| **Témakör** | Network Fundamentals – Hálózati topológiák és architektúrák |
| **Forrás** | [Day 52 – LAN Architectures](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az alapvető topológia-fogalmak (star, full mesh, partial mesh) ismerete, a 2 rétegű (collapsed core) és 3 rétegű campus LAN tervezés, a spine-leaf adatközponti architektúra, valamint a SOHO hálózatok jellemzőinek megértése. |

> **Videó fejezetei:** Introduction · Things we'll cover · LAN Architectures intro · Common terminologies – Star · Full Mesh · Partial Mesh · 2-tier Campus LAN Design · 3-tier Campus LAN Design · Spine-Leaf architecture · SOHO networks · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 52 Lab – STP & HSRP Synchronization (STP és HSRP összehangolása)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [LAN Architectures Intro – Bevezetés](#1-lan-architectures-intro--bevezetés)
2. [Common Terminologies – Star, Full Mesh, Partial Mesh](#2-common-terminologies--star-full-mesh-partial-mesh)
3. [2-Tier Campus LAN Design – Kétrétegű (collapsed core)](#3-2-tier-campus-lan-design--kétrétegű-collapsed-core)
4. [3-Tier Campus LAN Design – Háromrétegű](#4-3-tier-campus-lan-design--háromrétegű)
5. [Spine-Leaf Architecture – Adatközponti architektúra](#5-spine-leaf-architecture--adatközponti-architektúra)
6. [SOHO Networks – Kis- és otthoni irodák](#6-soho-networks--kis--és-otthoni-irodák)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – Tervezési szempontok](#8-network-engineer-szempont--tervezési-szempontok)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. LAN Architectures Intro – Bevezetés

Nincs egyetlen „helyes” hálózatterv – a méret, a költség, a redundancia- és teljesítményigény dönt. A Cisco bevált **referenciaarchitektúrákat** ajánl, amelyek skálázhatók és könnyen üzemeltethetők.

---

## 2. Common Terminologies – Star, Full Mesh, Partial Mesh

| Topológia | Leírás | Előny / hátrány |
|---|---|---|
| **Star** (csillag) | Minden eszköz egy központi eszközhöz csatlakozik | Egyszerű; a központ kiesése mindent érint |
| **Full mesh** (teljes háló) | **Minden** eszköz **minden** másikkal közvetlenül össze van kötve | Max. redundancia; drága (n(n−1)/2 link) |
| **Partial mesh** (részleges háló) | Csak **néhány** eszköz között van többszörös kapcsolat | Kompromisszum |

```mermaid
flowchart LR
    subgraph Star
        C(("Switch")) --- A1["PC"]
        C --- A2["PC"]
        C --- A3["PC"]
    end
    subgraph FullMesh["Full mesh"]
        R1["R1"] --- R2["R2"]
        R1 --- R3["R3"]
        R2 --- R3
    end
```

> Ha több csillag topológiát kötünk össze, **extended star** (kiterjesztett csillag) jön létre.

---

## 3. 2-Tier Campus LAN Design – Kétrétegű (collapsed core)

**Campus LAN:** egy vagy több szomszédos épület vállalati hálózata.

| Réteg | Feladat |
|---|---|
| **Access** | **Végeszközök** csatlakoznak ide (PC, telefon, AP). QoS jelölés, **port security**, DHCP snooping, DAI. Gyakran **PoE**. |
| **Distribution** (= collapsed core) | Az **access switchek aggregálása**, határ a **Layer 2 és Layer 3** között; kapcsolat a WAN/internet felé. |

- Az access switchek **nem** kapcsolódnak egymáshoz, csak a distribution réteghez.
- Kisebb hálózatban a distribution és core **összevonva** (collapsed core).

```mermaid
flowchart TB
    D1["Distribution 1"] --- D2["Distribution 2"]
    D1 --- A1["Access 1"]
    D1 --- A2["Access 2"]
    D1 --- A3["Access 3"]
    D2 --- A1
    D2 --- A2
    D2 --- A3
```

---

## 4. 3-Tier Campus LAN Design – Háromrétegű

Nagy hálózatban sok distribution blokk van → ha mind full mesh-ben kapcsolódna, a linkek száma kezelhetetlen lenne. Ezért egy harmadik réteg kell:

| Réteg | Feladat |
|---|---|
| **Access** | Végeszközök |
| **Distribution** | Access aggregálás, L2/L3 határ |
| **Core** | A distribution blokkok **összekötése**, **gyors** továbbítás. Kerüld a CPU-igényes műveleteket (pl. bonyolult QoS, ACL), legyen minden kapcsolat **Layer 3** (nincs STP!). |

> Cisco ajánlás: **kb. 3-nál több distribution blokk** felett érdemes core réteget bevezetni.

```mermaid
flowchart TB
    C1["Core 1"] --- C2["Core 2"]
    C1 --- DA1["Dist A1"]
    C1 --- DB1["Dist B1"]
    C2 --- DA2["Dist A2"]
    C2 --- DB2["Dist B2"]
    DA1 --- AA["Access A…"]
    DA2 --- AA
    DB1 --- AB["Access B…"]
    DB2 --- AB
```

---

## 5. Spine-Leaf Architecture – Adatközponti architektúra

- Az adatközpontokban a forgalom nagy része **„east-west”** (szerverek egymás között), nem „north-south” (kliens ↔ szerver). A hagyományos 3-tier ezt rosszul kezeli (változó késleltetés).
- **Spine-leaf** (Clos):
  - minden **leaf** switch csatlakozik **minden spine** switchhez,
  - a **spine**-ok **nem** kapcsolódnak egymáshoz, és a **leaf**-ek sem egymáshoz,
  - a végeszközök (szerverek) **csak leaf**-hez csatlakoznak.
- Így bármely két szerver között a távolság **mindig ugyanannyi** (leaf → spine → leaf), és a forgalom **ECMP**-vel oszlik el. Bővítés: új leaf vagy spine hozzáadása.

```mermaid
flowchart TB
    S1["Spine 1"] --- L1["Leaf 1"]
    S1 --- L2["Leaf 2"]
    S1 --- L3["Leaf 3"]
    S2["Spine 2"] --- L1
    S2 --- L2
    S2 --- L3
    L1 --- SRV1["Szerverek"]
    L2 --- SRV2["Szerverek"]
    L3 --- SRV3["Szerverek"]
```

---

## 6. SOHO Networks – Kis- és otthoni irodák

- **SOHO** (Small Office/Home Office): kis iroda vagy otthoni hálózat, kevés eszközzel.
- Tipikusan **egyetlen eszköz** látja el az összes funkciót: **router** (NAT, DHCP), **switch**, **tűzfal**, **wireless AP**, modem.

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Hány link kell egy 5 routeres full mesh topológiához?

<details><summary>Megoldás</summary>

5 × 4 / 2 = **10**.

</details>

### Quiz 2

Melyik rétegben alkalmazunk tipikusan Port Security-t és PoE-t?

<details><summary>Megoldás</summary>

Az **access** rétegben.

</details>

### Quiz 3

Mi a collapsed core?

<details><summary>Megoldás</summary>

Kétrétegű campus terv, amelyben a **distribution és a core** réteg **össze van vonva**.

</details>

### Quiz 4

Spine-leaf architektúrában mihez csatlakoznak a szerverek, és kapcsolódnak-e egymáshoz a spine switchek?

<details><summary>Megoldás</summary>

A szerverek **leaf** switchekhez csatlakoznak; a spine switchek **nem** kapcsolódnak egymáshoz.

</details>

### Quiz 5

Melyik rétegben kerülendő a CPU-igényes feldolgozás, és miért?

<details><summary>Megoldás</summary>

A **core** rétegben – a lehető **leggyorsabb** továbbítás a cél.

</details>

---

## 8. Network Engineer szempont – Tervezési szempontok

- A distribution réteg az a pont, ahol az **SVI**-k, az FHRP (HSRP/VRRP) és az ACL-ek tipikusan élnek.
- Modern campusokban egyre többször **routed access** (L3 egészen az access rétegig) → nincs STP blokkolás, gyorsabb konvergencia.
- Spine-leaf hálózatokban gyakran **VXLAN/EVPN** overlay fut (nem CCNA-anyag, de a Cisco ACI és a felhős DC-k alapja).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Star / full mesh / partial mesh | Központi eszköz / mindenki mindenkivel / részben |
| 2-tier (collapsed core) | Access + distribution (core-ral összevonva) |
| 3-tier | Access + distribution + **core** (gyors, L3, nincs CPU-igényes feladat) |
| Access réteg | Végeszközök, QoS jelölés, Port Security, DHCP Snooping, DAI, PoE |
| Distribution réteg | Access aggregálás, L2/L3 határ |
| Spine-leaf | Minden leaf ↔ minden spine; east-west forgalom; azonos távolság |
| SOHO | Egyetlen eszköz: router + switch + tűzfal + AP |

### Legfontosabb megjegyzendő ismeretek

- A **három réteg feladatai**, és mikor elég két réteg.
- **Spine-leaf** kapcsolódási szabályai.
- SOHO = minden egy eszközben.

> **Kapcsolódó későbbi tananyag:** Day 53 – WAN Architectures · Day 54 – Virtualization & Cloud · Day 62 – SDN (SD-Access).

> 🧪 **Gyakorold:** [Day 52 Lab – STP & HSRP Synchronization (STP és HSRP összehangolása)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik réteghez csatlakoznak a végeszközök egy campus LAN-ban?
- A) Core
- B) Distribution
- C) Access
- D) Spine

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik állítás igaz a spine-leaf architektúrára?
- A) A spine switchek egymással full mesh-ben kapcsolódnak
- B) Minden leaf minden spine-hoz kapcsolódik
- C) A szerverek a spine-okhoz kapcsolódnak
- D) A leaf switchek egymáshoz kapcsolódnak

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Mi a collapsed core?
- A) Az access és distribution réteg összevonása
- B) A distribution és core réteg összevonása
- C) Egy core switch meghibásodása
- D) A spine és leaf összevonása

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik topológiában kapcsolódik minden eszköz minden más eszközhöz?
- A) Star
- B) Partial mesh
- C) Full mesh
- D) Extended star

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik réteg a Layer 2 és Layer 3 határa a háromrétegű campus tervben?
- A) Access
- B) Distribution
- C) Core
- D) Edge

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

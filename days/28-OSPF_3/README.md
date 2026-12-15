# Day 28 – OSPF, Part 3 (OSPF, 3. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 28 |
| **Témakör** | IP Connectivity – OSPFv2 (network típusok, DR/BDR, szomszédsági feltételek, LSA típusok) |
| **Forrás** | [Day 28 – OSPF Part 3](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megismerni a loopback interfészeket, az OSPF network típusokat (broadcast, point-to-point), a DR/BDR választást és az OSPF priority-t, a soros interfészek alapjait (clock rate, HDLC/PPP), a network típus kézi beállítását, az OSPF szomszédság feltételeit, valamint a CCNA-szintű LSA típusokat (1, 2, 5). |

> **Videó fejezetei:** Introduction · Things we'll cover · Loopback Interfaces · OSPF Network Types · Broadcast network type · DR/BDR Election · OSPF Priority · Point-to-Point network type · Serial Interfaces · Serial Interfaces summary · Point-to-Point (cont.) · Manually configure OSPF Network type · Broadcast vs Point-to-Point chart · OSPF Neighbor Requirements · OSPF LSA Types · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 28 Lab – OSPF Part 3 (hibaelhárítás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Loopback Interfaces – Loopback interfészek](#1-loopback-interfaces--loopback-interfészek)
2. [OSPF Network Types – Hálózattípusok](#2-ospf-network-types--hálózattípusok)
3. [Broadcast network type – DR/BDR](#3-broadcast-network-type--drbdr)
4. [DR/BDR Election & OSPF Priority – Választás és prioritás](#4-drbdr-election--ospf-priority--választás-és-prioritás)
5. [Point-to-Point network type & Serial Interfaces – Pont-pont és soros interfészek](#5-point-to-point-network-type--serial-interfaces--pont-pont-és-soros-interfészek)
6. [Manually configure Network type – Kézi beállítás és összehasonlítás](#6-manually-configure-network-type--kézi-beállítás-és-összehasonlítás)
7. [OSPF Neighbor Requirements – Szomszédsági feltételek](#7-ospf-neighbor-requirements--szomszédsági-feltételek)
8. [OSPF LSA Types – LSA típusok](#8-ospf-lsa-types--lsa-típusok)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – OSPF a valóságban](#10-network-engineer-szempont--ospf-a-valóságban)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Loopback Interfaces – Loopback interfészek

A **loopback** egy **virtuális** interfész a routeren.

| Jellemző | Részlet |
|---|---|
| Állapot | **Mindig up/up** (amíg nem `shutdown`), nem függ fizikai porttól |
| Felhasználás | Stabil **router ID**, menedzsment cím (SSH, SNMP, Syslog forrás) |
| Előny | Ha a routernek van **bármilyen** működő útja, a loopback elérhető – szemben egy fizikai interfész címével, ami a port kiesésével elérhetetlenné válik |
| Szokásos maszk | **/32** |

```text
R1(config)# interface loopback 0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

> Ne keverd a **127.0.0.0/8** loopback címtartománnyal (Day 7) – a routeren a loopback interfész tetszőleges címet kaphat.

---

## 2. OSPF Network Types – Hálózattípusok

| Network type | Alapértelmezett ezen | DR/BDR? |
|---|---|---|
| **Broadcast** | **Ethernet**, FDDI | ✅ Igen |
| **Point-to-point** | **Soros** (PPP, HDLC) interfészek | ❌ Nem |
| Non-broadcast | Frame Relay, X.25 | ✅ (CCNA-n kívül) |

---

## 3. Broadcast network type – DR/BDR

Egy **többszereplős** (multi-access) szegmensen, ahol sok router van, mindenki mindenkivel teljes szomszédságot alakítana ki → rengeteg LSA-csere. Ezért **DR** és **BDR** választódik:

| Szerep | Feladat |
|---|---|
| **DR** (Designated Router) | Központi pont: minden router **vele** alakít ki **Full** szomszédságot, ő terjeszti az LSA-kat |
| **BDR** (Backup DR) | A DR tartaléka, vele is Full szomszédság |
| **DROther** | A többi router; egymással csak **2-way** állapotban maradnak |

| Multicast cím | Kinek? |
|---|---|
| **224.0.0.5** | Minden OSPF router (a DR/BDR ide küldi az LSU-kat) |
| **224.0.0.6** | Csak a DR és a BDR (a DROtherek ide küldik az LSU-kat) |

```mermaid
flowchart TB
    DR["R1 – DR"] --- SW(("Switch / LAN szegmens"))
    BDR["R2 – BDR"] --- SW
    D3["R3 – DROther"] --- SW
    D4["R4 – DROther"] --- SW
```

```text
  R3 ↔ R1 (DR):     FULL
  R3 ↔ R2 (BDR):    FULL
  R3 ↔ R4 (DROther): 2-WAY
```

> A DR/BDR választás **szegmensenként** (linkenként) történik, nem routerenként.

---

## 4. DR/BDR Election & OSPF Priority – Választás és prioritás

| Sorrend | Kritérium |
|---|---|
| 1. | Legmagasabb **OSPF interfész priority** (alap: **1**, 0–255) |
| 2. | Legmagasabb **router ID** |

- **Priority 0** = a router **soha** nem lehet DR vagy BDR.
- A választás **nem preemptív**: ha később egy magasabb prioritású router jelenik meg, **nem** veszi át a DR szerepet. Csak ha a DR kiesik: a **BDR lesz a DR**, és új BDR-t választanak.

```text
R1(config)# interface g0/0
R1(config-if)# ip ospf priority 255
R1# clear ip ospf process         ← a DR/BDR újraválasztásához (a szegmens routerein)
```

```text
R1# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2           1   FULL/BDR        00:00:33    192.168.1.2     GigabitEthernet0/0
3.3.3.3           1   FULL/DROTHER    00:00:31    192.168.1.3     GigabitEthernet0/0
4.4.4.4           0   FULL/DROTHER    00:00:35    192.168.1.4     GigabitEthernet0/0
```

---

## 5. Point-to-Point network type & Serial Interfaces – Pont-pont és soros interfészek

### Point-to-point

- Pontosan **két** router egy linken → **nincs** DR/BDR választás.
- A két router közvetlenül **Full** szomszédságot alakít ki; minden Hello és LSU a **224.0.0.5**-re megy.

### Serial Interfaces – Soros interfészek

Régebbi WAN-technológia (ma ritka, de a CCNA-ban előfordul).

| Fogalom | Részlet |
|---|---|
| **DCE** (Data Communications Equipment) | Az az oldal, amely az **órajelet** (clock rate) adja – a kábel DCE végén kell beállítani |
| **DTE** (Data Terminal Equipment) | A másik oldal |
| **Encapsulation** | Alapból **Cisco HDLC**; alternatíva a **PPP** – a két oldalon **egyeznie** kell |

```text
R1(config)# interface s0/0
R1(config-if)# clock rate 64000                ← csak a DCE oldalon
R1(config-if)# encapsulation ppp               ← mindkét oldalon
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# no shutdown

R1# show controllers serial 0/0                ← kiderül, hogy DCE vagy DTE
Interface Serial0/0
Hardware is ...
DCE V.35, clock rate 64000
```

---

## 6. Manually configure Network type – Kézi beállítás és összehasonlítás

Két router közötti **Ethernet** linken (amely alapból broadcast típusú) felesleges a DR/BDR választás → állítsd **point-to-point**-ra:

```text
R1(config)# interface g0/0
R1(config-if)# ip ospf network point-to-point
```

> A network típusnak a link **két végén egyeznie** kell.

| | Broadcast | Point-to-point |
|---|---|---|
| Alapértelmezett | Ethernet | Soros (PPP/HDLC) |
| DR/BDR | ✅ | ❌ |
| Szomszédok | DROtherek egymással 2-way, a DR/BDR-rel Full | Full |
| Hello / Dead | 10 / 40 mp | 10 / 40 mp |
| Multicast | 224.0.0.5 és 224.0.0.6 | 224.0.0.5 |

---

## 7. OSPF Neighbor Requirements – Szomszédsági feltételek

| # | Feltétel | Ha nem teljesül |
|---|---|---|
| 1 | Azonos **alhálózat** | Nincs szomszédság |
| 2 | Azonos **area** | Nincs szomszédság |
| 3 | Azonos **Hello és Dead** időzítők | Nincs szomszédság |
| 4 | **Egyedi router ID** | Nincs szomszédság (duplikált RID hibaüzenet) |
| 5 | Azonos **hitelesítés** (authentication) beállítás | Nincs szomszédság |
| 6 | Azonos **MTU** | Kialakul, de **Exstart/Exchange**-ben ragad |
| 7 | Azonos **network type** | Kialakulhat Full szomszédság, de az útvonalak **nem** kerülnek helyesen a routing táblába |
| – | Az OSPF folyamat **nincs leállítva** (`shutdown` a `router ospf` alatt) | Nincs szomszédság |
| – | Az interfész **nem passzív** | Nincs Hello, nincs szomszédság |

```text
R1(config-if)# ip ospf hello-interval 5
R1(config-if)# ip ospf dead-interval 20
R1(config-router)# shutdown                  ← az OSPF folyamat leállítása (konfiguráció megmarad)
```

> **CCNA vizsgafókusz:** tipikus hibakeresési feladat: „Miért nem lesznek szomszédok?” → nézd végig ezt a listát!

---

## 8. OSPF LSA Types – LSA típusok

| Típus | Név | Ki hozza létre? | Tartalom |
|---|---|---|---|
| **Type 1** | **Router LSA** | **Minden** OSPF router | A router linkjei (interfészei), azok állapota és költsége |
| **Type 2** | **Network LSA** | A **DR** (broadcast szegmensenként) | A szegmensen lévő routerek listája |
| **Type 5** | **AS External LSA** | Az **ASBR** | Az OSPF-en kívülről behozott útvonalak (pl. `default-information originate`) |

> Több area esetén létezik a **Type 3 Summary LSA** is (az ABR hozza létre, más area-k hálózatairól) – ez CCNA-n túlmutat, de érdemes névről ismerni.

```text
R1# show ip ospf database

            OSPF Router with ID (1.1.1.1) (Process ID 1)

                Router Link States (Area 0)
Link ID         ADV Router      Age         Seq#       Checksum Link count
1.1.1.1         1.1.1.1         312         0x80000005 0x00A1B2 3
2.2.2.2         2.2.2.2         298         0x80000004 0x00C3D4 2
...
                Net Link States (Area 0)
Link ID         ADV Router      Age         Seq#       Checksum
192.168.1.1     1.1.1.1         301         0x80000001 0x00E5F6

                Type-5 AS External Link States
Link ID         ADV Router      Age         Seq#       Checksum Tag
0.0.0.0         1.1.1.1         295         0x80000001 0x001234 1
```

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1 – DR/BDR választás

Egy LAN szegmensen négy router: R1 (priority 1, RID 1.1.1.1), R2 (priority 1, RID 2.2.2.2), R3 (priority 50, RID 3.3.3.3), R4 (priority 0, RID 4.4.4.4). Mindegyik egyszerre indul. Ki a DR és a BDR?

<details><summary>Megoldás</summary>

- **DR: R3** (legmagasabb priority, 50).
- **BDR: R2** (R1 és R2 priority-je egyenlő, a magasabb RID nyer; R4 priority 0 miatt nem lehet).

</details>

### Quiz 2 – Nem preemptív

A Quiz 1 után bekapcsolsz egy R5-öt priority 255-tel. Mi történik?

<details><summary>Megoldás</summary>

**Semmi** – R5 DROther lesz; a választás nem preemptív. Csak az OSPF folyamatok újraindítása vagy a DR/BDR kiesése után változik.

</details>

### Quiz 3 – Szomszédság hiba

R1 és R2 szomszédsága `EXSTART` állapotban ragadt. Mi a legvalószínűbb ok?

<details><summary>Megoldás</summary>

**MTU-eltérés** a két interfész között.

</details>

### Quiz 4 – Network type

Két router Ethernet linken közvetlenül csatlakozik. Hogyan kerülöd el a felesleges DR/BDR választást?

<details><summary>Megoldás</summary>

Mindkét oldalon: `ip ospf network point-to-point`.

</details>

### Quiz 5 – LSA

Melyik LSA típust hozza létre a DR, és melyiket egy `default-information originate`-tel konfigurált router?

<details><summary>Megoldás</summary>

DR: **Type 2 (Network LSA)**; ASBR: **Type 5 (AS External LSA)**.

</details>

---

## 10. Network Engineer szempont – OSPF a valóságban

- Minden routeren legyen **Loopback0** /32 címmel, és ez legyen a **router ID** (`router-id`), menedzsment és syslog forrás.
- Router–router Ethernet linkeken **`ip ospf network point-to-point`**: gyorsabb szomszédság, nincs DR/BDR, nincs Type 2 LSA.
- LAN szegmensen, ahol több router van, a DR legyen a legerősebb router (`ip ospf priority`), a többi hozzáférési routeren akár **priority 0**.
- Szomszédsági hibánál a 7. fejezet listáját nézd végig – a `debug ip ospf adj` megmutatja, mi nem egyezik.

```text
show ip ospf neighbor
show ip ospf interface [brief]
show ip ospf database
show controllers serial 0/0
debug ip ospf adj
```

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Loopback | Virtuális, mindig up, /32, router ID és menedzsment |
| Broadcast típus | Ethernet alapértelmezés; DR/BDR |
| Point-to-point | Soros alapértelmezés; nincs DR/BDR |
| DR/BDR választás | Legmagasabb priority (alap 1, 0 = soha) → legmagasabb RID; nem preemptív |
| 224.0.0.5 / 224.0.0.6 | Minden OSPF router / DR és BDR |
| DROther ↔ DROther | 2-way |
| Soros | DCE adja a clock rate-et; HDLC (alap) vagy PPP – egyezzen |
| `ip ospf network point-to-point` | Network type kézi beállítása |
| Szomszédsági feltételek | Alhálózat, area, időzítők, egyedi RID, hitelesítés, MTU, network type, nem passzív, nincs shutdown |
| LSA típusok | 1 Router · 2 Network (DR) · 5 AS External (ASBR) |

### Legfontosabb megjegyzendő ismeretek

- **DR/BDR** csak broadcast típusú hálózaton; választás: **priority**, majd **RID**, nem preemptív.
- A szomszédsági feltételek listáját **fejből** kell tudni – vizsgán gyakori hibakeresési kérdés.
- **MTU-eltérés** → Exstart/Exchange; **network type** eltérés → hibás útvonalak.
- LSA: **Type 1** minden router, **Type 2** a DR, **Type 5** az ASBR.

> **Kapcsolódó későbbi tananyag:** Day 29 – FHRP · Day 31–33 – IPv6 (OSPFv3) · Day 40–41 – SNMP, Syslog (loopback forrás).

> 🧪 **Gyakorold:** [Day 28 Lab – OSPF Part 3 (hibaelhárítás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mi az alapértelmezett OSPF network típus Ethernet interfészen?
- A) Point-to-point
- B) Broadcast
- C) Non-broadcast
- D) Point-to-multipoint

<details><summary>Megoldás</summary>

**B) Broadcast.**

</details>

**2.** Melyik OSPF priority érték zárja ki, hogy a router DR vagy BDR legyen?
- A) 1
- B) 255
- C) 0
- D) 100

<details><summary>Megoldás</summary>

**C) 0.**

</details>

**3.** Milyen állapotban van két DROther router egymással?
- A) Full
- B) 2-way
- C) Exstart
- D) Init

<details><summary>Megoldás</summary>

**B) 2-way** – a DR-rel és a BDR-rel Full.

</details>

**4.** Melyik paraméternek **nem** kell egyeznie két OSPF szomszéd között?
- A) Area ID
- B) Hello és Dead időzítők
- C) Router ID
- D) Alhálózat

<details><summary>Megoldás</summary>

**C) Router ID** – annak épp **egyedinek** kell lennie.

</details>

**5.** Melyik LSA típust hozza létre minden OSPF router?
- A) Type 1 – Router LSA
- B) Type 2 – Network LSA
- C) Type 3 – Summary LSA
- D) Type 5 – AS External LSA

<details><summary>Megoldás</summary>

**A) Type 1.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

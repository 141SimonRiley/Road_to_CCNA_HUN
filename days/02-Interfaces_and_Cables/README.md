# Day 2 – Interfaces and Cables (Interfészek és kábelek)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 2 |
| **Témakör** | Network Fundamentals |
| **Forrás** | [Day 2 – Interfaces and Cables](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A hálózati eszközök fizikai interfészeinek, az Ethernet-szabványoknak, a réz- (UTP) és optikai kábelek működésének, valamint a megfelelő kábeltípus kiválasztásának megértése. |

> **Videó fejezetei:** Interfaces · Ethernet · Bits and bytes · Ethernet standards · UTP cables · 10BASE-T / 100BASE-TX pinouts · Straight-through & crossover · Auto MDI-X · 1000BASE-T / 10GBASE-T · Fiber-optic connections · Multimode & single-mode fiber · Fiber standards · UTP vs. fiber · Review

> 🧪 **Lab:** [Day 2 Lab – Connecting Devices](lab/LAB.md) (Packet Tracer, kábelezési feladat megoldással)

---

## Tartalom

1. [Interfaces – Interfészek](#1-interfaces--interfészek)
2. [RJ-45 – Ethernet-csatlakozó](#2-rj-45--ethernet-csatlakozó)
3. [Ethernet](#3-ethernet)
4. [Bits and Bytes – Bitek és bájtok](#4-bits-and-bytes--bitek-és-bájtok)
5. [Ethernet Standards – Ethernet-szabványok](#5-ethernet-standards--ethernet-szabványok)
6. [UTP Cables – Sodrott érpáras kábelek](#6-utp-cables--sodrott-érpáras-kábelek)
7. [10BASE-T és 100BASE-TX – Érintkezők és duplex](#7-10base-t-és-100base-tx--érintkezők-és-duplex)
8. [Straight-through Cable – Egyenes kábel](#8-straight-through-cable--egyenes-kábel)
9. [Crossover Cable – Keresztkábel](#9-crossover-cable--keresztkábel)
10. [Auto MDI-X](#10-auto-mdi-x)
11. [1000BASE-T és 10GBASE-T](#11-1000base-t-és-10gbase-t)
12. [Fiber-Optic Connections – Optikai kapcsolatok](#12-fiber-optic-connections--optikai-kapcsolatok)
13. [Multimode és Single-Mode Fiber](#13-multimode-és-single-mode-fiber)
14. [Fiber-Optic Standards – Optikai Ethernet-szabványok](#14-fiber-optic-standards--optikai-ethernet-szabványok)
15. [UTP vs. Fiber – Réz és optika összehasonlítása](#15-utp-vs-fiber--réz-és-optika-összehasonlítása)
16. [Network Engineer szempont – Fizikai hibakeresés](#16-network-engineer-szempont--fizikai-hibakeresés)
17. [Összefoglalás – CCNA vizsgafókusz](#17-összefoglalás--ccna-vizsgafókusz)
18. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Interfaces – Interfészek

### Definíció

A **hálózati interfész (Network Interface)** az a fizikai vagy logikai csatlakozási pont, amelyen keresztül egy eszköz adatot küld és fogad. A számítógépekben ezt **NIC**-nek (Network Interface Card) hívjuk, a switcheken és routereken egyszerűen **port**nak vagy interfésznek.

| Interfész | Mire való? |
|---|---|
| **RJ-45 Ethernet port** | Rézalapú (UTP) Ethernet-kábel csatlakoztatása |
| **SFP / SFP+ port** | Cserélhető transceiver modul fogadása (jellemzően optikához) |
| **Console port** | Az eszköz helyi menedzsmentje (CLI elérése, lásd Day 4), nem adatforgalomra |

### Cisco interfészek elnevezése

| Teljes név | Rövidítés | Névleges sebesség |
|---|---|---|
| Ethernet | `Et` / `e` | 10 Mbps |
| FastEthernet | `Fa` / `f` | 100 Mbps |
| GigabitEthernet | `Gi` / `g` | 1 Gbps |
| TenGigabitEthernet | `Te` | 10 Gbps |
| TwentyFiveGigE | `Twe` | 25 Gbps |
| HundredGigE | `Hu` | 100 Gbps |

Példák:

```text
FastEthernet0/1          → Fa0/1
GigabitEthernet0/0       → Gi0/0
GigabitEthernet1/0/24    → Gi1/0/24   (stack-tag 1 / modul 0 / port 24)
TenGigabitEthernet1/1/1  → Te1/1/1    (uplink modul)
```

> **Network Engineer szempont:** az interfész neve a **maximális** sebességet jelzi, nem az aktuálisat. Egy `Gi` port működhet 100 Mbps-on is, ha a túloldal vagy a kábel csak ennyit tud. Az aktuális sebességet a `show interfaces status` mutatja meg (később részletesen).

---

## 2. RJ-45 – Ethernet-csatlakozó

Az **RJ-45** (Registered Jack 45) a réz Ethernet-kábelek csatlakozójának közismert neve. Technikailag ez egy **8P8C** (8 Position, 8 Contact) moduláris csatlakozó.

- **8 érintkező (pin)** → a kábel **8 rézvezetéke** kapcsolódik hozzá.
- A 8 vezeték **4 sodrott érpárt** (twisted pair) alkot.
- A vezetékek sorrendje (pinout) határozza meg a kábel típusát.

```text
  RJ-45 csatlakozó, a rögzítőfül lefelé, érintkezők felül:

   ┌─────────────────┐
   │ 1 2 3 4 5 6 7 8 │
   │ │ │ │ │ │ │ │ │ │
   └──────┐   ┌──────┘
          └───┘   ← rögzítőfül (clip)
```

---

## 3. Ethernet

### Definíció

Az **Ethernet** vezetékes LAN-technológiák és szabványok családja, amelyet az **IEEE 802.3** szabványcsalád határoz meg. Leírja a fizikai közeget, a sebességet, a kábelhosszt, a jelátvitelt, a keretformátumot és a MAC-címzést.

| OSI-réteg | Az Ethernet szerepe |
|---|---|
| Layer 1 – Physical | Kábel, csatlakozó, elektromos / optikai jel |
| Layer 2 – Data Link | Ethernet-keret (frame), MAC-cím |

> **CCNA vizsgafókusz:** az Ethernet **nem kábeltípus**. Rézen (UTP) és optikán (fiber) is működik, a szabvány neve mondja meg, melyiken.

### Protokollok röviden

A **protokoll** a kommunikáció szabályrendszere (részletesen: Day 3). Egy kommunikációban több protokoll dolgozik együtt:

| Protokoll | Feladat |
|---|---|
| Ethernet | Helyi vezetékes kommunikáció (L1–L2) |
| IP | Logikai címzés, csomagtovábbítás (L3) |
| TCP / UDP | Szállítás (L4) |
| HTTP(S), DNS, DHCP | Alkalmazási szolgáltatások |

---

## 4. Bits and Bytes – Bitek és bájtok

- **Bit** (binary digit): a legkisebb információegység, értéke `0` vagy `1`.
- **Byte**: **8 bit**, pl. `10110010`.

A hálózati sebességet **bit per szekundumban (bps)** mérjük, a fájlméretet viszont **bájtban**.

| Jelölés | Jelentés |
|---|---|
| **b** (kisbetű) | bit |
| **B** (nagybetű) | Byte |

| Mértékegység | Érték |
|---|---|
| 1 Kbps | 1 000 bps |
| 1 Mbps | 1 000 000 bps |
| 1 Gbps | 1 000 000 000 bps |
| 1 Tbps | 1 000 000 000 000 bps |

Átváltás: **bps ÷ 8 = B/s**

| Linksebesség | Elméleti maximum |
|---|---|
| 10 Mbps | 1,25 MB/s |
| 100 Mbps | 12,5 MB/s |
| 1 Gbps | 125 MB/s |
| 10 Gbps | 1 250 MB/s |

### Bandwidth, Throughput, Goodput

| Fogalom | Jelentés |
|---|---|
| **Bandwidth** (sávszélesség) | A link névleges kapacitása |
| **Throughput** | Ténylegesen átvitt adatmennyiség időegység alatt |
| **Goodput** | Hasznos alkalmazásadat (fejlécek, újraküldések nélkül) |

Mindig: Goodput < Throughput ≤ Bandwidth.

---

## 5. Ethernet Standards – Ethernet-szabványok

### A név felépítése

```text
   1000 BASE - T
    │     │    └─ közeg:   T = Twisted pair (réz)
    │     └────── jelátvitel: Baseband (alapsávi)
    └──────────── sebesség: 1000 Mbps
```

### Réz Ethernet-szabványok

| Köznapi név | Szabvány | IEEE | Sebesség | Max. táv |
|---|---|---|---|---|
| Ethernet | 10BASE-T | 802.3i | 10 Mbps | 100 m |
| Fast Ethernet | 100BASE-TX | 802.3u | 100 Mbps | 100 m |
| Gigabit Ethernet | 1000BASE-T | 802.3ab | 1 Gbps | 100 m |
| 10 Gig Ethernet | 10GBASE-T | 802.3an | 10 Gbps | 100 m* |

\* 10GBASE-T-nél a 100 m-hez **Cat6A** kábel kell.

> **CCNA vizsgafókusz:** tudd a szabvány nevét, IEEE-számát, sebességét és a **100 m** réz-korlátot.

---

## 6. UTP Cables – Sodrott érpáras kábelek

### Definíció

Az **UTP (Unshielded Twisted Pair)** árnyékolatlan, sodrott érpáras rézkábel: **8 vezeték, 4 érpár** (narancs, zöld, kék, barna; mindegyik egy szín + fehér-szín vezetékből).

### Miért sodrottak?

A sodrás csökkenti:

| Jelenség | Jelentés |
|---|---|
| **EMI** – Electromagnetic Interference | Külső elektromágneses zavar |
| **Crosstalk** | Áthallás a szomszédos érpárok között |

A távolsággal a jel gyengül, ez az **attenuation** (csillapítás), ezért a 100 m-es korlát.

| Típus | Jellemző |
|---|---|
| **UTP** | Nincs fémárnyékolás, irodában a leggyakoribb |
| **STP / FTP** | Árnyékolt, ipari vagy zajos környezetbe, földelést igényel |

### Kábelkategóriák

| Kategória | Jellemző sebesség | Táv |
|---|---|---|
| Cat5 | 100 Mbps | 100 m |
| Cat5e | 1 Gbps | 100 m |
| Cat6 | 1 Gbps (10 Gbps kb. 55 m-ig) | 100 m |
| Cat6A | 10 Gbps | 100 m |
| Cat8 | 25 / 40 Gbps | 30 m |

> **Network Engineer szempont:** strukturált kábelezésnél a 100 m-es csatorna jellemzően **90 m fix kábel + összesen 10 m patch kábel**.

---

## 7. 10BASE-T és 100BASE-TX – Érintkezők és duplex

A 10BASE-T és a 100BASE-TX a 4 érpárból csak **2-t** használ: egyet adásra (**TX**), egyet vételre (**RX**). A pinek: **1, 2, 3, 6**.

| Pin | PC / Router / Firewall (**MDI**) | Switch / Hub (**MDI-X**) |
|---|---|---|
| 1 | TX+ | RX+ |
| 2 | TX− | RX− |
| 3 | RX+ | TX+ |
| 6 | RX− | TX− |
| 4, 5, 7, 8 | nem használt | nem használt |

Szabály: az egyik eszköz **TX**-ének a másik **RX**-ére kell érkeznie.

```mermaid
flowchart LR
    subgraph PC["PC (MDI)"]
      P12["Pin 1,2 – TX"]
      P36["Pin 3,6 – RX"]
    end
    subgraph SW["Switch (MDI-X)"]
      S12["Pin 1,2 – RX"]
      S36["Pin 3,6 – TX"]
    end
    P12 -- adás --> S12
    S36 -- adás --> P36
```

### Half-duplex és Full-duplex

| Üzemmód | Működés |
|---|---|
| **Half-duplex** | Egyszerre csak egy irányban (pl. hub) |
| **Full-duplex** | Egyszerre küld és fogad (modern switchelt hálózat) |

Egy 100 Mbps full-duplex link egyszerre **100 Mbps-ot küld és 100 Mbps-ot fogad**.

---

## 8. Straight-through Cable – Egyenes kábel

### Definíció

A **straight-through** kábel mindkét végén **azonos** bekötésű: pin 1 → pin 1, pin 2 → pin 2 stb. Mindkét vég T568A vagy mindkét vég T568B.

### T568A és T568B színsorrend

| Pin | T568A | T568B |
|---|---|---|
| 1 | fehér-zöld | fehér-narancs |
| 2 | zöld | narancs |
| 3 | fehér-narancs | fehér-zöld |
| 4 | kék | kék |
| 5 | fehér-kék | fehér-kék |
| 6 | narancs | zöld |
| 7 | fehér-barna | fehér-barna |
| 8 | barna | barna |

A két szabvány között csak a **narancs és a zöld érpár** helye cserélődik.

```text
  Straight-through (10/100 Mbps)

  PC (MDI)                Switch (MDI-X)
  1 TX+ ─────────────────── 1 RX+
  2 TX− ─────────────────── 2 RX−
  3 RX+ ─────────────────── 3 TX+
  6 RX− ─────────────────── 6 TX−
```

**Használat:** **eltérő** típusú eszközök (MDI ↔ MDI-X) között.

| Kapcsolat | Kábel |
|---|---|
| PC – Switch | Straight-through |
| Router – Switch | Straight-through |
| Server – Switch | Straight-through |
| PC – Hub | Straight-through |

---

## 9. Crossover Cable – Keresztkábel

### Definíció

A **crossover** kábelben a TX és RX érpár **fel van cserélve**: egyik vége T568A, a másik T568B.

| Egyik vég | Másik vég |
|---|---|
| Pin 1 | Pin 3 |
| Pin 2 | Pin 6 |
| Pin 3 | Pin 1 |
| Pin 6 | Pin 2 |

```text
  Crossover (10/100 Mbps)

  Router (MDI)            Router (MDI)
  1 TX+ ──────╲  ╱──────── 1 TX+
  2 TX− ─────╲ ╲╱ ╱─────── 2 TX−
  3 RX+ ─────╱ ╱╲ ╲─────── 3 RX+
  6 RX− ──────╱  ╲──────── 6 RX−
     (1↔3, 2↔6 keresztezve)
```

**Használat:** **azonos** típusú eszközök (MDI ↔ MDI vagy MDI-X ↔ MDI-X) között.

| Kapcsolat | Kábel |
|---|---|
| PC – PC | Crossover |
| PC – Router | Crossover |
| Router – Router | Crossover |
| Switch – Switch | Crossover |
| Switch – Hub, Hub – Hub | Crossover |

```mermaid
flowchart TB
    Q{"Azonos csoportban van<br/>a két eszköz?"}
    Q -- "Nem (MDI ↔ MDI-X)" --> ST["Straight-through"]
    Q -- "Igen (MDI ↔ MDI vagy MDI-X ↔ MDI-X)" --> CO["Crossover"]
    G1["MDI: PC, Router, Server, Firewall"] -.-> Q
    G2["MDI-X: Switch, Hub"] -.-> Q
```

> **CCNA vizsgafókusz:** a vizsgán rákérdezhetnek, melyik kábel kell két eszköz közé. Memo: **különböző → straight, azonos → cross**.

---

## 10. Auto MDI-X

### Definíció

Az **Auto MDI-X** (Automatic Medium-Dependent Interface Crossover) funkcióval az interfész **automatikusan felismeri** a kábel bekötését, és szükség esetén maga cseréli fel a TX/RX pineket.

- Modern eszközökön alapértelmezetten be van kapcsolva.
- Így a gyakorlatban **straight-through és crossover kábel is működik** bármely két eszköz között.
- Sérült vagy rosszul krimpelt kábelt **nem** javít meg.

> **Network Engineer szempont:** a valóságban szinte mindenhol straight-through patch kábelt használnak. A crossover/straight-through szabályt mégis tudni kell a vizsgára és régi eszközökhöz.

---

## 11. 1000BASE-T és 10GBASE-T

A Gigabit és a 10 Gigabit réz Ethernet **mind a 4 érpárt** használja, és **mindegyik érpár kétirányú** (egyszerre küld és fogad).

| Szabvány | Sebesség | Használt érpárok | Kétirányú érpárok |
|---|---|---|---|
| 10BASE-T | 10 Mbps | 2 | Nem |
| 100BASE-TX | 100 Mbps | 2 | Nem |
| 1000BASE-T | 1 Gbps | 4 | Igen |
| 10GBASE-T | 10 Gbps | 4 | Igen |

A Gigabit crossover kábel mind a 4 érpárt keresztezi (1↔3, 2↔6, **4↔7, 5↔8**).

> **Network Engineer szempont:** ha egy Gigabit-link csak **100 Mbps**-on jön fel, gyakori ok egy sérült érpár a 4/5/7/8 pineken: a 100BASE-TX-hez elég 2 jó érpár, a gigabithez mind a 4 kell.

---

## 12. Fiber-Optic Connections – Optikai kapcsolatok

### Definíció

Az **optikai kábel (fiber-optic cable)** **fénnyel** továbbít adatot elektromos jel helyett. Nagy sebességet és nagy távolságot tesz lehetővé, és **nem érzékeny az EMI-re**.

### Felépítése (belülről kifelé)

```text
   ┌───────────────────────────────┐  Outer jacket (külső köpeny)
   │ ┌───────────────────────────┐ │  Strength members (erősítő szálak)
   │ │ ┌───────────────────────┐ │ │  Buffer / coating (védőréteg)
   │ │ │ ┌───────────────────┐ │ │ │  Cladding (héj, más törésmutató)
   │ │ │ │   C O R E (mag)   │ │ │ │  ← itt halad a fény
   │ │ │ └───────────────────┘ │ │ │
   │ │ └───────────────────────┘ │ │
   │ └───────────────────────────┘ │
   └───────────────────────────────┘
```

| Réteg | Feladat |
|---|---|
| Core | A fény itt terjed |
| Cladding | Visszaveri a fényt a magba (teljes visszaverődés) |
| Buffer / Coating | Mechanikai védelem |
| Strength members | Húzószilárdság (pl. kevlar) |
| Outer jacket | Külső védőburkolat |

### Transceiverek (SFP modulok)

Az optikai portba egy **transceiver** (adó-vevő) modul kerül, amely az elektromos jelet fénnyé alakítja és vissza.

| Modul | Jellemző sebesség |
|---|---|
| SFP | 1 Gbps |
| SFP+ | 10 Gbps |
| SFP28 | 25 Gbps |
| QSFP28 | 100 Gbps |

### Két szál: TX és RX

Duplex optikai kapcsolatnál **2 szál** van: az egyiken küld, a másikon fogad. Az egyik oldal **TX**-e a másik **RX**-ére megy.

```mermaid
flowchart LR
    A["Switch A<br/>SFP"] -- "1. szál: TX → RX" --> B["Switch B<br/>SFP"]
    B -- "2. szál: TX → RX" --> A
```

Létezik egyszálas **BiDi** megoldás is, ahol a két irány eltérő hullámhosszon megy.

| Csatlakozó | Jellemző |
|---|---|
| **LC** | Kicsi, SFP-modulokon a leggyakoribb |
| **SC** | Négyszögletes, patch panelen gyakori |
| **ST** | Kerek, bajonettzáras, régebbi rendszerek |

---

## 13. Multimode és Single-Mode Fiber

### Multimode Fiber (MMF)

**Nagyobb magátmérő** (50 vagy 62,5 µm), a fény **több úton (módusban)** halad. A módusok eltérő idő alatt érnek célba (**modal dispersion**), ez korlátozza a távolságot.

```text
  Multimode – a fény több úton pattog:
  ═══════════════════════════════════════  cladding
     ╲    ╱╲    ╱╲    ╱╲    ╱
  ────╲──╱──╲──╱──╲──╱──╲──╱──────→  core (széles)
       ╲╱    ╲╱    ╲╱    ╲╱
  ═══════════════════════════════════════  cladding
```

### Single-Mode Fiber (SMF)

**Kis magátmérő** (kb. 9 µm), a fény **egy úton** halad, nincs modal dispersion, ezért **nagy távolság** érhető el.

```text
  Single-mode – egy egyenes út:
  ═══════════════════════════════════════  cladding
  ───────────────────────────────────→     core (vékony)
  ═══════════════════════════════════════  cladding
```

| Tulajdonság | Multimode (MMF) | Single-Mode (SMF) |
|---|---|---|
| Mag átmérője | 50 / 62,5 µm | ~9 µm |
| Cladding | 125 µm | 125 µm |
| Fényforrás | VCSEL / LED | Lézer |
| Hullámhossz | 850 nm | 1310 / 1550 nm |
| Távolság | Rövidebb (száz m) | Hosszabb (km-ek) |
| Transceiver ára | Olcsóbb | Drágább |
| Köpenyszín (jellemző) | Narancs, türkiz (aqua), lila | Sárga |
| Kategóriák | OM1–OM5 | OS1, OS2 |
| Tipikus használat | Épületen / adatközponton belül | Telephelyek, gerinc, szolgáltató |

> **Network Engineer szempont:** a köpeny színe csak támpont. Mindig a kábel feliratát és a transceiver típusát nézd.

---

## 14. Fiber-Optic Standards – Optikai Ethernet-szabványok

| Szabvány | Sebesség | Kábel | Max. táv |
|---|---|---|---|
| 1000BASE-SX | 1 Gbps | MMF | 220–550 m |
| 1000BASE-LX | 1 Gbps | SMF (MMF is) | 5 km (MMF: 550 m) |
| 10GBASE-SR | 10 Gbps | MMF | 400 m (OM4) |
| 10GBASE-LR | 10 Gbps | SMF | 10 km |
| 10GBASE-ER | 10 Gbps | SMF | 30–40 km |

| Betű | Jelentés |
|---|---|
| **SX** | Short wavelength |
| **LX** | Long wavelength |
| **SR** | Short Reach |
| **LR** | Long Reach |
| **ER** | Extended Reach |

### Távolságok egy pillantásra

```text
  10GBASE-T    (réz)  ■ 100 m
  10GBASE-SR   (MMF)  ■■■■ 400 m
  1000BASE-SX  (MMF)  ■■■■■ 550 m
  1000BASE-LX  (SMF)  ■■■■■■■■■■ 5 km
  10GBASE-LR   (SMF)  ■■■■■■■■■■■■■■ 10 km
  10GBASE-ER   (SMF)  ■■■■■■■■■■■■■■■■■■■■ 40 km
                      (nem arányos skála)
```

> **Network Engineer szempont – optikai kompatibilitás:** a két oldalon egyeznie kell a **szabványnak, a hullámhossznak és a száltípusnak** (pl. SR ↔ SR, MMF-en). Egy SR és egy LR modul ugyanolyan LC csatlakozóval nem fog együttműködni. Nézd a távolságot és az optikai teljesítménykeretet (power budget) is.

---

## 15. UTP vs. Fiber – Réz és optika összehasonlítása

| Szempont | UTP (réz) | Fiber (optika) |
|---|---|---|
| Jel | Elektromos | Fény |
| Max. táv | 100 m | Száz métertől több tíz km-ig |
| EMI-érzékenység | Igen | Nem |
| Lehallgathatóság | Jel kisugárzás miatt könnyebb | Nehezebb |
| PoE (tápellátás) | Igen | Nem |
| Költség | Olcsóbb (kábel, port) | Drágább (transceiver, kábel) |
| Telepítés | Egyszerűbb | Nagyobb gondosság (tisztaság, hajlítási sugár) |
| Csatlakozó | RJ-45 | LC, SC, ST |

### Tipikus vállalati felhasználás

```mermaid
flowchart TB
    CORE["Core switch"] -- "Fiber (SMF/MMF) uplink" --> D1["Distribution / Access switch – 1. emelet"]
    CORE -- "Fiber uplink" --> D2["Access switch – 2. emelet"]
    D1 -- "UTP" --> PC1["PC"]
    D1 -- "UTP + PoE" --> AP["Access Point"]
    D2 -- "UTP + PoE" --> PH["IP-telefon"]
    D2 -- "UTP" --> PC2["PC"]
```

Optika a switchek közötti gerincen, réz a végpontokhoz (PoE miatt is).

---

## 16. Network Engineer szempont – Fizikai hibakeresés

Hibakeresésnél először mindig a **Layer 1**-et nézd: van-e link?

| Tünet | Lehetséges ok |
|---|---|
| Nincs link | Sérült kábel, rossz port, nem kompatibilis SFP |
| 1 Gbps helyett 100 Mbps | Sérült érpár, rossz kábel, kézzel beállított sebesség |
| Időnként megszakad | Laza csatlakozó, sérült kábel, hibás transceiver |
| Nő a CRC-hibák száma | Fizikai átviteli hiba, zavar, duplex-eltérés |
| Optikai link nem jön fel | Felcserélt TX/RX, eltérő modultípus (SR vs. LR) |
| Gyenge optikai jelszint | Szennyezett csatlakozó, túl nagy csillapítás |

Gyakori ellenőrző parancsok (részletesen a Day 9 – Switch Interfaces témakörnél):

```text
Switch# show interfaces status
Switch# show interfaces gigabitEthernet1/0/1
Switch# show interfaces transceiver
```

| Eszköz | Mire jó? |
|---|---|
| **Cable tester** | Réz kábel bekötésének ellenőrzése |
| **Optical power meter** | Optikai jelszint mérése |
| **OTDR** | Optikai szál hibahelyének és csillapításának mérése |

> **Munkavédelem:** aktív optikai portba vagy szálvégbe **soha ne nézz bele**. Az infravörös lézerfény láthatatlan, és szemkárosodást okozhat.

---

## 17. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Ethernet | IEEE 802.3 szabványcsalád, L1–L2 |
| RJ-45 | 8P8C, 8 pin |
| Byte | 8 bit; b = bit, B = Byte |
| UTP | 8 vezeték, 4 sodrott érpár, max. 100 m |
| 10BASE-T / 100BASE-TX | 2 érpár, pin 1,2,3,6 |
| 1000BASE-T / 10GBASE-T | 4 érpár, mind kétirányú |
| MDI | PC, router, server, firewall (TX: 1,2) |
| MDI-X | Switch, hub (TX: 3,6) |
| Straight-through | Azonos bekötés, eltérő eszközök között |
| Crossover | 1↔3, 2↔6, azonos eszközök között |
| Auto MDI-X | Automatikus TX/RX csere |
| MMF | Nagy mag, rövidebb táv, olcsóbb |
| SMF | Kis mag, nagy táv, drágább |
| Transceiver (SFP) | Elektromos ↔ optikai jelátalakító modul |
| Full-duplex | Egyszerre küld és fogad |

| Szabvány | Sebesség | Közeg | Táv |
|---|---|---|---|
| 10BASE-T | 10 Mbps | Réz | 100 m |
| 100BASE-TX | 100 Mbps | Réz | 100 m |
| 1000BASE-T | 1 Gbps | Réz | 100 m |
| 10GBASE-T | 10 Gbps | Réz | 100 m (Cat6A) |
| 1000BASE-SX | 1 Gbps | MMF | 550 m-ig |
| 1000BASE-LX | 1 Gbps | SMF | 5 km |
| 10GBASE-SR | 10 Gbps | MMF | 400 m |
| 10GBASE-LR | 10 Gbps | SMF | 10 km |
| 10GBASE-ER | 10 Gbps | SMF | 40 km |

### Legfontosabb megjegyzendő ismeretek

- Az Ethernet az **IEEE 802.3**, rézen és optikán is működik.
- A réz Ethernet maximális hossza **100 m**.
- **10/100 Mbps: 2 érpár** (pin 1,2,3,6), **1G/10G: 4 érpár**, mind kétirányú.
- **Eltérő eszköz → straight-through, azonos eszköz → crossover.** Az **Auto MDI-X** ezt automatikusan kezeli.
- **MMF = rövid táv, olcsóbb; SMF = nagy táv, drágább.**
- **SX/SR = multimode, LX/LR/ER = single-mode** (az LX MMF-en is mehet).
- Optikánál a két oldalnak **azonos szabványú** transceivert kell használnia.
- Hibakeresést mindig a **fizikai réteggel** kezdj.

> **Kapcsolódó későbbi tananyag:** Day 3 – OSI Model & TCP/IP · Day 4 – Intro to the CLI · Ethernet LAN Switching (Day 5–6) · Switch Interfaces (Day 9) · Power over Ethernet.

---

## Quiz – Ellenőrző kérdések

**1.** Mit jelent az **1000BASE-T** szabványban a „T”?
- A) Optikai kábel
- B) Csavart érpáras (twisted pair) rézkábel
- C) Token Ring
- D) Koaxiális kábel

<details><summary>Megoldás</summary>

**B) Csavart érpáras (twisted pair) rézkábel** – A **T** = twisted pair (UTP); az 1000 = 1000 Mbps, a BASE = baseband.

</details>

**2.** Mely érpárakat használja a 10BASE-T és a 100BASE-TX?
- A) Mind a 4 érpárt
- B) 1-2 és 3-6 tűket (2 érpár)
- C) Csak az 1-2 tűket
- D) 4-5 és 7-8 tűket

<details><summary>Megoldás</summary>

**B) 1-2 és 3-6 tűket (2 érpár)** – A 10/100 Mbps-os szabványok **2 érpárt** (1-2, 3-6) használnak; a gigabites már mind a **4**-et.

</details>

**3.** Mit küld a PC az 1-es és 2-es tűn (10/100 Mbps)?
- A) Fogad (RX)
- B) Küld (TX)
- C) Áramellátás
- D) Semmit

<details><summary>Megoldás</summary>

**B) Küld (TX)** – A **PC és a router** az 1-2-n **küld**, a 3-6-on fogad; a **switch** fordítva – ezért egyenes kábel kell közéjük.

</details>

**4.** Melyik kapcsolathoz kellett hagyományosan **keresztkábel** (crossover)?
- A) PC – switch
- B) Router – switch
- C) Switch – switch
- D) PC – hub

<details><summary>Megoldás</summary>

**C) Switch – switch** – **Azonos típusú** eszközök (switch–switch, PC–PC, router–router, PC–router) közé crossover kell – ma az **Auto MDI-X** ezt megoldja.

</details>

**5.** Melyik optikai szálat használják **nagy távolságra**, keskeny maggal és lézerrel?
- A) Multimode
- B) Single-mode
- C) UTP Cat6
- D) Koax

<details><summary>Megoldás</summary>

**B) Single-mode** – A **single-mode** szál magja keskenyebb, lézerrel kilométereket is áthidal; a multimode rövidebb távra, LED/VCSEL-lel.

</details>

> 🧪 **Gyakorold:** [Day 2 Lab – Connecting Devices](lab/LAB.md)

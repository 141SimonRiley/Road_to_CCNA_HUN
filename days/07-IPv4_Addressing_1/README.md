# Day 7 – IPv4 Addressing, Part 1 (IPv4-címzés, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 7 |
| **Témakör** | Network Fundamentals – IP Addressing |
| **Forrás** | [Day 7 – IPv4 Addressing (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A routing alapgondolatának, az IPv4-cím felépítésének, a bináris számrendszernek és az átváltásoknak, az IPv4-címosztályoknak, a netmasknak, valamint a hálózati és broadcast cím fogalmának megértése. |

> **Videó fejezetei:** OSI Network Layer review · Intro to Routing · IPv4 Header · IPv4 Addresses · Decimal & Hexadecimal review · Binary number system · Binary ↔ Decimal conversion practice · Network & host portion · IPv4 Address Classes · Loopback Addresses · Netmasks · Network Address · Broadcast Address · Review

---

## Tartalom

1. [OSI Network Layer review – Hálózati réteg](#1-osi-network-layer-review--hálózati-réteg)
2. [Intro to Routing – Bevezetés az útválasztásba](#2-intro-to-routing--bevezetés-az-útválasztásba)
3. [IPv4 Header – Az IPv4-fejléc](#3-ipv4-header--az-ipv4-fejléc)
4. [IPv4 Addresses – IPv4-címek](#4-ipv4-addresses--ipv4-címek)
5. [Binary number system – Bináris számrendszer](#5-binary-number-system--bináris-számrendszer)
6. [Binary ↔ Decimal – Átváltás gyakorlás](#6-binary--decimal--átváltás-gyakorlás)
7. [Network & Host portion – Hálózati és hoszt rész](#7-network--host-portion--hálózati-és-hoszt-rész)
8. [IPv4 Address Classes – Címosztályok](#8-ipv4-address-classes--címosztályok)
9. [Loopback Addresses – Loopback címek](#9-loopback-addresses--loopback-címek)
10. [Netmasks – Hálózati maszkok](#10-netmasks--hálózati-maszkok)
11. [Network Address – Hálózati cím](#11-network-address--hálózati-cím)
12. [Broadcast Address – Szórási cím](#12-broadcast-address--szórási-cím)
13. [Network Engineer szempont – Gyors fejszámolás](#13-network-engineer-szempont--gyors-fejszámolás)
14. [Összefoglalás – CCNA vizsgafókusz](#14-összefoglalás--ccna-vizsgafókusz)
15. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. OSI Network Layer review – Hálózati réteg

A **Layer 3 (Network)** feladatai:

- **End-to-end** kapcsolat biztosítása **különböző hálózatok** között (szemben az L2 hop-to-hop működésével).
- **Logikai címzés**: IP-cím.
- **Útvonalválasztás (path selection)** a forrás és a cél között.
- **Routerek** és **multilayer (L3) switchek** működnek ezen a rétegen.

| | Layer 2 | Layer 3 |
|---|---|---|
| Cím | MAC (fizikai) | IP (logikai) |
| Hatókör | Helyi hálózat (hop-to-hop) | Hálózatok között (end-to-end) |
| PDU | Frame | Packet |
| Eszköz | Switch | Router |

---

## 2. Intro to Routing – Bevezetés az útválasztásba

```mermaid
flowchart LR
    subgraph N1["192.168.1.0/24"]
      PC1["PC1<br/>192.168.1.1"] --- SW1["SW1"]
      PC2["PC2<br/>192.168.1.2"] --- SW1
    end
    subgraph N2["192.168.2.0/24"]
      SW2["SW2"] --- PC3["PC3<br/>192.168.2.1"]
      SW2 --- PC4["PC4<br/>192.168.2.2"]
    end
    SW1 --- R1G1["R1 G0/0<br/>192.168.1.254"]
    R1G1 --- R1G2["R1 G0/1<br/>192.168.2.254"]
    R1G2 --- SW2
```

- A router **minden interfésze más hálózatban** van, és mindegyiknek saját IP-címe van.
- PC1 egy másik hálózat (PC3) felé a **routernek** küldi a csomagot, a router pedig továbbítja.
- A keret (L2) a routernél **újraépül**, az IP-csomag (L3) forrás- és célcíme **változatlan** marad.
- A broadcast (pl. ARP) **nem** megy át a routeren.

Részletesen: Day 11 – Routing Fundamentals.

---

## 3. IPv4 Header – Az IPv4-fejléc

Az IPv4-fejléc legalább **20 byte**, sok mezővel (részletesen: Day 10 – IPv4 Header). Most a lényeg:

```text
┌──────────────────────────────────────────────────────────┐
│ Version │ IHL │ DSCP/ECN │ Total Length                   │
│ Identification │ Flags │ Fragment Offset                  │
│ TTL │ Protocol │ Header Checksum                          │
│ Source IP Address          (32 bit)                      │ ◄ ma ez
│ Destination IP Address     (32 bit)                      │ ◄ és ez
│ Options (opcionális)                                     │
└──────────────────────────────────────────────────────────┘
```

- Forrás- és cél-IP: **32 bit** = 4 byte.

---

## 4. IPv4 Addresses – IPv4-címek

Az IPv4-cím **32 bit**, **4 oktetre** (4 × 8 bit) bontva, pontokkal elválasztott decimális formában (**dotted decimal**).

```text
  192      .  168      .  1        .  254
  11000000 .  10101000 .  00000001 .  11111110
  └ 8 bit ┘   └ 8 bit ┘   └ 8 bit ┘   └ 8 bit ┘   = 32 bit
```

- Egy oktett értéke **0–255** (8 bit: 00000000 – 11111111).
- A cím mögötti **`/24`** jelölés (**prefix length**) azt mutatja, hány bit a **hálózati rész**.

---

## 5. Binary number system – Bináris számrendszer

| Rendszer | Alap | Számjegyek |
|---|---|---|
| Decimális | 10 | 0–9 |
| Hexadecimális | 16 | 0–9, A–F |
| **Bináris** | **2** | **0, 1** |

Egy oktett helyiértékei (ezt **fejből** kell tudni):

```text
  Bit:       1     1     1     1     1     1     1     1
  Érték:   128    64    32    16     8     4     2     1
                                        Összesen: 255
```

Jelölés: binárisnál gyakori a `0b` előtag (pl. `0b1010`).

---

## 6. Binary ↔ Decimal – Átváltás gyakorlás

### Binárisból decimálisba

Add össze azokat a helyiértékeket, ahol **1** áll:

```text
  10001111
  128  64  32  16   8   4   2   1
   1    0   0   0   1   1   1   1
  128 +             8 + 4 + 2 + 1 = 143
```

| Bináris | Decimális |
|---|---|
| `01110110` | 64+32+16+4+2 = **118** |
| `11000000` | 128+64 = **192** |
| `10101000` | 128+32+8 = **168** |
| `11111111` | **255** |

### Decimálisból binárisba

Balról jobbra haladva: ha a szám **≥** a helyiérték, írj **1**-et és vond le; különben **0**.

```text
  221
  ≥128? igen → 1, marad 93
  ≥ 64? igen → 1, marad 29
  ≥ 32? nem  → 0
  ≥ 16? igen → 1, marad 13
  ≥  8? igen → 1, marad 5
  ≥  4? igen → 1, marad 1
  ≥  2? nem  → 0
  ≥  1? igen → 1, marad 0
  221 = 11011101
```

| Decimális | Bináris |
|---|---|
| 10 | `00001010` |
| 100 | `01100100` |
| 172 | `10101100` |
| 254 | `11111110` |

> **CCNA vizsgafókusz:** a vizsgán nincs számológép. A bináris ↔ decimális átváltást gyorsan, papíron kell tudni. Gyakorold naponta pár percig!

---

## 7. Network & Host portion – Hálózati és hoszt rész

Az IPv4-cím két részből áll:

```text
   192.168.1 . 254   /24
  └─ Network ─┘└Host┘
     24 bit     8 bit
```

| Rész | Jelentés |
|---|---|
| **Network portion** | Melyik hálózatról van szó. Egy hálózat minden eszközén **azonos**. |
| **Host portion** | Melyik eszköz a hálózaton belül. Egy hálózaton belül **egyedi**. |

Példa `/16` esetén:

```text
   154.78 . 111.32  /16
  └─Net─┘ └─Host─┘
```

Ugyanabba a hálózatba tartozó eszközök **közvetlenül** (switchen át) kommunikálnak, más hálózatba router kell.

---

## 8. IPv4 Address Classes – Címosztályok

Az eredeti (**classful**) IPv4-címzés az **első oktett** alapján osztályokba sorolta a címeket.

| Osztály | Első bit(ek) | Első oktett | Alapértelmezett prefix | Felhasználás |
|---|---|---|---|---|
| **A** | `0` | **0 – 127** | **/8** | Unicast (nagy hálózatok) |
| **B** | `10` | **128 – 191** | **/16** | Unicast (közepes) |
| **C** | `110` | **192 – 223** | **/24** | Unicast (kicsi) |
| **D** | `1110` | 224 – 239 | – | **Multicast** |
| **E** | `1111` | 240 – 255 | – | Kísérleti / fenntartott |

```text
  A:  0xxxxxxx   0–127      N . H . H . H
  B:  10xxxxxx   128–191    N . N . H . H
  C:  110xxxxx   192–223    N . N . N . H
```

> **CCNA vizsgafókusz:** az osztályok első oktett-tartományait és alapértelmezett prefixét **tudni kell**. A modern hálózatok már **classless** (CIDR) címzést használnak (Day 13–15), de a fogalom a vizsgán előjön.

---

## 9. Loopback Addresses – Loopback címek

- Tartomány: **127.0.0.0 – 127.255.255.255** (127.0.0.0/8).
- Saját magunk tesztelésére szolgál: ami ide megy, **nem hagyja el** az eszközt.
- Leggyakoribb: **127.0.0.1** (localhost).

```text
C:\> ping 127.0.0.1
```

Ezért az A osztály **ténylegesen használható** első oktett-tartománya **1 – 126** (a 0 és a 127 fenntartott).

> Ne keverd össze a Cisco routeren konfigurálható **Loopback interfésszel**, ami egy virtuális interfész tetszőleges IP-címmel (Day 11+).

---

## 10. Netmasks – Hálózati maszkok

A **netmask (subnet mask)** a prefixhosszt írja le dotted decimal formában: a hálózati bitek **1-esek**, a hoszt bitek **0-k**.

| Osztály | Prefix | Bináris | Netmask |
|---|---|---|---|
| A | /8 | `11111111.00000000.00000000.00000000` | **255.0.0.0** |
| B | /16 | `11111111.11111111.00000000.00000000` | **255.255.0.0** |
| C | /24 | `11111111.11111111.11111111.00000000` | **255.255.255.0** |

```text
  192.168.1.254 / 24   ==   192.168.1.254  255.255.255.0
```

---

## 11. Network Address – Hálózati cím

Ha a **hoszt rész minden bitje 0**, az a **hálózati cím** (network address, network ID).

```text
  192.168.1.0 /24
  11000000.10101000.00000001.00000000
                             └ hoszt rész = csupa 0 ┘
```

- Magát a hálózatot azonosítja.
- **Nem** adható ki eszköznek.

| Cím | Hálózati cím |
|---|---|
| 192.168.1.254 /24 | 192.168.1.0 |
| 154.78.111.32 /16 | 154.78.0.0 |
| 12.128.251.23 /8 | 12.0.0.0 |

---

## 12. Broadcast Address – Szórási cím

Ha a **hoszt rész minden bitje 1**, az a **broadcast cím**.

```text
  192.168.1.255 /24
  11000000.10101000.00000001.11111111
                             └ hoszt rész = csupa 1 ┘
```

- Az erre küldött csomagot a hálózat **összes** eszköze megkapja.
- L2-n a cél MAC ilyenkor `FFFF.FFFF.FFFF` (Day 6).
- **Nem** adható ki eszköznek.

| Hálózat | Hálózati cím | Broadcast cím |
|---|---|---|
| 192.168.1.0/24 | 192.168.1.0 | 192.168.1.255 |
| 154.78.0.0/16 | 154.78.0.0 | 154.78.255.255 |
| 12.0.0.0/8 | 12.0.0.0 | 12.255.255.255 |

```mermaid
flowchart LR
    A["Hálózati cím<br/>hoszt bitek = 0"] --> B["Kiosztható hoszt címek"] --> C["Broadcast cím<br/>hoszt bitek = 1"]
```

---

## 13. Network Engineer szempont – Gyors fejszámolás

- A /8, /16, /24 hálózatoknál a hálózati és broadcast cím **ránézésre** megvan: a hoszt oktettek 0, illetve 255.
- Konfigurálás előtt mindig ellenőrizd, hogy a kiosztandó cím **nem** hálózati vagy broadcast cím.
- A **privát címtartományok** (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) a későbbi NAT témakörben jönnek (Day 44).

Gyakorló feladat:

```text
  Cím: 172.16.45.200 /16
  Osztály?         → B (172 a 128–191 tartományban)
  Netmask?         → 255.255.0.0
  Hálózati cím?    → 172.16.0.0
  Broadcast cím?   → 172.16.255.255
```

---

## 14. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| IPv4-cím | 32 bit, 4 oktett, dotted decimal |
| Oktett | 8 bit, 0–255 |
| Helyiértékek | 128 64 32 16 8 4 2 1 |
| A osztály | 0–127, /8, 255.0.0.0 |
| B osztály | 128–191, /16, 255.255.0.0 |
| C osztály | 192–223, /24, 255.255.255.0 |
| D osztály | 224–239, multicast |
| E osztály | 240–255, fenntartott |
| Loopback | 127.0.0.0/8 (127.0.0.1) |
| Hálózati cím | Hoszt bitek = 0 |
| Broadcast cím | Hoszt bitek = 1 |

### Legfontosabb megjegyzendő ismeretek

- Az IPv4-cím **32 bit**, hálózati és hoszt részből áll, a határt a **prefix / netmask** adja meg.
- A bináris helyiértékek: **128, 64, 32, 16, 8, 4, 2, 1**. Az átváltást papíron, gyorsan kell tudni.
- **A: 0–127 /8, B: 128–191 /16, C: 192–223 /24, D: multicast, E: fenntartott.**
- A **127.x.x.x** loopback, ezért az A osztály használható tartománya 1–126.
- A **hálózati cím** (csupa 0) és a **broadcast cím** (csupa 1) **nem** adható ki eszköznek.

> **Kapcsolódó későbbi tananyag:** Day 8 – IPv4 Addressing (Part 2): max hosztszám, első/utolsó használható cím, IP-konfiguráció Cisco interfészen · Day 11 – Routing Fundamentals · Day 13–15 – Subnetting.

---

## Quiz – Ellenőrző kérdések

**1.** Mennyi a 11000000 bináris szám decimálisan?
- A) 128
- B) 192
- C) 224
- D) 160

<details><summary>Megoldás</summary>

**B) 192** – 128 + 64 = **192**.

</details>

**2.** Melyik osztályba tartozik a 172.20.5.1 cím?
- A) A
- B) B
- C) C
- D) D

<details><summary>Megoldás</summary>

**B) B** – **B osztály:** első oktett 128–191 (alapmaszk /16).

</details>

**3.** Mi a 10.0.0.0/8-as tartomány alapértelmezett maszkja decimálisan?
- A) 255.255.255.0
- B) 255.255.0.0
- C) 255.0.0.0
- D) 255.255.255.255

<details><summary>Megoldás</summary>

**C) 255.0.0.0** – /8 = **255.0.0.0** (A osztály).

</details>

**4.** Melyik tartomány a **loopback** címeké?
- A) 127.0.0.0/8
- B) 169.254.0.0/16
- C) 10.0.0.0/8
- D) 224.0.0.0/4

<details><summary>Megoldás</summary>

**A) 127.0.0.0/8** – **127.0.0.0 – 127.255.255.255**, saját magunk tesztelésére.

</details>

**5.** Mi a 192.168.10.0/24 hálózat **broadcast** címe?
- A) 192.168.10.0
- B) 192.168.10.1
- C) 192.168.10.254
- D) 192.168.10.255

<details><summary>Megoldás</summary>

**D) 192.168.10.255** – Csupa 1 a hoszt részben: **192.168.10.255**.

</details>

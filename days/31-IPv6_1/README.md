# Day 31 – IPv6 (Part 1) (IPv6 1.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 31 |
| **Témakör** | Network Fundamentals – IPv6 címzés alapjai |
| **Forrás** | [Day 31 – IPv6 (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A hexadecimális számrendszer és a bináris ↔ hex átváltás begyakorlása, az IPv6 bevezetésének okai, az IPv6 cím felépítése, rövidítési és kibontási szabályai, a prefix (hálózati rész) meghatározása, valamint IPv6 címek beállítása Cisco routeren. |

> **Videó fejezetei:** Introduction · Things we'll cover · IPv5 · Hexadecimal review · Binary to Hex practice 1–3 · Hex to Binary practice 1–3 · Why IPv6? · IPv6 intro · IPv6 Address Abbreviation · Expanding Abbreviated IPv6 Addresses · Identifying the IPv6 Prefix · Configuring IPv6 Addresses · Things we covered · Quiz 1–3

> 🧪 **Lab:** [Day 31 Lab – IPv6 Configuration Part 1 (dual-stack hálózat)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [IPv5 – Miért nincs IPv5?](#1-ipv5--miért-nincs-ipv5)
2. [Hexadecimal Review – A hexadecimális számrendszer](#2-hexadecimal-review--a-hexadecimális-számrendszer)
3. [Binary ↔ Hex Practice – Átváltási gyakorlatok](#3-binary--hex-practice--átváltási-gyakorlatok)
4. [Why IPv6? – Miért kell az IPv6?](#4-why-ipv6--miért-kell-az-ipv6)
5. [IPv6 Intro – Az IPv6 cím felépítése](#5-ipv6-intro--az-ipv6-cím-felépítése)
6. [IPv6 Address Abbreviation – Rövidítés](#6-ipv6-address-abbreviation--rövidítés)
7. [Expanding Abbreviated Addresses – Kibontás](#7-expanding-abbreviated-addresses--kibontás)
8. [Identifying the IPv6 Prefix – A prefix meghatározása](#8-identifying-the-ipv6-prefix--a-prefix-meghatározása)
9. [Configuring IPv6 Addresses – IPv6 címek beállítása](#9-configuring-ipv6-addresses--ipv6-címek-beállítása)
10. [Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)](#10-quiz-13--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – IPv6 a gyakorlatban](#11-network-engineer-szempont--ipv6-a-gyakorlatban)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. IPv5 – Miért nincs IPv5?

Az **IPv5** (Internet Stream Protocol, ST) egy kísérleti protokoll volt a 70–80-as évekből, valós idejű (hang/videó) adatfolyamokhoz. Soha nem terjedt el, de a **5-ös verziószámot lefoglalta**, ezért az IPv4 utódja az **IPv6** lett.

> **CCNA vizsgafókusz:** érdekesség, nem vizsgaanyag. A lényeg: IPv4 után IPv6 jön.

---

## 2. Hexadecimal Review – A hexadecimális számrendszer

A **hexadecimális** (16-os) számrendszer 16 számjegyet használ: **0–9** és **A–F**. Egy hex számjegy pontosan **4 bitet** (egy *nibble*-t) ír le.

| Decimális | Bináris | Hex | | Decimális | Bináris | Hex |
|:-:|:-:|:-:|---|:-:|:-:|:-:|
| 0 | 0000 | 0 | | 8 | 1000 | 8 |
| 1 | 0001 | 1 | | 9 | 1001 | 9 |
| 2 | 0010 | 2 | | 10 | 1010 | **A** |
| 3 | 0011 | 3 | | 11 | 1011 | **B** |
| 4 | 0100 | 4 | | 12 | 1100 | **C** |
| 5 | 0101 | 5 | | 13 | 1101 | **D** |
| 6 | 0110 | 6 | | 14 | 1110 | **E** |
| 7 | 0111 | 7 | | 15 | 1111 | **F** |

> **Tipp:** ezt a táblázatot érdemes fejből tudni – a bináris ↔ hex átváltás így csak csoportosítás.

---

## 3. Binary ↔ Hex Practice – Átváltási gyakorlatok

**Bináris → hex:** bontsd **4 bites csoportokra** jobbról balra, és mindegyiket írd át egy hex jegyre.

```text
  1011 0110 0001 1111     →   B 6 1 F    →   B61F
  0010 1100 1010 0000     →   2 C A 0    →   2CA0
```

**Hex → bináris:** minden hex jegyet írj át **4 bitre** (a vezető nullákat is!).

```text
  9E07   →   1001 1110 0000 0111
  4AD    →   0100 1010 1101
```

**Hex → decimális** (ha kell): helyiértékek 16⁰, 16¹, 16²…

```text
  0x2F = 2 × 16 + 15 = 47
```

> **CCNA vizsgafókusz:** az átváltás az **EUI-64** (Day 32) és a **prefix** meghatározás miatt kell.

---

## 4. Why IPv6? – Miért kell az IPv6?

| Probléma / tény | Részlet |
|---|---|
| IPv4 címtér | 32 bit → kb. **4,3 milliárd** cím, ez **elfogyott** |
| IANA → RIR-ek | Az IANA 2011-ben osztotta ki az utolsó /8 blokkokat a regionális regisztereknek (RIR) |
| Átmeneti megoldások | **VLSM**, **privát címek + NAT** (Day 44–45) késleltették a kifogyást |
| Hosszú távú megoldás | **IPv6**: 128 bit → kb. **3,4 × 10³⁸** cím |

**RIR-ek (Regional Internet Registries):** AFRINIC (Afrika), APNIC (Ázsia-Csendes-óceán), ARIN (Észak-Amerika), LACNIC (Latin-Amerika), **RIPE NCC** (Európa, Közel-Kelet – Magyarország is).

---

## 5. IPv6 Intro – Az IPv6 cím felépítése

- **128 bit**, **8 csoportban** (*hextet* / quartet), csoportonként **16 bit = 4 hex jegy**, kettősponttal elválasztva.
- A **prefix hossz** `/` jelöléssel (mint IPv4-nél), tipikusan **/64**: 64 bit hálózat + 64 bit interfész-azonosító.

```text
  2001:0DB8:000A:001B:20A1:0020:0080:34BD /64
  └─────── prefix (64 bit) ──────┘└─ interface ID (64 bit) ─┘
```

| IPv4 | IPv6 |
|---|---|
| 32 bit | **128 bit** |
| Pontozott decimális (4 × 8 bit) | Hexadecimális (8 × 16 bit) |
| Maszk: 255.255.255.0 vagy /24 | Csak **prefix hossz**: /64 |

> A **2001:DB8::/32** a **dokumentációs** prefix (mint IPv4-ben a 192.0.2.0/24) – példákban ezt használjuk.

---

## 6. IPv6 Address Abbreviation – Rövidítés

Két szabály:

1. **Vezető nullák** elhagyhatók egy csoporton belül: `0DB8` → `DB8`, `000A` → `A`, `0000` → `0`.
2. **Egymást követő csupa-nulla csoportok** egy helyen **`::`**-ra cserélhetők – de **csak egyszer** a címben!

```text
  Teljes:     2001:0DB8:0000:0000:0000:0000:0000:0001
  1. szabály: 2001:DB8:0:0:0:0:0:1
  2. szabály: 2001:DB8::1
```

| Szabály (RFC 5952 – ajánlott forma) | Példa |
|---|---|
| Kisbetű ajánlott | `2001:db8::1` |
| Ha több nulla-sorozat van, a **leghosszabbat** rövidítsd | `2001:db8:0:0:1:0:0:0` → `2001:db8:0:0:1::` |
| Egyenlő hosszúaknál a **bal oldalit** | `2001:db8:0:0:1:0:0:1` → `2001:db8::1:0:0:1` |
| Egyetlen `0` csoportot **ne** rövidíts `::`-ra | `2001:db8:0:1:1:1:1:1` (marad) |

> ⚠️ **Gyakori hiba:** a `::` kétszeri használata (`2001::1::5`) **érvénytelen**, mert nem lehet tudni, melyik oldalon hány nulla csoport van.

---

## 7. Expanding Abbreviated Addresses – Kibontás

1. Minden csoportot egészíts ki **4 jegyre** vezető nullákkal.
2. A `::` helyére annyi `0000` csoportot tegyél, hogy összesen **8** csoport legyen.

```text
  FE80::2:3F     → csoportok: FE80 | :: | 2 | 3F  → 3 meglévő, így 5 hiányzik
                 → FE80:0000:0000:0000:0000:0000:0002:003F
  2001:DB8:A::   → 2001:0DB8:000A:0000:0000:0000:0000:0000
```

---

## 8. Identifying the IPv6 Prefix – A prefix meghatározása

A prefix ugyanúgy működik, mint IPv4-ben: a hálózati rész megtartása, a host rész **nullázása**.

- **/64, /48, /32, /16:** egész csoport-határon – egyszerű: tartsd meg az első 4, 3, 2, 1 csoportot, a többi 0.
- **Nem 16-tal osztható prefix** (pl. /56, /60): a határ egy csoporton **belül** van → azt a csoportot át kell váltani binárisra (vagy 4 bites = 1 hex jegy egységekben gondolkodni).

```text
  Cím:     2001:DB8:8B00:1:FB8:379:3C2:A3FA /64
  Prefix:  2001:DB8:8B00:1::/64

  Cím:     2001:DB8:8B00:1:FB8:379:3C2:A3FA /48
  Prefix:  2001:DB8:8B00::/48

  Cím:     2001:DB8:1234:5678::1 /56
           4. csoport: 5678 → az első 8 bit (56 = 48 + 8) marad: 56, a többi 0 → 5600
  Prefix:  2001:DB8:1234:5600::/56
```

> **Gyorstipp:** a prefix minden 4 bitje = 1 hex jegy. /56 = 14 hex jegy marad (3 teljes csoport + 2 jegy a 4.-ből).

---

## 9. Configuring IPv6 Addresses – IPv6 címek beállítása

```text
R1(config)# ipv6 unicast-routing                 ! IPv6 csomagtovábbítás engedélyezése
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:0:0::1/64
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# ipv6 address 2001:db8:0:1::1/64
R1(config-if)# no shutdown
```

| Parancs | Mit mutat / csinál |
|---|---|
| `ipv6 unicast-routing` | Nélküle a router **hosztként** viselkedik IPv6-ban, nem routol |
| `show ipv6 interface brief` | Interfészek, állapot, **link-local** és **global** címek |
| `show ipv6 interface g0/0` | Részletes infó (multicast csoportok stb.) |
| `show ipv6 route` | IPv6 routing tábla |

```text
R1# show ipv6 interface brief
GigabitEthernet0/0     [up/up]
    FE80::2D0:97FF:FE12:3401
    2001:DB8::1
GigabitEthernet0/1     [up/up]
    FE80::2D0:97FF:FE12:3402
    2001:DB8:0:1::1
```

> Az IPv6 cím beállításakor az interfész automatikusan kap egy **link-local** (`FE80::`) címet is – erről Day 32-ben lesz szó. A routing táblában a **C** (connected) mellett itt is megjelenik az **L** (local, /128) route.

---

## 10. Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Rövidítsd le: `2001:0DB8:0000:0000:00A0:0000:0000:0001`

<details><summary>Megoldás</summary>

Két kétcsoportos nulla-sorozat van, egyenlő hosszúak → a **bal oldalit** rövidítjük: **`2001:DB8::A0:0:0:1`**.

</details>

### Quiz 2

Bontsd ki: `FE80::C:1:20`

<details><summary>Megoldás</summary>

4 meglévő csoport (FE80, C, 1, 20) → a `::` helyére 4 nulla csoport kerül:
**`FE80:0000:0000:0000:0000:000C:0001:0020`**.

</details>

### Quiz 3

Mi a prefix? `2001:DB8:AB12:3C4D:1::7 /60`

<details><summary>Megoldás</summary>

/60 = 15 hex jegy marad (3 teljes csoport = 12 jegy + a 4. csoport első 3 jegye). 3C4D → 3C40.
**`2001:DB8:AB12:3C40::/60`**

</details>

---

## 11. Network Engineer szempont – IPv6 a gyakorlatban

- A szolgáltatók ügyfeleknek tipikusan **/48** vagy **/56** prefixet adnak, ezt az ügyfél **/64**-es alhálózatokra bontja (egy /48-ból 65 536 db /64).
- LAN-okon mindig **/64**-et használj – a SLAAC (Day 33) és az EUI-64 (Day 32) erre épít.
- Sok hálózatban **dual-stack** fut: IPv4 és IPv6 egyszerre ugyanazon az interfészen.
- Hibakeresésnél gyakori, hogy elfelejtik az `ipv6 unicast-routing`-ot – a címek megvannak, mégsem megy a routing.

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Hex jegy | 4 bit (nibble), 0–9, A–F |
| IPv6 cím | 128 bit, 8 × 16 bites csoport, hex |
| Rövidítés | Vezető nullák elhagyása; `::` csak **egyszer**, a leghosszabb (egyenlőnél a bal) nulla-sorozatra |
| Kibontás | Csoportok 4 jegyre, `::` → hiányzó nulla csoportok (összesen 8) |
| Prefix | Hálózati rész, host bitek nullázva; tipikus LAN prefix **/64** |
| Dokumentációs prefix | 2001:DB8::/32 |
| Konfiguráció | `ipv6 unicast-routing`, `ipv6 address X/Y` |
| Ellenőrzés | `show ipv6 interface brief`, `show ipv6 route` |

### Legfontosabb megjegyzendő ismeretek

- **`::` csak egyszer** szerepelhet egy címben.
- A prefix meghatározásához csoporton belüli határnál hex jegyekben (4 bit) számolj.
- Router IPv6 routinghoz **`ipv6 unicast-routing`** kell.

> **Kapcsolódó későbbi tananyag:** Day 32 – IPv6 Part 2 (EUI-64, címtípusok) · Day 33 – IPv6 Part 3 (fejléc, NDP, SLAAC, statikus route-ok) · Day 44–45 – NAT.

> 🧪 **Gyakorold:** [Day 31 Lab – IPv6 Configuration Part 1 (dual-stack hálózat)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Hány bitből áll egy IPv6 cím, és hány csoportra oszlik?
- A) 64 bit, 4 csoport
- B) 128 bit, 8 csoport
- C) 128 bit, 16 csoport
- D) 256 bit, 8 csoport

<details><summary>Megoldás</summary>

**B)** 128 bit, 8 × 16 bites csoport.

</details>

**2.** Melyik érvényes IPv6 cím?
- A) 2001:DB8::1::5
- B) 2001:DB8:G::1
- C) 2001:DB8:0:1::A
- D) 2001:DB8:12345::1

<details><summary>Megoldás</summary>

**C)** – A: kétszer `::`; B: G nem hex jegy; D: egy csoport max. 4 jegy.

</details>

**3.** Mi a `2001:DB8:1:2:3:4:5:6/48` cím prefixe?
- A) 2001:DB8::/48
- B) 2001:DB8:1::/48
- C) 2001:DB8:1:2::/48
- D) 2001::/48

<details><summary>Megoldás</summary>

**B)** – /48 = az első 3 csoport.

</details>

**4.** Melyik parancs szükséges ahhoz, hogy egy Cisco router IPv6 csomagokat továbbítson?
- A) `ip routing`
- B) `ipv6 enable`
- C) `ipv6 unicast-routing`
- D) `ipv6 routing enable`

<details><summary>Megoldás</summary>

**C) `ipv6 unicast-routing`.**

</details>

**5.** Mi a `1101 0011 1010 0110` bináris szám hexadecimális alakja?
- A) D3A6
- B) C3A6
- C) D3B6
- D) 3DA6

<details><summary>Megoldás</summary>

**A)** 1101 = D, 0011 = 3, 1010 = A, 0110 = 6.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

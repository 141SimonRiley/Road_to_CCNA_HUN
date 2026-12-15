# Day 32 – IPv6 (Part 2) (IPv6 2.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 32 |
| **Témakör** | Network Fundamentals – EUI-64, IPv6 címtípusok |
| **Forrás** | [Day 32 – IPv6 (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az EUI-64 interfész-azonosító képzése és beállítása (a 7. bit megfordításának okával), valamint az IPv6 címtípusok ismerete: global unicast, unique local, link-local, multicast (scope-okkal), anycast és egyéb speciális címek. |

> **Videó fejezetei:** Introduction · Things we'll cover · EUI-64 · EUI-64 Conversion practice · EUI-64 Configuration · EUI-64: Why convert the 7th bit? · Global Unicast addresses · Unique Local addresses · Link Local addresses · Multicast addresses · Multicast address Scopes · Anycast addresses · Other IPv6 addresses · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 32 Lab – IPv6 Configuration Part 2 (EUI-64, link-local, statikus route)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [EUI-64 – Interfész-azonosító MAC-címből](#1-eui-64--interfész-azonosító-mac-címből)
2. [EUI-64 Conversion Practice – Átváltási gyakorlat](#2-eui-64-conversion-practice--átváltási-gyakorlat)
3. [EUI-64 Configuration – Beállítás](#3-eui-64-configuration--beállítás)
4. [Why Convert the 7th Bit? – Miért fordítjuk meg a 7. bitet?](#4-why-convert-the-7th-bit--miért-fordítjuk-meg-a-7-bitet)
5. [Global Unicast Addresses – Globális unicast címek](#5-global-unicast-addresses--globális-unicast-címek)
6. [Unique Local Addresses – Egyedi helyi címek](#6-unique-local-addresses--egyedi-helyi-címek)
7. [Link-Local Addresses – Link-local címek](#7-link-local-addresses--link-local-címek)
8. [Multicast Addresses & Scopes – Multicast címek és hatókörök](#8-multicast-addresses--scopes--multicast-címek-és-hatókörök)
9. [Anycast Addresses – Anycast címek](#9-anycast-addresses--anycast-címek)
10. [Other IPv6 Addresses – Egyéb IPv6 címek](#10-other-ipv6-addresses--egyéb-ipv6-címek)
11. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#11-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
12. [Network Engineer szempont – Címtípusok a gyakorlatban](#12-network-engineer-szempont--címtípusok-a-gyakorlatban)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. EUI-64 – Interfész-azonosító MAC-címből

Az **EUI-64** (Extended Unique Identifier) módszer a 48 bites **MAC-címből** 64 bites **interfész-azonosítót** (interface ID) készít, így a /64 prefixhez nem kell kézzel host részt írni.

**Lépések:**

1. A MAC-címet **kettévágjuk** középen (2 × 24 bit).
2. A közepére beszúrjuk: **`FFFE`**.
3. Az első bájt **7. bitjét megfordítjuk** (U/L bit): 0 → 1, 1 → 0.

```text
  MAC:              1234.5678.90AB
  1. Kettévágás:    123456 | 7890AB
  2. FFFE beszúrás: 123456 FFFE 7890AB
  3. 7. bit:        12 = 0001 0010  →  0001 0000 = 10
  Interface ID:     1034:56FF:FE78:90AB
```

> **Gyorstipp a 7. bithez:** az első bájt **második hex jegyét** kell nézni, és **±2**:
> 0↔2, 1↔3, 4↔6, 5↔7, 8↔A, 9↔B, C↔E, D↔F.

---

## 2. EUI-64 Conversion Practice – Átváltási gyakorlat

| MAC | Interface ID (EUI-64) |
|---|---|
| `0050.56C0.0001` | `0250:56FF:FEC0:0001` (00 → 02) |
| `A8B4.56FE.12CD` | `AAB4:56FF:FEFE:12CD` (A8 → AA) |
| `D2AA.1B3C.4D5E` | `D0AA:1BFF:FE3C:4D5E` (D2 → D0) |

Teljes cím prefix 2001:DB8:1:1::/64 esetén az első sorból: `2001:DB8:1:1:250:56FF:FEC0:1`.

---

## 3. EUI-64 Configuration – Beállítás

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:0:0::/64 eui-64
R1(config-if)# no shutdown

R1# show ipv6 interface brief
GigabitEthernet0/0     [up/up]
    FE80::EF8:22FF:FE36:8500
    2001:DB8::EF8:22FF:FE36:8500
```

> Csak a **prefixet** adod meg (`/64` + `eui-64`), a host részt a router számolja ki az interfész MAC-címéből. A link-local címet is EUI-64-gyel képzi a router.

---

## 4. Why Convert the 7th Bit? – Miért fordítjuk meg a 7. bitet?

A MAC-cím első bájtjának 7. bitje az **U/L bit** (Universal/Local):

| U/L bit (MAC-ben) | Jelentés |
|:-:|---|
| **0** | **UAA** – Universally Administered Address (gyártó által beégetett, egyedi) |
| **1** | **LAA** – Locally Administered Address (kézzel beállított) |

Az EUI-64 interfész-azonosítóban a jelentés **fordított**: **1 = univerzálisan egyedi**, 0 = helyi. Ezért fordítjuk meg: egy gyári MAC-ből (0) így „univerzális” (1) interfész-azonosító lesz. (Ezt az eredeti, *modified EUI-64* definíció írja elő – a vizsgán elég tudni, hogy **megfordítjuk**.)

```text
  Első bájt bitjei:  b1 b2 b3 b4 b5 b6 [b7] b8
                                     ↑ U/L bit
```

---

## 5. Global Unicast Addresses – Globális unicast címek

- **Nyilvános**, az interneten routolható címek (mint az IPv4 publikus címek).
- Eredetileg a **2000::/3** tartomány (2000:: – 3FFF:…) – ma már a teljes, nem fenntartott tér global unicast, de a vizsgára a **2000::/3** a válasz.

```text
  | Global Routing Prefix (48) | Subnet ID (16) |   Interface ID (64)   |
  |      ISP/RIR-től kapott     | saját alhálózat |   host azonosító      |
```

> Egy /48-ból a 16 bites subnet ID-val **65 536** db /64 alhálózat készíthető.

---

## 6. Unique Local Addresses – Egyedi helyi címek

- **Privát** címek (mint IPv4-ben a 10.0.0.0/8 stb.), **nem** routolhatók az interneten.
- Tartomány: **FC00::/7**, de a 8. bitnek **1**-nek kell lennie → a gyakorlatban **FD00::/8**.
- A következő **40 bit** a **Global ID** – **véletlenszerűen** kell generálni, hogy két cég összevonásakor ne ütközzenek a címek.

```text
  | FD (8) | Global ID (40, véletlen) | Subnet ID (16) | Interface ID (64) |
```

---

## 7. Link-Local Addresses – Link-local címek

- **Automatikusan** keletkezik minden IPv6-ot használó interfészen (EUI-64-gyel vagy véletlenszerűen).
- Tartomány: **FE80::/10** (a gyakorlatban FE80::/64 – a 10. bit utáni 54 bit 0).
- Csak az **adott linken** érvényes: a router **nem továbbítja** más hálózatba.

| Mire használjuk? | |
|---|---|
| Routing protokollok | OSPFv3 és EIGRPv6 szomszédok link-local címekről kommunikálnak |
| Next hop | Statikus route next-hopja lehet (Day 33) |
| NDP | Neighbor Discovery (Day 33) |

```text
R1(config-if)# ipv6 enable                   ! csak link-local címet ad (global nélkül)
R1(config-if)# ipv6 address fe80::1 link-local   ! kézi link-local
```

---

## 8. Multicast Addresses & Scopes – Multicast címek és hatókörök

- Tartomány: **FF00::/8**. IPv6-ban **nincs broadcast** – helyette multicast.

| Cél | IPv6 cím | IPv4 megfelelő |
|---|---|---|
| Minden node | **FF02::1** | 255.255.255.255 / 224.0.0.1 |
| Minden router | **FF02::2** | 224.0.0.2 |
| OSPF routerek | **FF02::5** | 224.0.0.5 |
| OSPF DR/BDR | **FF02::6** | 224.0.0.6 |
| RIP routerek | **FF02::9** | 224.0.0.9 |
| EIGRP routerek | **FF02::A** | 224.0.0.10 |

**Multicast scope** (hatókör) – a cím 4. hex jegye (FF0**X**):

| Scope | Prefix | Hatókör |
|---|---|---|
| Interface-local | **FF01** | Csak az eszközön belül (loopback) |
| **Link-local** | **FF02** | Az adott linken, routerek nem továbbítják |
| Site-local | **FF05** | Egy telephely, routerek továbbítják, de nem lép ki a site-ból |
| Organization-local | **FF08** | Egy szervezet több telephelye |
| Global | **FF0E** | Nincs korlát, interneten is routolható |

---

## 9. Anycast Addresses – Anycast címek

- **One-to-one-of-many:** **több eszköz ugyanazt a címet** viseli, és a csomag a routing szerint **legközelebbi** eszközhöz megy.
- **Nincs külön tartomány** – egy normál unicast címet állítunk be több eszközön, `anycast` kulcsszóval.

```text
R1(config-if)# ipv6 address 2001:db8:1:1::99/128 anycast
```

| Típus | Kapcsolat |
|---|---|
| Unicast | One-to-one |
| Broadcast (csak IPv4) | One-to-all |
| Multicast | One-to-many (csoport) |
| **Anycast** | **One-to-one-of-many** (legközelebbi) |

---

## 10. Other IPv6 Addresses – Egyéb IPv6 címek

| Cím | Jelentés | IPv4 megfelelő |
|---|---|---|
| **`::`** (::/128) | Unspecified – még nincs cím (pl. DHCP/DAD előtt); a default route **::/0** | 0.0.0.0 |
| **`::1`** (::1/128) | **Loopback** | 127.0.0.0/8 |

---

## 11. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi az EUI-64 interfész-azonosító a `00E0.F7A1.3B2C` MAC-címből?

<details><summary>Megoldás</summary>

00E0F7 | FFFE | A13B2C → első bájt 00 → **02** → **`02E0:F7FF:FEA1:3B2C`**.

</details>

### Quiz 2

Melyik címtípus: `FD4B:23A1:9C00:1::10`?

<details><summary>Megoldás</summary>

**Unique local** (FD00::/8).

</details>

### Quiz 3

Melyik címtípus: `FE80::2E0:F7FF:FEA1:3B2C`?

<details><summary>Megoldás</summary>

**Link-local** (FE80::/10) – ráadásul EUI-64-gyel képezve (FF:FE a közepén).

</details>

### Quiz 4

Milyen scope-ú a `FF05::2` multicast cím, és kiknek szól?

<details><summary>Megoldás</summary>

**Site-local** scope, **minden routernek** (::2) a telephelyen belül.

</details>

### Quiz 5

Melyik címtípus esetén kapja a csomagot a több azonos című eszköz közül a legközelebbi?

<details><summary>Megoldás</summary>

**Anycast.**

</details>

---

## 12. Network Engineer szempont – Címtípusok a gyakorlatban

- A **link-local** cím mindig ott van – a `show ipv6 interface brief` első sora. Hibakeresésnél ne keverd össze a globális címmel.
- Az EUI-64 cím **elárulja a MAC-címet** (FF:FE a közepén) – adatvédelmi okból a kliensek (Windows, macOS) inkább **véletlenszerű** interface ID-t (privacy extensions) használnak. Routereken, szervereken jellemzően **kézi** címet adunk.
- Router link-local címét sokan kézzel `FE80::1`-re állítják: könnyebb olvasni a routing táblát és a next hopot.
- ULA-t belső szolgáltatásokra használnak, de IPv6-ban a NAT nem jellemző – általában global unicast címet kap minden.

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| EUI-64 | MAC kettévágás + **FFFE** + **7. bit megfordítása** |
| Konfig | `ipv6 address <prefix>/64 eui-64` |
| Global unicast | **2000::/3**, nyilvános |
| Unique local | **FC00::/7** (gyakorlatban **FD00::/8**), privát, 40 bites véletlen Global ID |
| Link-local | **FE80::/10**, automatikus, nem routolható |
| Multicast | **FF00::/8**; FF02::1 all nodes, FF02::2 all routers, ::5/::6 OSPF, ::9 RIP, ::A EIGRP |
| Scope | FF01 interface · FF02 link · FF05 site · FF08 org · FF0E global |
| Anycast | Ugyanaz a cím több eszközön, legközelebbi kapja; `anycast` kulcsszó |
| `::` / `::1` | Unspecified / loopback |

### Legfontosabb megjegyzendő ismeretek

- EUI-64: **FFFE** a közepére, **7. bit flip** (első bájt 2. hex jegye ±2).
- A címtípusokat a **prefixükről** kell felismerni (2000::/3, FD, FE80, FF).
- IPv6-ban **nincs broadcast**.

> **Kapcsolódó későbbi tananyag:** Day 33 – IPv6 Part 3 (fejléc, solicited-node multicast, NDP, SLAAC, statikus route-ok) · Day 26–28 – OSPF (multicast címek) · Day 44 – NAT.

> 🧪 **Gyakorold:** [Day 32 Lab – IPv6 Configuration Part 2 (EUI-64, link-local, statikus route)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik lépés **nem** része az EUI-64 képzésnek?
- A) A MAC-cím kettévágása
- B) FFFE beszúrása középre
- C) A 7. bit megfordítása
- D) A MAC-cím utolsó bájtjának nullázása

<details><summary>Megoldás</summary>

**D)**

</details>

**2.** Melyik tartomány a link-local címeké?
- A) FC00::/7
- B) FE80::/10
- C) FF00::/8
- D) 2000::/3

<details><summary>Megoldás</summary>

**B) FE80::/10.**

</details>

**3.** Mi a FF02::2 multicast cím célcsoportja?
- A) Minden node a linken
- B) Minden router a linken
- C) OSPF DR/BDR routerek
- D) EIGRP routerek

<details><summary>Megoldás</summary>

**B)** All routers, link-local scope.

</details>

**4.** Melyik címtípust használja egy cég belső, interneten nem routolható hálózatához (IPv4 privát címek megfelelője)?
- A) Global unicast
- B) Link-local
- C) Unique local
- D) Anycast

<details><summary>Megoldás</summary>

**C) Unique local** (FD00::/8).

</details>

**5.** Melyik az IPv6 loopback címe?
- A) ::
- B) ::1
- C) FE80::1
- D) FF01::1

<details><summary>Megoldás</summary>

**B) ::1.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

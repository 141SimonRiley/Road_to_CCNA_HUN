# Day 13 – Subnetting, Part 1 (Alhálózatokra bontás, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 13 |
| **Témakör** | Network Fundamentals – IPv4 Addressing and Subnetting |
| **Forrás** | [Day 13 – Subnetting (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, miért pazarló a classful címzés, mi a CIDR, hogyan számolható ki egy alhálózat használható címeinek száma, mire jó a /31 és a /32, valamint egy C osztályú hálózat egyenlő méretű alhálózatokra bontása. |

> **Videó fejezetei:** IPv4 Address Classes · IPv4 Address Assignment · CIDR · Number of usable addresses per subnet · CIDR: /31 · CIDR: /32 · CIDR Notation · Subnetting Scenario

---

## Tartalom

1. [IPv4 Address Classes – Címosztályok (ismétlés)](#1-ipv4-address-classes--címosztályok-ismétlés)
2. [IPv4 Address Assignment – Ki osztja ki a címeket?](#2-ipv4-address-assignment--ki-osztja-ki-a-címeket)
3. [CIDR – Classless Inter-Domain Routing](#3-cidr--classless-inter-domain-routing)
4. [Number of usable addresses per subnet – Használható címek száma](#4-number-of-usable-addresses-per-subnet--használható-címek-száma)
5. [CIDR: /31 – Point-to-point linkek](#5-cidr-31--point-to-point-linkek)
6. [CIDR: /32 – Egyetlen hoszt](#6-cidr-32--egyetlen-hoszt)
7. [CIDR Notation – Prefix és netmask táblázat](#7-cidr-notation--prefix-és-netmask-táblázat)
8. [Subnetting Scenario – Alhálózatokra bontás a gyakorlatban](#8-subnetting-scenario--alhálózatokra-bontás-a-gyakorlatban)
9. [Network Engineer szempont – Címtervezés](#9-network-engineer-szempont--címtervezés)
10. [Összefoglalás – CCNA vizsgafókusz](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. IPv4 Address Classes – Címosztályok (ismétlés)

| Osztály | Első oktett | Alapértelmezett prefix | Hosztok hálózatonként |
|---|---|---|---|
| **A** | 0 – 127 | /8 | 16 777 214 |
| **B** | 128 – 191 | /16 | 65 534 |
| **C** | 192 – 223 | /24 | 254 |
| D | 224 – 239 | – | Multicast |
| E | 240 – 255 | – | Fenntartott |

A gond: a classful címzés **csak három méretet** ismer. Ha egy cégnek 5000 hoszt kell, egy C (254) kevés, egy B (65 534) pedig **hatalmas pazarlás**: több mint 60 000 cím kihasználatlan marad.

---

## 2. IPv4 Address Assignment – Ki osztja ki a címeket?

| Szervezet | Szerep |
|---|---|
| **IANA** – Internet Assigned Numbers Authority | A globális IPv4-címtér kezelése, nagy blokkok kiosztása az RIR-eknek |
| **RIR** – Regional Internet Registry | A saját régiójában osztja ki a címeket (ISP-knek, nagy cégeknek) |

| RIR | Régió |
|---|---|
| **AFRINIC** | Afrika |
| **APNIC** | Ázsia és csendes-óceáni térség |
| **ARIN** | Észak-Amerika (USA, Kanada, karibi térség része) |
| **LACNIC** | Latin-Amerika és a karibi térség |
| **RIPE NCC** | Európa (Magyarország is), Közel-Kelet, Közép-Ázsia |

Az eredeti, osztályalapú kiosztás miatt (pl. egész A osztályok cégeknek) a címek gyorsan fogytak, ezért kellett egy rugalmasabb rendszer.

---

## 3. CIDR – Classless Inter-Domain Routing

### Definíció

A **CIDR** (1993) **megszüntette a kötött osztályhatárokat**: a prefix hossza **tetszőleges** lehet (/8, /9 … /32), függetlenül attól, hogy az első oktett szerint melyik osztályba tartozna a cím.

| Fogalom | Jelentés |
|---|---|
| **Subnetting** | Egy nagyobb hálózat felosztása **kisebb alhálózatokra** a prefix meghosszabbításával (hosztbitek „kölcsönvétele”) |
| **CIDR notation** | A maszk `/n` formában (pl. `/26` = 255.255.255.192) |

```text
  /24:  11111111.11111111.11111111.00000000  = 255.255.255.0     (8 hoszt bit)
  /25:  11111111.11111111.11111111.10000000  = 255.255.255.128   (7 hoszt bit)
  /26:  11111111.11111111.11111111.11000000  = 255.255.255.192   (6 hoszt bit)
                                   ↑↑
                     "kölcsönvett" bitek → több, de kisebb alhálózat
```

> **CCNA vizsgafókusz:** a vizsgán a subnetting kérdéseket **gyorsan** kell megoldani (fejben, segédeszköz nélkül). Ennek alapja a 2-hatványok és a maszkértékek biztos ismerete.

---

## 4. Number of usable addresses per subnet – Használható címek száma

### Képlet

```text
  Használható címek = 2ⁿ − 2        (n = hoszt bitek = 32 − prefix)
```

A −2 a **hálózati cím** és a **broadcast cím** miatt (Day 8).

Példa: egy point-to-point link két router között. Csak **2** cím kell.

| Prefix | Hoszt bit | Összes cím | Használható | Pazarlás P2P esetén |
|---|---|---|---|---|
| /24 | 8 | 256 | 254 | 252 cím |
| /25 | 7 | 128 | 126 | 124 cím |
| /29 | 3 | 8 | 6 | 4 cím |
| **/30** | 2 | 4 | **2** | **0** ✓ |

```text
  203.0.113.0/30
    203.0.113.0   → hálózati cím
    203.0.113.1   → R1
    203.0.113.2   → R2
    203.0.113.3   → broadcast
```

---

## 5. CIDR: /31 – Point-to-point linkek

A /31-nek csak **1 hoszt bitje** van: 2¹ − 2 = **0** használható cím? Point-to-point linken **nem**!

- Két eszköz közötti közvetlen linken **nincs szükség** hálózati és broadcast címre.
- Ezért **/31** esetén **mindkét cím** kiosztható (**RFC 3021**).

```text
  203.0.113.0/31
    203.0.113.0   → R1
    203.0.113.1   → R2
```

```text
R1(config-if)# ip address 203.0.113.0 255.255.255.254
% Warning: use /31 mask on non point-to-point interface cautiously
```

A Cisco IOS figyelmeztet (Ethernet nem „igazi” P2P interfész), de **működik**.

> **CCNA vizsgafókusz:** P2P linkre a **/30** a klasszikus válasz, de a **/31** is érvényes és **még hatékonyabb**. Vizsgán figyeld, mit kérdeznek (pl. „a lehető legkevesebb cím pazarlásával”).

---

## 6. CIDR: /32 – Egyetlen hoszt

A **/32** egyetlen konkrét címet jelöl (0 hoszt bit), nem hálózatot.

| Felhasználás | Példa |
|---|---|
| **Local route** a routing táblában | `L 192.168.1.254/32` (Day 11) |
| Host route statikus útvonalként | `ip route 10.1.1.1 255.255.255.255 …` |
| Loopback interfész | `interface loopback0` → `ip address 1.1.1.1 255.255.255.255` (OSPF, Day 26) |
| ACL-ben egy hoszt | Day 34 |

---

## 7. CIDR Notation – Prefix és netmask táblázat

**C osztályú (utolsó oktett) maszkok** – ezt érdemes **fejből** tudni:

| Prefix | Netmask | Utolsó oktett binárisan | Alhálózatok (egy /24-ből) | Címek / alhálózat | Használható hoszt |
|---|---|---|---|---|---|
| /24 | 255.255.255.0 | 00000000 | 1 | 256 | 254 |
| /25 | 255.255.255.**128** | 10000000 | 2 | 128 | 126 |
| /26 | 255.255.255.**192** | 11000000 | 4 | 64 | 62 |
| /27 | 255.255.255.**224** | 11100000 | 8 | 32 | 30 |
| /28 | 255.255.255.**240** | 11110000 | 16 | 16 | 14 |
| /29 | 255.255.255.**248** | 11111000 | 32 | 8 | 6 |
| /30 | 255.255.255.**252** | 11111100 | 64 | 4 | 2 |
| /31 | 255.255.255.**254** | 11111110 | 128 | 2 | 2 (P2P) |
| /32 | 255.255.255.**255** | 11111111 | 256 | 1 | 1 (hoszt) |

```text
  Bitértékek:  128  64  32  16   8   4   2   1
  Maszkok:     128 192 224 240 248 252 254 255   (összeadva balról)
```

> **Gyakorlati felhasználás:** írd fel a vizsga elején (ha van jegyzetfelület) a fenti két sort: a maszkértékeket és az alhálózatméreteket. Ez a subnetting „puskája”.

---

## 8. Subnetting Scenario – Alhálózatokra bontás a gyakorlatban

### Feladat

Kapott hálózat: **192.168.1.0/24**. Négy LAN-t kell kialakítani, mindegyikben **45 hoszt**. Bontsd **egyenlő méretű** alhálózatokra!

### Megoldás lépései

**1. Hány hoszt bit kell?** 45 hoszt + (hálózati + broadcast) → 2ⁿ − 2 ≥ 45

| n | 2ⁿ − 2 | Elég? |
|---|---|---|
| 5 | 30 | ✗ |
| **6** | **62** | ✓ |

→ 6 hoszt bit → **/26** (32 − 6).

**2. Hány alhálózat lesz?** /24 → /26: **2 kölcsönvett bit** → 2² = **4** alhálózat ✓

**3. Az alhálózatok (blokkméret 64):**

| Alhálózat | Hálózati cím | Első használható | Utolsó használható | Broadcast |
|---|---|---|---|---|
| 1. | 192.168.1.**0**/26 | .1 | .62 | .63 |
| 2. | 192.168.1.**64**/26 | .65 | .126 | .127 |
| 3. | 192.168.1.**128**/26 | .129 | .190 | .191 |
| 4. | 192.168.1.**192**/26 | .193 | .254 | .255 |

```mermaid
flowchart LR
    N["192.168.1.0/24"] --> A["LAN A<br/>.0/26"]
    N --> B["LAN B<br/>.64/26"]
    N --> C["LAN C<br/>.128/26"]
    N --> D["LAN D<br/>.192/26"]
```

> **Tipp:** a következő alhálózat hálózati címe = előző broadcast + 1. A broadcast = következő hálózati cím − 1.

### Gyakorló kérdés (Day 14 elején a megoldás)

Hálózat: **192.168.255.0/24**, 5 LAN, egyenként 20 hoszt + 2 P2P link. Melyik prefix kell a LAN-okhoz, és hány alhálózat lesz?

<details>
<summary>Megoldás</summary>

20 hoszt → 2⁵ − 2 = 30 ≥ 20 → **/27** (30 használható hoszt). /24 → /27 = 3 bit → **8 alhálózat**, ebből 5 a LAN-oké, és a P2P linkeknek is jut (egyenlő méretű alhálózatoknál ugyanaz a /27, ami pazarló – ezért jön Day 15-ben a **VLSM**).

| Alhálózat | Cím |
|---|---|
| 1–8. | 192.168.255.0, .32, .64, .96, .128, .160, .192, .224 /27 |

</details>

---

## 9. Network Engineer szempont – Címtervezés

- A valós hálózatokban **mindig** subnettelnek: egy-egy VLAN, telephely, P2P link mind külön alhálózat.
- Tervezz **tartalékkal**: ha ma 45 hoszt van, de jövőre 70 lesz, a /26 kevés lesz. Az újracímzés fájdalmas.
- A P2P linkekre /30 vagy /31, a loopbackekre /32 a megszokott.
- Vezess **IPAM** (IP Address Management) nyilvántartást (akár egy táblázatot), hogy ne legyen átfedés.

| Kérdés tervezéskor | Hatás |
|---|---|
| Hány hoszt kell (növekedéssel)? | Prefixhossz |
| Hány alhálózat kell? | Kölcsönvett bitek száma |
| Lesznek-e eltérő méretű hálózatok? | Egyenlő méret vagy VLSM |

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Classful hátrány | Csak /8, /16, /24 → pazarlás |
| IANA / RIR | Globális / regionális címkiosztás; Európa: **RIPE NCC** |
| CIDR | Tetszőleges prefixhossz |
| Használható címek | **2ⁿ − 2** |
| /30 | 2 használható cím, klasszikus P2P |
| /31 | 2 cím, mindkettő használható P2P-n (RFC 3021) |
| /32 | Egyetlen hoszt (local route, loopback) |
| Maszkértékek | 128, 192, 224, 240, 248, 252, 254, 255 |
| Alhálózatok száma | 2^(kölcsönvett bitek) |
| Blokkméret | 256 − maszk érintett oktettje |

### Legfontosabb megjegyzendő ismeretek

- A **CIDR** megszüntette az osztályhatárokat; a prefix bármekkora lehet.
- **Hoszt bitek → 2ⁿ − 2 használható cím**, **kölcsönvett bitek → 2ˣ alhálózat**.
- P2P linkre **/30** (2 használható) vagy **/31** (RFC 3021, nincs hálózati és broadcast cím).
- A **/32** egyetlen címet jelöl.
- A C osztályú maszktáblázatot (/24–/32) **fejből** kell tudni.

> **Kapcsolódó későbbi tananyag:** Day 14 – Subnetting Part 2 (B osztály, gyors módszer) · Day 15 – VLSM · Day 16 – VLANs (alhálózat VLAN-onként) · Day 26 – OSPF (loopback /32).

---

## Quiz – Ellenőrző kérdések

**1.** Hány használható hosztcím van egy /27-es alhálózatban?
- A) 32
- B) 30
- C) 28
- D) 14

<details><summary>Megoldás</summary>

**B) 30** – 2⁵ − 2 = **30**.

</details>

**2.** Mire használható a /31 prefix?
- A) LAN-okra
- B) Point-to-point linkekre (RFC 3021) – 2 cím, nincs hálózati és broadcast
- C) Egyetlen hosztra
- D) Nem használható

<details><summary>Megoldás</summary>

**B) Point-to-point linkekre (RFC 3021) – 2 cím, nincs hálózati és broadcast** – A **/31** P2P linken mindkét címet felhasználja.

</details>

**3.** Mi a /26 maszk pontozott decimálisan?
- A) 255.255.255.128
- B) 255.255.255.192
- C) 255.255.255.224
- D) 255.255.255.240

<details><summary>Megoldás</summary>

**B) 255.255.255.192** – /26 = **255.255.255.192**.

</details>

**4.** Mit jelent a CIDR?
- A) Classful címzés
- B) Classless Inter-Domain Routing – osztályfüggetlen prefixhosszok
- C) Cisco protokoll
- D) DHCP-változat

<details><summary>Megoldás</summary>

**B) Classless Inter-Domain Routing – osztályfüggetlen prefixhosszok** – A **CIDR** megszüntette a merev A/B/C osztályokat, tetszőleges prefixhosszt enged.

</details>

**5.** Egy 192.168.1.0/24 hálózatot 4 egyenlő alhálózatra bontasz. Mi lesz a prefix?
- A) /25
- B) /26
- C) /27
- D) /28

<details><summary>Megoldás</summary>

**B) /26** – 4 alhálózathoz **2 bit** kell → /24 + 2 = **/26**.

</details>

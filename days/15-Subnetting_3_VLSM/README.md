# Day 15 – Subnetting, Part 3: VLSM (Alhálózatokra bontás, 3. rész – VLSM)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 15 |
| **Témakör** | Network Fundamentals – IPv4 Addressing and Subnetting |
| **Forrás** | [Day 15 – Subnetting (Part 3 – VLSM)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A osztályú hálózatok felosztása, valamint a **VLSM** (Variable-Length Subnet Masks) módszer elsajátítása: egy címblokk különböző méretű alhálózatokra bontása a lehető legkisebb pazarlással. |

> **Videó fejezetei:** Day 14 Quiz 1–5 Answers · Subnetting Class A Networks · Practice Question 1 · Practice Question 2 · VLSM · VLSM Steps · Tokyo LAN A · Toronto LAN B · Toronto LAN A · Tokyo LAN B · Point-to-point connection · Additional Practice

> 🧪 **Lab:** [Day 15 Lab – VLSM](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Day 14 Quiz Answers – Kvízmegoldások röviden](#1-day-14-quiz-answers--kvízmegoldások-röviden)
2. [Subnetting Class A Networks – A osztály felosztása](#2-subnetting-class-a-networks--a-osztály-felosztása)
3. [Practice Questions – Gyakorló feladatok](#3-practice-questions--gyakorló-feladatok)
4. [VLSM – Változó hosszúságú alhálózati maszkok](#4-vlsm--változó-hosszúságú-alhálózati-maszkok)
5. [VLSM Steps – A VLSM lépései](#5-vlsm-steps--a-vlsm-lépései)
6. [VLSM példa – Tokyo és Toronto](#6-vlsm-példa--tokyo-és-toronto)
7. [Network Engineer szempont – Címterv a valóságban](#7-network-engineer-szempont--címterv-a-valóságban)
8. [Összefoglalás – CCNA vizsgafókusz](#8-összefoglalás--ccna-vizsgafókusz)
9. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Day 14 Quiz Answers – Kvízmegoldások röviden

A Day 14 kvízek mind ugyanarra a két módszerre épültek:

| Kérdéstípus | Módszer |
|---|---|
| „Melyik alhálózatba tartozik a cím?” | **Blokkméret** (256 − maszkoktett) → legnagyobb többszörös ≤ cím |
| „Hány alhálózat / hoszt?” | **2ˣ** (kölcsönvett bitek) / **2ⁿ − 2** (hoszt bitek) |

> Részletek: [Day 14 – Subnetting Part 2](../14-Subnetting_2/README.md).

---

## 2. Subnetting Class A Networks – A osztály felosztása

Az A osztály (/8) felosztása **ugyanúgy működik**, csak a kölcsönvett bitek a **2. oktettben** kezdődnek, és átnyúlhatnak a 3.-ba, 4.-be.

```text
  10.0.0.0/8:  11111111.00000000.00000000.00000000
               hálózat  hoszt (24 bit)
```

| Prefix | Maszk | Érintett oktett | Blokkméret | Alhálózatok (/8-ból) | Hoszt / alhálózat |
|---|---|---|---|---|---|
| /9 | 255.**128**.0.0 | 2. | 128 | 2 | 8 388 606 |
| /10 | 255.**192**.0.0 | 2. | 64 | 4 | 4 194 302 |
| /11 | 255.**224**.0.0 | 2. | 32 | 8 | 2 097 150 |
| /12 | 255.**240**.0.0 | 2. | 16 | 16 | 1 048 574 |
| /16 | 255.255.0.0 | – | – | 256 | 65 534 |
| /19 | 255.255.**224**.0 | 3. | 32 | 2 048 | 8 190 |
| /24 | 255.255.255.0 | – | – | 65 536 | 254 |

> **Ugyanaz a logika minden osztálynál:** keresd meg az **érintett oktettet** (ahol a maszk nem 0 és nem 255), ott lépkedj a blokkmérettel; előtte változatlan, utána csupa 0 (hálózati cím) vagy csupa 255 (broadcast).

---

## 3. Practice Questions – Gyakorló feladatok

### 1. kérdés – Hány bit kell?

**10.0.0.0/8**-ból **2000 alhálózat** kell. Mi a prefix, és hány hoszt jut egy alhálózatra?

```text
  2ˣ ≥ 2000  →  2¹⁰ = 1024 ✗   2¹¹ = 2048 ✓  →  11 kölcsönvett bit
  Prefix:    /8 + 11 = /19   (255.255.224.0)
  Hosztok:   2^(32−19) − 2 = 2¹³ − 2 = 8190
```

### 2. kérdés – Melyik alhálózat?

Cím: **10.217.182.223/11**. Hálózati cím, broadcast, első/utolsó használható, hosztszám?

```text
  /11 → maszk 255.224.0.0 → érintett oktett: 2., blokkméret 256 − 224 = 32
  32 többszörösei: 0, 32, … 160, 192, 224   → 217 a 192 és 224 között
  Hálózati cím:  10.192.0.0
  Broadcast:     10.223.255.255
  Első:          10.192.0.1
  Utolsó:        10.223.255.254
  Hosztok:       2²¹ − 2 = 2 097 150
```

> **CCNA vizsgafókusz:** A osztálynál a számok nagyok, de a módszer pontosan ugyanaz. Ne ijedj meg a nagy hosztszámoktól, a képlet (2ⁿ − 2) nem változik.

---

## 4. VLSM – Változó hosszúságú alhálózati maszkok

### Definíció

**FLSM** (Fixed-Length Subnet Masks): minden alhálózat **azonos méretű** (Day 13–14). Egyszerű, de pazarló, ha a hálózatok mérete eltér.

**VLSM** (Variable-Length Subnet Masks): egy címblokkon belül az alhálózatok **különböző prefixhosszúak** lehetnek, mindegyik pont akkora, amekkora kell.

| | FLSM | VLSM |
|---|---|---|
| Alhálózatok mérete | Egyforma | Igény szerint eltérő |
| Pazarlás | Nagy (pl. P2P link /26-tal) | Minimális |
| Bonyolultság | Egyszerű | Tervezést igényel |

> **Példa a pazarlásra:** ha egy /24-et 4 × /26-ra bontunk FLSM-mel, egy 2 címet igénylő P2P link is 64 címet kap → **62 cím** kárba vész.

---

## 5. VLSM Steps – A VLSM lépései

1. **Rendezd** a hálózatokat méret szerint **csökkenő** sorrendbe (legnagyobb hosztigény elöl).
2. Vedd a **legnagyobbat**, és add neki a **legelső szabad** címtartományt a szükséges prefixszel.
3. Ennek az alhálózatnak a **broadcastja + 1** lesz a **következő** szabad cím.
4. Ismételd a következő legnagyobbal, amíg mindegyik meg nem kapja a címét.

> **Miért a legnagyobbal kezdünk?** Így minden alhálózat **a saját blokkméretének többszörösén** kezdődik, és nem lesznek „lyukak” vagy átfedések.

> **Ne felejtsd el:** a LAN hosztszámához a **router interfészét (default gateway)** is hozzá kell adni!

---

## 6. VLSM példa – Tokyo és Toronto

### Feladat

Kapott blokk: **192.168.1.0/24**. Két telephely (Tokyo és Toronto), mindkettőn egy router, köztük egy point-to-point link.

```mermaid
flowchart LR
    TLA["Tokyo LAN A<br/>110 hoszt"] --- R1(("R1<br/>Tokyo"))
    TLB["Tokyo LAN B<br/>8 hoszt"] --- R1
    R1 -- "P2P link" --- R2(("R2<br/>Toronto"))
    R2 --- OLA["Toronto LAN A<br/>29 hoszt"]
    R2 --- OLB["Toronto LAN B<br/>45 hoszt"]
```

### 1. lépés – Rendezés és prefix meghatározása

| Sorrend | Hálózat | Hoszt + router | Szükséges | Prefix | Használható |
|---|---|---|---|---|---|
| 1. | Tokyo LAN A | 110 + 1 = 111 | ≤ 126 | **/25** | 126 |
| 2. | Toronto LAN B | 45 + 1 = 46 | ≤ 62 | **/26** | 62 |
| 3. | Toronto LAN A | 29 + 1 = 30 | ≤ 30 | **/27** | 30 |
| 4. | Tokyo LAN B | 8 + 1 = 9 | ≤ 14 | **/28** | 14 |
| 5. | P2P link | 2 | ≤ 2 | **/30** | 2 |

### 2. lépés – Kiosztás sorban

**Tokyo LAN A** (/25, blokk 128)

```text
  Hálózati cím: 192.168.1.0/25     Broadcast: 192.168.1.127
  Használható:  192.168.1.1 – 192.168.1.126
```

**Toronto LAN B** (/26, blokk 64) – a következő szabad cím: .128

```text
  Hálózati cím: 192.168.1.128/26   Broadcast: 192.168.1.191
  Használható:  192.168.1.129 – 192.168.1.190
```

**Toronto LAN A** (/27, blokk 32) – következő: .192

```text
  Hálózati cím: 192.168.1.192/27   Broadcast: 192.168.1.223
  Használható:  192.168.1.193 – 192.168.1.222
```

**Tokyo LAN B** (/28, blokk 16) – következő: .224

```text
  Hálózati cím: 192.168.1.224/28   Broadcast: 192.168.1.239
  Használható:  192.168.1.225 – 192.168.1.238
```

**Point-to-point connection** (/30, blokk 4) – következő: .240

```text
  Hálózati cím: 192.168.1.240/30   Broadcast: 192.168.1.243
  Használható:  192.168.1.241 (R1) – 192.168.1.242 (R2)
```

### Végeredmény

| Hálózat | Alhálózat | Maszk | Használható tartomány | Broadcast |
|---|---|---|---|---|
| Tokyo LAN A | 192.168.1.0/25 | 255.255.255.128 | .1 – .126 | .127 |
| Toronto LAN B | 192.168.1.128/26 | 255.255.255.192 | .129 – .190 | .191 |
| Toronto LAN A | 192.168.1.192/27 | 255.255.255.224 | .193 – .222 | .223 |
| Tokyo LAN B | 192.168.1.224/28 | 255.255.255.240 | .225 – .238 | .239 |
| P2P link | 192.168.1.240/30 | 255.255.255.252 | .241 – .242 | .243 |
| *Szabad* | *192.168.1.244 – .255* | | *12 cím későbbre* | |

```text
  0           128        192     224   240 244       255
  |--- /25 ----|--- /26 ---|- /27 -|/28-|/30|  szabad  |
   Tokyo LAN A  Toronto B   Tor. A  T.B  P2P
```

> **Gyakorlati felhasználás:** FLSM-mel (/25) ez a feladat **meg sem oldható** lenne egy /24-ből (5 hálózat kell, de csak 2 db /25 fér el). A VLSM-mel ráadásul még **12 cím tartalék** is maradt.

### Additional Practice

Jeremy további gyakorlásra ajánlja a [subnettingpractice.com](https://subnettingpractice.com/) oldalt (VLSM feladatok is vannak), és a Day 15 labot, ahol a fenti tervet Packet Tracerben kell megvalósítani.

---

## 7. Network Engineer szempont – Címterv a valóságban

- A valós hálózatok **szinte mindig VLSM-et** használnak: felhasználói VLAN-ok /24, szerverhálózatok /26, P2P linkek /30 vagy /31, loopbackek /32.
- A modern routing protokollok (**OSPF, EIGRP**, Day 25–28) **classless** protokollok: a maszkot is hirdetik, ezért támogatják a VLSM-et. (A régi RIPv1 classful volt, nem támogatta.)
- Hagyj **tartalékot** a blokkok között, ha növekedés várható; később a szomszédos szabad blokkal **summarization** (összevonás) is könnyebb.
- Dokumentáld a tervet táblázatban (IPAM), ahogy a fenti végeredmény-táblázat mutatja.

| Hálózattípus | Tipikus prefix |
|---|---|
| Felhasználói LAN / VLAN | /24 (vagy igény szerint) |
| Szerver / menedzsment | /26 – /28 |
| P2P router link | /30 vagy /31 |
| Loopback | /32 |

---

## 8. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| A osztály felosztása | A 2. oktettben kezdődik a lépkedés |
| 2000 alhálózat /8-ból | 11 bit → /19, 8190 hoszt |
| 10.217.182.223/11 | Hálózat 10.192.0.0, broadcast 10.223.255.255 |
| FLSM | Egyforma alhálózatok, pazarló |
| VLSM | Eltérő méretű alhálózatok egy blokkból |
| VLSM 1. lépés | Rendezés **csökkenő** méret szerint |
| VLSM 2. lépés | Legnagyobbnak az első szabad cím |
| Következő cím | Előző broadcast + 1 |
| Router interfész | A LAN hosztszámához hozzá kell adni |
| P2P link | /30 (vagy /31) |

### Legfontosabb megjegyzendő ismeretek

- A subnetting módszere **minden osztálynál azonos**: érintett oktett, blokkméret, többszörösök.
- A **VLSM** lényege: **legnagyobbtól a legkisebbig**, mindig a következő szabad címtől.
- Minden LAN-nál **számold bele a gateway** (router) címét is a hosztigénybe.
- A VLSM-mel minimális a pazarlás, és olyan feladat is megoldható, ami FLSM-mel nem.
- A VLSM-hez **classless** routing protokoll kell (OSPF, EIGRP, RIPv2).

> **Kapcsolódó későbbi tananyag:** Day 16–18 – VLANs (alhálózat VLAN-onként) · Day 24–28 – Dynamic Routing, OSPF (classless routing) · Day 31–33 – IPv6 (ahol a subnetting egyszerűbb).

---

## Quiz – Ellenőrző kérdések

**1.** Mi a VLSM lényege?
- A) Minden alhálózat azonos méretű
- B) Különböző méretű alhálózatok egy címblokkon belül, az igények szerint
- C) Csak IPv6-ban használható
- D) Csak A osztályban

<details><summary>Megoldás</summary>

**B) Különböző méretű alhálózatok egy címblokkon belül, az igények szerint** – **VLSM** = Variable-Length Subnet Masks – a pazarlás csökkentése.

</details>

**2.** VLSM-nél milyen sorrendben osztod ki az alhálózatokat?
- A) A legkisebbtől a legnagyobbig
- B) A legnagyobbtól a legkisebbig
- C) Ábécérendben
- D) Véletlenszerűen

<details><summary>Megoldás</summary>

**B) A legnagyobbtól a legkisebbig** – A **legnagyobb** igénnyel kezdünk, így a blokkhatárok rendben maradnak.

</details>

**3.** Egy LAN-hoz 50 hoszt kell. Melyik a legkisebb megfelelő prefix?
- A) /27
- B) /26
- C) /25
- D) /24

<details><summary>Megoldás</summary>

**B) /26** – /26 → 62 hoszt ≥ 50; a /27 csak 30-at ad.

</details>

**4.** Egy P2P routerlinkhez (két cím) mely prefix a legtakarékosabb, ha nem használsz /31-et?
- A) /29
- B) /30
- C) /28
- D) /32

<details><summary>Megoldás</summary>

**B) /30** – **/30** → 2 használható cím.

</details>

**5.** Mi a 10.0.0.0/8 felosztásakor /16-os alhálózatokra az alhálózatok száma?
- A) 16
- B) 256
- C) 65536
- D) 8

<details><summary>Megoldás</summary>

**B) 256** – 8 bit kölcsön → 2⁸ = **256** alhálózat.

</details>

> 🧪 **Gyakorold:** [Day 15 Lab – VLSM](lab/LAB.md)

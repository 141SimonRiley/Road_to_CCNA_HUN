# Day 14 – Subnetting, Part 2 (Alhálózatokra bontás, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 14 |
| **Témakör** | Network Fundamentals – IPv4 Addressing and Subnetting |
| **Forrás** | [Day 14 – Subnetting (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Gyors (fejben végezhető) subnetting módszer elsajátítása: egy cím alhálózatának (hálózati cím, broadcast) meghatározása, alhálózatonkénti hosztszám kiszámítása, valamint B osztályú hálózatok felosztása a szükséges alhálózatszám alapján. |

> **Videó fejezetei:** Day 13 Quiz Answer · Subnetting Trick · Subnetting Practice · Identify the subnet (network address) · Number of hosts per subnet (Class C) · Subnetting Class B Networks · What prefix length is appropriate? · Identify the subnet · Number of hosts per subnet (Class B)

---

## Tartalom

1. [Day 13 Quiz Answer – A Day 13 kvíz megoldása](#1-day-13-quiz-answer--a-day-13-kvíz-megoldása)
2. [Subnetting Trick – A gyors módszer (blokkméret)](#2-subnetting-trick--a-gyors-módszer-blokkméret)
3. [Identify the subnet – Melyik alhálózatba tartozik a cím?](#3-identify-the-subnet--melyik-alhálózatba-tartozik-a-cím)
4. [Number of hosts per subnet (Class C) – Hosztszám](#4-number-of-hosts-per-subnet-class-c--hosztszám)
5. [Subnetting Class B Networks – B osztály felosztása](#5-subnetting-class-b-networks--b-osztály-felosztása)
6. [What prefix length is appropriate? – Melyik prefix kell?](#6-what-prefix-length-is-appropriate--melyik-prefix-kell)
7. [Identify the subnet & hosts (Class B) – B osztályú gyakorlás](#7-identify-the-subnet--hosts-class-b--b-osztályú-gyakorlás)
8. [Network Engineer szempont – Gyorsaság és ellenőrzés](#8-network-engineer-szempont--gyorsaság-és-ellenőrzés)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Day 13 Quiz Answer – A Day 13 kvíz megoldása

A Day 13 végén a kérdés az volt, hogyan bontsunk fel egy /24-et adott számú, adott méretű LAN-ra. A megoldás menete mindig ugyanaz:

1. **Hosztigény** → hány hoszt bit kell (2ⁿ − 2 ≥ igény).
2. **Prefix** = 32 − hoszt bitek.
3. **Ellenőrzés:** elég-e az alhálózatok száma (2^kölcsönvett bit ≥ igényelt alhálózat).
4. **Felsorolás** blokkmérettel lépkedve.

> Részletes példa: [Day 13 – Subnetting Scenario](../13-Subnetting_1/README.md#8-subnetting-scenario--alhálózatokra-bontás-a-gyakorlatban).

---

## 2. Subnetting Trick – A gyors módszer (blokkméret)

### Definíció

A **blokkméret** (block size, „magic number”) megmondja, hányasával lépnek az alhálózatok az **érintett oktettben** (abban, ahol a maszk nem 255 és nem 0).

```text
  Blokkméret = 256 − (a maszk érintett oktettje)
  vagy:        2^(hoszt bitek az érintett oktettben)
  vagy:        az utolsó hálózati bit helyiértéke
```

| Prefix (C) | Maszk | Blokkméret | Alhálózatok kezdőcímei |
|---|---|---|---|
| /25 | .128 | 128 | 0, 128 |
| /26 | .192 | 64 | 0, 64, 128, 192 |
| /27 | .224 | 32 | 0, 32, 64, 96, … |
| /28 | .240 | 16 | 0, 16, 32, 48, … |
| /29 | .248 | 8 | 0, 8, 16, 24, … |
| /30 | .252 | 4 | 0, 4, 8, 12, … |

> **CCNA vizsgafókusz:** ezzel a módszerrel **bináris átváltás nélkül** is gyorsan megoldhatók a feladatok. Vizsgán másodpercek számítanak.

---

## 3. Identify the subnet – Melyik alhálózatba tartozik a cím?

### Módszer

1. Határozd meg a **blokkméretet**.
2. Keresd meg a blokkméret **legnagyobb többszörösét**, amely **≤** a cím érintett oktettje → ez a **hálózati cím**.
3. **Broadcast** = következő többszörös − 1.

### Példák (C osztály)

| Cím | Blokkméret | Hálózati cím | Broadcast | Használható tartomány |
|---|---|---|---|---|
| 192.168.5.57/27 | 32 | 192.168.5.**32** | 192.168.5.63 | .33 – .62 |
| 192.168.29.219/29 | 8 | 192.168.29.**216** | 192.168.29.223 | .217 – .222 |
| 192.168.70.101/26 | 64 | 192.168.70.**64** | 192.168.70.127 | .65 – .126 |
| 192.168.1.200/30 | 4 | 192.168.1.**200** | 192.168.1.203 | .201 – .202 |

Részletesen: **192.168.5.57/27**

```text
  /27 → maszk 255.255.255.224 → blokkméret 256 − 224 = 32
  32 többszörösei: 0, 32, 64 …   57 a 32 és 64 között van
  Hálózati cím:  192.168.5.32
  Broadcast:     192.168.5.63   (64 − 1)
```

Binárisan ugyanez (ellenőrzésként):

```text
  57   = 001 11001
  /27  → az első 3 bit a hálózati rész az utolsó oktettben
  Háló = 001 00000 = 32
  Bc   = 001 11111 = 63
```

---

## 4. Number of hosts per subnet (Class C) – Hosztszám

```text
  Hosztszám = 2^(32 − prefix) − 2
```

| Prefix | Hoszt bit | Használható hoszt |
|---|---|---|
| /25 | 7 | 126 |
| /26 | 6 | 62 |
| /27 | 5 | 30 |
| /28 | 4 | 14 |
| /29 | 3 | 6 |
| /30 | 2 | 2 |

---

## 5. Subnetting Class B Networks – B osztály felosztása

B osztálynál (/16) a kölcsönvett bitek a **3. oktettben** kezdődnek, és szükség esetén átnyúlnak a 4.-be.

```text
  172.16.0.0/16:  11111111.11111111.00000000.00000000
                  hálózat           hoszt (16 bit)
```

| Prefix | Maszk | Érintett oktett | Blokkméret | Alhálózatok (/16-ból) | Hoszt / alhálózat |
|---|---|---|---|---|---|
| /17 | 255.255.**128**.0 | 3. | 128 | 2 | 32 766 |
| /18 | 255.255.**192**.0 | 3. | 64 | 4 | 16 382 |
| /19 | 255.255.**224**.0 | 3. | 32 | 8 | 8 190 |
| /20 | 255.255.**240**.0 | 3. | 16 | 16 | 4 094 |
| /21 | 255.255.**248**.0 | 3. | 8 | 32 | 2 046 |
| /22 | 255.255.**252**.0 | 3. | 4 | 64 | 1 022 |
| /23 | 255.255.**254**.0 | 3. | 2 | 128 | 510 |
| /24 | 255.255.255.0 | – | 1 (3. oktett) | 256 | 254 |
| /25 | 255.255.255.**128** | 4. | 128 | 512 | 126 |
| /26 | 255.255.255.**192** | 4. | 64 | 1 024 | 62 |

Példa: **172.16.0.0/16 → /18**

| Alhálózat | Hálózati cím | Broadcast |
|---|---|---|
| 1. | 172.16.**0**.0/18 | 172.16.63.255 |
| 2. | 172.16.**64**.0/18 | 172.16.127.255 |
| 3. | 172.16.**128**.0/18 | 172.16.191.255 |
| 4. | 172.16.**192**.0/18 | 172.16.255.255 |

> **Figyelem:** a 3. oktettben lépkedünk, a 4. oktett a hálózati címnél **0**, a broadcastnál **255**.

---

## 6. What prefix length is appropriate? – Melyik prefix kell?

### Feladat

Van **172.16.0.0/16**. **80 alhálózatra** van szükség. Mi a prefix, ha a lehető **legtöbb hoszt** kell alhálózatonként?

| Kölcsönvett bit (x) | 2ˣ alhálózat | Elég 80-hoz? |
|---|---|---|
| 6 | 64 | ✗ |
| **7** | **128** | ✓ |

→ 16 + 7 = **/23**, alhálózatonként 2⁹ − 2 = **510 hoszt**.

```text
  Alhálózatok: 172.16.0.0/23, 172.16.2.0/23, 172.16.4.0/23 … 172.16.254.0/23
  (blokkméret a 3. oktettben: 2)
```

> **Két kérdéstípus van:** „legalább X **alhálózat**” → a kölcsönvett bitekből számolj (2ˣ ≥ X); „legalább Y **hoszt**” → a hoszt bitekből (2ⁿ − 2 ≥ Y). Olvasd el figyelmesen, melyiket kérdezik!

---

## 7. Identify the subnet & hosts (Class B) – B osztályú gyakorlás

| Cím | Blokkméret (oktett) | Hálózati cím | Broadcast | Hoszt / alhálózat |
|---|---|---|---|---|
| 172.25.217.192/21 | 8 (3.) | 172.25.**216**.0 | 172.25.223.255 | 2 046 |
| 172.20.99.100/20 | 16 (3.) | 172.20.**96**.0 | 172.20.111.255 | 4 094 |
| 172.30.40.130/25 | 128 (4.) | 172.30.40.**128** | 172.30.40.255 | 126 |
| 172.16.5.5/22 | 4 (3.) | 172.16.**4**.0 | 172.16.7.255 | 1 022 |

Részletesen: **172.25.217.192/21**

```text
  /21 → maszk 255.255.248.0 → érintett oktett: 3., blokkméret 256 − 248 = 8
  8 többszörösei: … 208, 216, 224 …   217 a 216 és 224 között
  Hálózati cím:  172.25.216.0
  Broadcast:     172.25.223.255   (224 − 1 = 223, a 4. oktett csupa 1 → 255)
  Hosztok:       2^(32−21) − 2 = 2^11 − 2 = 2046
  Első / utolsó: 172.25.216.1 – 172.25.223.254
```

> **Gyakorlati felhasználás:** a [subnettingpractice.com](https://subnettingpractice.com/) oldalon végtelen gyakorlófeladat van. Jeremy is ezt ajánlja: naponta pár perc, amíg rutinná nem válik.

---

## 8. Network Engineer szempont – Gyorsaság és ellenőrzés

- A subnetting a hálózati munka **napi rutinja**: ACL-ek, routing, tűzfalszabályok, címtervezés mind erre épül.
- Egy rossz maszk (pl. /23 helyett /24) **csendes hibát** okoz: egyes gépek elérhetők, mások nem.
- Ellenőrizd az eszközön is:

```text
R1# show ip route 172.25.217.192
Routing entry for 172.25.216.0/21
R1# show ip interface g0/0 | include Internet
  Internet address is 172.25.217.1/21
```

| Hiba | Tünet |
|---|---|
| Rossz maszk a hoszton | Csak a hálózat egy részét éri el |
| Hálózati vagy broadcast cím kiosztva | A hoszt nem működik |
| Átfedő alhálózatok két telephelyen | Routing-zavar, aszimmetrikus forgalom |

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Blokkméret | **256 − maszk érintett oktettje** |
| Hálózati cím | Blokkméret legnagyobb többszöröse ≤ cím |
| Broadcast | Következő hálózati cím − 1 |
| Hosztszám | 2^(32 − prefix) − 2 |
| Alhálózatszám | 2^(kölcsönvett bitek) |
| B osztály /17–/23 | A 3. oktettben lépkedünk |
| B osztály /25–/30 | A 4. oktettben lépkedünk |
| 80 alhálózat /16-ból | 7 bit → /23, 510 hoszt |

### Legfontosabb megjegyzendő ismeretek

- A **blokkméret** a gyors subnetting kulcsa: 256 − maszkoktett.
- A **hálózati cím** a blokkméret cím alatti legnagyobb többszöröse, a **broadcast** a következő többszörös − 1.
- B osztálynál nézd meg, **melyik oktett** az érintett: ott lépkedj, utána csupa 0 (hálózat) vagy csupa 255 (broadcast).
- „X alhálózat kell” → **2ˣ** a kölcsönvett bitekből; „Y hoszt kell” → **2ⁿ − 2** a hoszt bitekből.
- A sebesség gyakorlással jön: **naponta gyakorolj**.

> **Kapcsolódó későbbi tananyag:** Day 15 – Subnetting Part 3 (A osztály, VLSM) · Day 26–28 – OSPF (network parancs, wildcard maszk) · Day 34–35 – ACL-ek (wildcard maszk).

---

## Quiz – Ellenőrző kérdések

**1.** Melyik alhálózatba tartozik a 192.168.5.77/27?
- A) 192.168.5.64/27
- B) 192.168.5.72/27
- C) 192.168.5.32/27
- D) 192.168.5.96/27

<details><summary>Megoldás</summary>

**A) 192.168.5.64/27** – /27 blokkmérete **32**: 64–95 → **192.168.5.64**, broadcast 95.

</details>

**2.** Mi a 172.16.45.10/20 hálózati címe?
- A) 172.16.0.0
- B) 172.16.32.0
- C) 172.16.40.0
- D) 172.16.44.0

<details><summary>Megoldás</summary>

**B) 172.16.32.0** – /20 → a 3. oktettben 16-os blokk: 32–47 → **172.16.32.0**.

</details>

**3.** Mi a 10.10.10.130/25 broadcast címe?
- A) 10.10.10.127
- B) 10.10.10.255
- C) 10.10.10.128
- D) 10.10.11.255

<details><summary>Megoldás</summary>

**B) 10.10.10.255** – /25 blokk 128: 128–255 → broadcast **10.10.10.255**.

</details>

**4.** Egy B osztályú hálózatot legalább 100 alhálózatra kell bontani. Mi a legkisebb megfelelő prefix?
- A) /22
- B) /23
- C) /24
- D) /25

<details><summary>Megoldás</summary>

**B) /23** – 2⁷ = 128 ≥ 100 → 7 bit kölcsön: /16 + 7 = **/23**.

</details>

**5.** Hány használható hoszt van egy /22-es alhálózatban?
- A) 1022
- B) 1024
- C) 510
- D) 2046

<details><summary>Megoldás</summary>

**A) 1022** – 2¹⁰ − 2 = **1022**.

</details>

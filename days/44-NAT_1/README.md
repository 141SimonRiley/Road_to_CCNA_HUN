# Day 44 – NAT (Part 1) (Címfordítás 1.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 44 |
| **Témakör** | IP Services – Privát IPv4 címek, NAT, Static NAT |
| **Forrás** | [Day 44 – NAT (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A privát IPv4 címtartományok (RFC 1918) ismerete, a NAT céljának és működésének megértése, Static NAT beállítása és ellenőrzése, valamint a Cisco NAT terminológia (inside/outside, local/global) biztos használata. |

> **Videó fejezetei:** Introduction · Things we'll cover · Private IPv4 addresses · NAT intro · Static NAT · Static NAT configuration · Cisco NAT terminology · 'clear ip nat translation*' · 'show ip nat statistics' · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 44 Lab – Static NAT (statikus címfordítás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Private IPv4 Addresses – Privát IPv4 címek](#1-private-ipv4-addresses--privát-ipv4-címek)
2. [NAT Intro – Mi a NAT?](#2-nat-intro--mi-a-nat)
3. [Static NAT – Statikus NAT](#3-static-nat--statikus-nat)
4. [Static NAT Configuration – Beállítás](#4-static-nat-configuration--beállítás)
5. [Cisco NAT Terminology – Inside/Outside, Local/Global](#5-cisco-nat-terminology--insideoutside-localglobal)
6. [clear ip nat translation & show ip nat statistics](#6-clear-ip-nat-translation--show-ip-nat-statistics)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – NAT a gyakorlatban](#8-network-engineer-szempont--nat-a-gyakorlatban)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Private IPv4 Addresses – Privát IPv4 címek

Az IPv4 címtér (~4,3 milliárd) kevés. Hosszú távú megoldás az IPv6, rövid távúak: **CIDR**, **privát címek**, **NAT**.

Az **RFC 1918** három **privát** tartományt jelöl ki – ezek szabadon használhatók belső hálózatokban, de az interneten **nem routolhatók**:

| Tartomány | Prefix | Régi osztály |
|---|---|---|
| **10.0.0.0 – 10.255.255.255** | **10.0.0.0/8** | A |
| **172.16.0.0 – 172.31.255.255** | **172.16.0.0/12** | B |
| **192.168.0.0 – 192.168.255.255** | **192.168.0.0/16** | C |

> Így sok cég/otthon használhatja ugyanazokat a címeket – de ahhoz, hogy az internetet elérjék, a privát címet **publikusra kell fordítani** → NAT.

---

## 2. NAT Intro – Mi a NAT?

A **NAT** (Network Address Translation) a csomagok **forrás** és/vagy **cél IP-címét** módosítja. CCNA szinten a **source NAT** a téma: a belső privát forráscímet a router publikus címre cseréli a kimenő csomagokban, a válaszokban pedig visszafordítja.

```mermaid
sequenceDiagram
    participant PC as PC1 192.168.0.167
    participant R as R1 (NAT)
    participant S as 8.8.8.8
    PC->>R: Src 192.168.0.167 → Dst 8.8.8.8
    Note over R: forrás csere: 192.168.0.167 → 100.0.0.1
    R->>S: Src 100.0.0.1 → Dst 8.8.8.8
    S->>R: Src 8.8.8.8 → Dst 100.0.0.1
    Note over R: cél visszacsere: 100.0.0.1 → 192.168.0.167
    R->>PC: Src 8.8.8.8 → Dst 192.168.0.167
```

| NAT típus | Leírás | Nap |
|---|---|---|
| **Static NAT** | **1:1** kézi leképezés privát ↔ publikus | Day 44 |
| **Dynamic NAT** | Privát → publikus **pool**-ból, automatikusan | Day 45 |
| **PAT** (NAT overload) | Sok privát → **egy** publikus cím, **portszámokkal** | Day 45 |

---

## 3. Static NAT – Statikus NAT

- **Egy-az-egyhez** (one-to-one) leképezés: egy inside local cím mindig ugyanarra az inside global címre fordul.
- Minden belső hoszthoz **külön publikus cím** kell → nem spórol címet, de lehetővé teszi, hogy **kívülről is elérhető** legyen a belső hoszt (pl. szerver).
- Ha két belső hoszt ugyanarra a publikus címre lenne fordítva → nem lehet (statikusnál egyedi).

---

## 4. Static NAT Configuration – Beállítás

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.0.167"] --- R1
    PC2["PC2<br/>192.168.0.168"] --- R1
    R1["R1<br/>G0/1: inside<br/>G0/0: outside 100.0.0.2"] --- ISP(("Internet")) --- S["8.8.8.8"]
```

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside              ! belső interfész
R1(config-if)# interface g0/0
R1(config-if)# ip nat outside             ! külső interfész
R1(config-if)# exit
R1(config)# ip nat inside source static 192.168.0.167 100.0.0.1
R1(config)# ip nat inside source static 192.168.0.168 100.0.0.2
```

```text
R1# show ip nat translations
Pro  Inside global     Inside local        Outside local     Outside global
icmp 100.0.0.1:1       192.168.0.167:1     8.8.8.8:1         8.8.8.8:1
udp  100.0.0.2:56310   192.168.0.168:56310 8.8.8.8:53        8.8.8.8:53
---  100.0.0.1         192.168.0.167       ---               ---
---  100.0.0.2         192.168.0.168       ---               ---
```

> A statikus bejegyzések (`---` sorok) mindig ott vannak; az aktív kapcsolatok (protokollal, portokkal) dinamikusan jönnek-mennek.

---

## 5. Cisco NAT Terminology – Inside/Outside, Local/Global

| Fogalom | Jelentés |
|---|---|
| **Inside** | A NAT-olt (belső) hálózat felőli hoszt |
| **Outside** | A külső hálózat felőli hoszt |
| **Local** | A cím, ahogy a **belső** hálózatból látszik |
| **Global** | A cím, ahogy a **külső** hálózatból látszik |

| Cím | A példában | Leírás |
|---|---|---|
| **Inside local** | 192.168.0.167 | A belső hoszt címe a belső hálózatban (általában privát) |
| **Inside global** | 100.0.0.1 | A belső hoszt címe kívülről nézve (NAT után) |
| **Outside local** | 8.8.8.8 | A külső hoszt címe belülről nézve |
| **Outside global** | 8.8.8.8 | A külső hoszt címe a külső hálózatban |

> Source NAT esetén az **outside local = outside global** (a külső címet nem fordítjuk). Csak az inside local ↔ inside global változik.

---

## 6. clear ip nat translation & show ip nat statistics

```text
R1# clear ip nat translation *        ! az összes DINAMIKUS bejegyzés törlése (a statikusak maradnak)

R1# show ip nat statistics
Total active translations: 4 (2 static, 2 dynamic; 2 extended)
Outside interfaces:
  GigabitEthernet0/0
Inside interfaces:
  GigabitEthernet0/1
Hits: 112  Misses: 2
```

**Parancsösszefoglaló:**

| Parancs | Feladat |
|---|---|
| `ip nat inside` / `ip nat outside` | Interfész szerepe |
| `ip nat inside source static <inside local> <inside global>` | Static NAT |
| `show ip nat translations` | Fordítási tábla |
| `show ip nat statistics` | Statisztika |
| `clear ip nat translation *` | Dinamikus fordítások törlése |

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik cím privát: 172.32.1.1, 172.20.5.5, 192.169.1.1, 10.255.0.1?

<details><summary>Megoldás</summary>

**172.20.5.5** (172.16.0.0/12) és **10.255.0.1** (10.0.0.0/8). A 172.32.x és a 192.169.x publikus.

</details>

### Quiz 2

A `show ip nat translations` kimenetben `Inside local 10.1.1.10`, `Inside global 203.0.113.5`. Melyik a belső szerver címe kívülről nézve?

<details><summary>Megoldás</summary>

**203.0.113.5** (inside global).

</details>

### Quiz 3

Állíts be Static NAT-ot: a 10.0.0.50 belső szerver kívülről a 198.51.100.50-en legyen elérhető (G0/0 belső, G0/1 külső)!

<details><summary>Megoldás</summary>

```text
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
ip nat inside source static 10.0.0.50 198.51.100.50
```

</details>

### Quiz 4

Mit töröl a `clear ip nat translation *`?

<details><summary>Megoldás</summary>

Csak a **dinamikus** fordításokat; a statikus bejegyzések megmaradnak.

</details>

### Quiz 5

Source NAT esetén melyik két cím egyezik meg mindig?

<details><summary>Megoldás</summary>

Az **outside local** és az **outside global**.

</details>

---

## 8. Network Engineer szempont – NAT a gyakorlatban

- Otthoni routereden **PAT** fut (Day 45): minden eszköz egy publikus címen megy ki.
- Static NAT tipikus felhasználása: belső **szerverek** elérhetővé tétele kívülről (ma inkább port forwardinggal / static PAT-tal, tűzfalon).
- Hibakeresés: rossz `ip nat inside/outside` jelölés az egyik leggyakoribb NAT-hiba.
- A NAT megtöri az end-to-end elvet – egyes protokollok (IPsec, SIP) külön támogatást igényelnek (NAT-T, ALG).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| RFC 1918 | **10.0.0.0/8**, **172.16.0.0/12**, **192.168.0.0/16** |
| NAT | IP-cím fordítás; source NAT: belső privát → publikus |
| Static NAT | 1:1, `ip nat inside source static <local> <global>` |
| Interfészek | `ip nat inside`, `ip nat outside` |
| Inside local | Belső hoszt, belülről nézve (privát) |
| Inside global | Belső hoszt, kívülről nézve (publikus) |
| Outside local/global | Külső hoszt (source NAT-nál egyeznek) |
| Ellenőrzés | `show ip nat translations`, `show ip nat statistics`, `clear ip nat translation *` |

### Legfontosabb megjegyzendő ismeretek

- A három **privát tartomány** fejből (főleg a **172.16.0.0/12** határai: 172.16–172.31).
- **Inside local ↔ inside global** a lényeg.
- Static NAT 1:1 – nem spórol címet, de kívülről elérhetővé teszi a hosztot.

> **Kapcsolódó későbbi tananyag:** Day 45 – Dynamic NAT, PAT · Day 53 – WAN Architectures · Day 35 – Extended ACLs.

> 🧪 **Gyakorold:** [Day 44 Lab – Static NAT (statikus címfordítás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik **nem** RFC 1918 privát tartomány?
- A) 10.0.0.0/8
- B) 172.16.0.0/12
- C) 192.168.0.0/16
- D) 169.254.0.0/16

<details><summary>Megoldás</summary>

**D)** – APIPA (link-local), nem RFC 1918.

</details>

**2.** Mi a belső hoszt kívülről látható címének neve a Cisco terminológiában?
- A) Inside local
- B) Inside global
- C) Outside local
- D) Outside global

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik parancs állít be Static NAT-ot?
- A) `ip nat static 10.1.1.1 203.0.113.1`
- B) `ip nat inside source static 10.1.1.1 203.0.113.1`
- C) `ip nat outside source static 203.0.113.1 10.1.1.1`
- D) `ip nat inside static source 10.1.1.1 203.0.113.1`

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Milyen kapcsolatot hoz létre a Static NAT?
- A) Many-to-one
- B) One-to-one
- C) Many-to-many pool
- D) One-to-many

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik paranccsal jelölöd a router LAN felé néző interfészét a NAT számára?
- A) `ip nat inside`
- B) `ip nat local`
- C) `ip nat private`
- D) `nat enable inside`

<details><summary>Megoldás</summary>

**A)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

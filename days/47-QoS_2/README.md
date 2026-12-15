# Day 47 – QoS (Part 2) (Szolgáltatásminőség 2.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 47 |
| **Témakör** | IP Services – QoS: osztályozás, jelölés, sorkezelés, shaping/policing |
| **Forrás** | [Day 47 – QoS (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A forgalom osztályozása és jelölése (PCP/CoS, IP Precedence, DSCP: DF, EF, AF, CS), az RFC 4594 ajánlásai, a trust boundary, a sorkezelés (CBWFQ, LLQ) és a shaping/policing működése. |

> **Videó fejezetei:** Introduction · Things we'll cover · Classification · PCP/CoS · IP ToS byte · IP Precedence · DSCP · DF / EF · AF · AF summary chart · CS · RFC 4594 · Trust boundaries · Queuing/Congestion management · Shaping and Policing · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 47 Lab – QoS (alapvető QoS konfiguráció)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Classification – Osztályozás](#1-classification--osztályozás)
2. [PCP/CoS – Layer 2 jelölés](#2-pcpcos--layer-2-jelölés)
3. [IP ToS Byte & IP Precedence – Layer 3 jelölés (régi)](#3-ip-tos-byte--ip-precedence--layer-3-jelölés-régi)
4. [DSCP – DF, EF, AF, CS](#4-dscp--df-ef-af-cs)
5. [RFC 4594 – Ajánlott jelölések](#5-rfc-4594--ajánlott-jelölések)
6. [Trust Boundaries – A bizalmi határ](#6-trust-boundaries--a-bizalmi-határ)
7. [Queuing / Congestion Management – Sorkezelés](#7-queuing--congestion-management--sorkezelés)
8. [Shaping and Policing – Forgalomformálás és -korlátozás](#8-shaping-and-policing--forgalomformálás-és--korlátozás)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – QoS tervezés](#10-network-engineer-szempont--qos-tervezés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Classification – Osztályozás

A QoS első lépése: a forgalom **besorolása** osztályokba, hogy osztályonként eltérően kezelhessük. Mi alapján?

| Módszer | Példa |
|---|---|
| **ACL** | Forrás/cél IP, port alapján |
| **NBAR** (Network Based Application Recognition) | **Deep packet inspection** – az L7 alkalmazást is felismeri |
| **Jelölések** a fejlécben | L2: **PCP** (802.1Q tag); L3: **DSCP** (IP fejléc) |

A **marking** (jelölés): a csomag fejlécébe írt érték, hogy a többi eszköz ne vizsgálja újra, csak a jelölést nézze.

---

## 2. PCP/CoS – Layer 2 jelölés

- A **802.1Q tag** 3 bites **PCP** (Priority Code Point) mezője – más néven **CoS** (Class of Service). Értékei: **0–7**.
- Csak **trunk** (taggelt) linken létezik – kivétel: a native VLAN és az access portok forgalmán nincs.

| PCP | Név | Tipikus forgalom |
|:-:|---|---|
| 0 | Best effort (BE) | Alapértelmezett |
| 1 | Background | |
| 2 | Excellent effort | |
| 3 | Critical applications | Hangvezérlés (signaling) |
| 4 | Video | |
| **5** | **Voice** | **Hang** |
| 6 | Internetwork control | Routing protokollok |
| 7 | Network control | |

> Az IP telefon a hangot **PCP 5**-tel jelöli (a voice VLAN taggelt, Day 46).

---

## 3. IP ToS Byte & IP Precedence – Layer 3 jelölés (régi)

- Az IPv4 fejléc 8 bites **ToS** (Type of Service) bájtja (IPv6-ban: Traffic Class).
- Eredetileg az első **3 bit** volt az **IP Precedence** (IPP, 0–7) – a PCP-hez hasonló.
- Ma a ToS bájtot **DSCP** (6 bit) + **ECN** (2 bit) mezőkre osztjuk.

```text
  ToS bájt:   [ IPP (3) | ... ]               ← régi
              [   DSCP (6 bit)   | ECN (2) ]  ← mai
```

---

## 4. DSCP – DF, EF, AF, CS

A **DSCP** (Differentiated Services Code Point) 6 bites (0–63). A szabványos értékek:

| Jelölés | DSCP | Jelentés |
|---|:-:|---|
| **DF** (Default Forwarding) | **0** | Best effort |
| **EF** (Expedited Forwarding) | **46** | Alacsony késleltetés/vesztés/jitter – **hang** |
| **AF** (Assured Forwarding) | lásd táblázat | 4 osztály × 3 drop precedence |
| **CS** (Class Selector) | 0, 8, 16 … 56 | Visszafelé kompatibilis az IP Precedence-szel |

**AF** – `AFxy`: **x = osztály (1–4)** (nagyobb = jobb sor), **y = drop precedence (1–3)** (nagyobb = **nagyobb eséllyel dobják**). Képlet: **DSCP = 8x + 2y**.

| | Low drop (1) | Medium drop (2) | High drop (3) |
|---|:-:|:-:|:-:|
| **Class 4** | AF41 = **34** | AF42 = 36 | AF43 = 38 |
| **Class 3** | AF31 = 26 | AF32 = 28 | AF33 = 30 |
| **Class 2** | AF21 = 18 | AF22 = 20 | AF23 = 22 |
| **Class 1** | AF11 = 10 | AF12 = 12 | AF13 = 14 |

> ⚠️ AF-nél a **második** szám nagyobb értéke **rosszabb** (nagyobb drop esély) – AF41 jobb, mint AF43.

**CS** – `CSx`: az IPP értéket (x) a DSCP első 3 bitjére teszi, a többi 0 → **DSCP = 8x** (CS0=0, CS1=8, … CS5=40, CS6=48, CS7=56).

---

## 5. RFC 4594 – Ajánlott jelölések

Az **RFC 4594** ajánlást ad, melyik forgalmat milyen DSCP-vel jelöljük (a vizsgára elég néhány):

| Forgalom | DSCP |
|---|---|
| **Hang (voice)** | **EF** |
| Interaktív videó | **AF4x** |
| Streaming videó | **AF3x** |
| Nagy prioritású adat | **AF2x** |
| Best effort | **DF** |
| Hálózatvezérlés (routing) | CS6 |

---

## 6. Trust Boundaries – A bizalmi határ

- A **trust boundary** az a pont, ahol az eszközök **elhiszik** a bejövő jelölést (nem írják felül).
- A határon **kívüli** jelöléseket a switch **átírja** (re-mark), hogy egy felhasználó ne jelölhesse a saját forgalmát EF-re.
- Tipikus megoldás: a határ az **IP telefonnál** van – a telefon a saját hangját megbízhatóan jelöli (EF/PCP 5), a mögötte lévő PC forgalmát pedig **átjelöli** (0-ra).

```mermaid
flowchart LR
    PC["PC<br/>(nem megbízható)"] --> PH["IP telefon<br/>⟵ trust boundary"]
    PH --> SW["Access switch"]
    SW --> R["Router / WAN"]
```

---

## 7. Queuing / Congestion Management – Sorkezelés

Egy interfésznek **több kimeneti sora** lehet. A **scheduler** dönti el, melyik sorból mikor küld.

| Módszer | Működés |
|---|---|
| **Round-robin** | Felváltva minden sorból egy csomag |
| **Weighted round-robin** | Súlyozva – egyes sorokból több |
| **CBWFQ** (Class-Based Weighted Fair Queuing) | Osztályonként **garantált sávszélesség-arány** (súlyozott round-robin) |
| **LLQ** (Low Latency Queuing) | CBWFQ + egy **strict priority** sor: ha van benne csomag, **mindig az megy először** – hanghoz/videóhoz |

> ⚠️ Az LLQ priority sora kiéheztetheti a többit, ezért **policinggal** korlátozzuk a sávszélességét.

---

## 8. Shaping and Policing – Forgalomformálás és -korlátozás

Mindkettő a forgalom **sebességét korlátozza**, ha meghaladja a beállított rátát:

| | **Shaping** | **Policing** |
|---|---|---|
| Túllépéskor | **Puffereli** (sorba teszi) és később küldi | **Eldobja** (vagy átjelöli) |
| Hatás | Késleltetés nő, kevesebb drop | Nincs késleltetés, de drop |
| Tipikus hely | Ügyfél oldalán, a szolgáltató felé (hogy ne lépje túl a szerződött rátát) | Szolgáltató oldalán, a bejövő forgalmon |

- **Burst:** rövid ideig a ráta túlléphető (TCP-barát).
- Példa: 1 Gbps fizikai link, de csak 300 Mbps-ot fizettünk elő → a szolgáltató **policing**-gal korlátoz, mi **shaping**-gel simítjuk a forgalmat 300 Mbps alá.

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi az AF32 DSCP értéke?

<details><summary>Megoldás</summary>

8 × 3 + 2 × 2 = **28**.

</details>

### Quiz 2

Melyiket dobja el nagyobb eséllyel WRED: AF21 vagy AF23?

<details><summary>Megoldás</summary>

**AF23** (nagyobb drop precedence).

</details>

### Quiz 3

Melyik DSCP érték ajánlott hangforgalomhoz, és mennyi a számértéke?

<details><summary>Megoldás</summary>

**EF**, DSCP **46**.

</details>

### Quiz 4

Melyik sorkezelési módszer ad strict priority sort a hangnak?

<details><summary>Megoldás</summary>

**LLQ** (Low Latency Queuing).

</details>

### Quiz 5

Mi a különbség a shaping és a policing között a túllépő forgalom kezelésében?

<details><summary>Megoldás</summary>

**Shaping** puffereli (késlelteti), **policing** eldobja (vagy átjelöli).

</details>

---

## 10. Network Engineer szempont – QoS tervezés

- A QoS **end-to-end** működik csak jól – egyetlen jelölést átíró vagy figyelmen kívül hagyó eszköz elronthatja.
- Az internet általában **nem tartja meg** a DSCP jelöléseket – QoS-t a saját hálózatban és a szolgáltatói MPLS WAN-on lehet garantálni.
- A QoS **nem** pótolja a sávszélességet: tartós torlódásnál bővíteni kell.
- Cisco-n a QoS beállítás **MQC** (Modular QoS CLI) formában történik: `class-map` → `policy-map` → `service-policy` (nem CCNA-szintű részletesség).

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Osztályozás | ACL, NBAR (L7), PCP, DSCP |
| PCP/CoS | 3 bit a 802.1Q tagben; **hang = 5** |
| IPP | ToS első 3 bitje (régi) |
| DSCP | 6 bit; **DF = 0**, **EF = 46**, **AFxy = 8x + 2y**, **CSx = 8x** |
| AF | x: osztály (nagyobb jobb), y: drop (nagyobb rosszabb) |
| RFC 4594 | Hang EF, interaktív videó AF4x, streaming AF3x, adat AF2x, BE DF |
| Trust boundary | Ahol a jelölést elfogadjuk; tipikusan az IP telefon |
| CBWFQ / LLQ | Garantált arány / + strict priority sor |
| Shaping / policing | Pufferel / eldob |

### Legfontosabb megjegyzendő ismeretek

- **EF = 46** (hang), **AF41 = 34**, **AF11 = 10**, **CS5 = 40**.
- **LLQ** a hang/videó strict priority sora.
- **Shaping késleltet, policing eldob.**

> **Kapcsolódó későbbi tananyag:** Day 48 – Security Fundamentals · Day 53 – WAN (MPLS, QoS a szolgáltatónál) · Day 56–58 – Wireless.

> 🧪 **Gyakorold:** [Day 47 Lab – QoS (alapvető QoS konfiguráció)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mennyi az EF DSCP értéke?
- A) 34
- B) 40
- C) 46
- D) 48

<details><summary>Megoldás</summary>

**C) 46.**

</details>

**2.** Melyik AF jelölés kapja a legjobb kezelést és a legkisebb eldobási esélyt?
- A) AF11
- B) AF13
- C) AF41
- D) AF43

<details><summary>Megoldás</summary>

**C) AF41.**

</details>

**3.** Hány bites a PCP mező, és milyen értéket kap általában a hang?
- A) 3 bit, 5
- B) 6 bit, 46
- C) 3 bit, 7
- D) 8 bit, 5

<details><summary>Megoldás</summary>

**A)**

</details>

**4.** Melyik állítás igaz a policingra?
- A) A túllépő forgalmat puffereli
- B) A túllépő forgalmat eldobja vagy átjelöli
- C) Csak L2 jelöléssel működik
- D) Strict priority sort hoz létre

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Hol húzzuk meg tipikusan a trust boundary-t, ha a felhasználó PC-je IP telefon mögött van?
- A) A PC-nél
- B) Az IP telefonnál
- C) A WAN routernél
- D) A core switchnél

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

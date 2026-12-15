# Day 37 – NTP (Időszinkronizálás)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 37 |
| **Témakör** | IP Services – Network Time Protocol |
| **Forrás** | [Day 37 – NTP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, miért fontos a pontos idő a hálózati eszközökön, beállítani kézzel az órát (software és hardware clock, időzóna, nyári időszámítás), megismerni az NTP működését (reference clock, stratum, hierarchia), és beállítani az NTP-t kliens, szerver és symmetric active módban, hitelesítéssel. |

> **Videó fejezetei:** Introduction · Things we'll cover · The importance of time · 'show logging' · Manual time configuration · Hardware Clock configuration · Time Zone configuration · Daylight Saving (Summer) Time · Manual time configuration review · Network Time Protocol intro · Reference clocks · NTP Hierarchy · NTP configuration · NTP Server mode · Symmetric Active mode · NTP authentication · NTP Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 37 Lab – NTP (időszinkronizálás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [The Importance of Time – Miért fontos az idő?](#1-the-importance-of-time--miért-fontos-az-idő)
2. [Manual Time Configuration – Kézi időbeállítás](#2-manual-time-configuration--kézi-időbeállítás)
3. [Time Zone & Daylight Saving – Időzóna és nyári időszámítás](#3-time-zone--daylight-saving--időzóna-és-nyári-időszámítás)
4. [NTP Intro – Az NTP alapjai](#4-ntp-intro--az-ntp-alapjai)
5. [Reference Clocks & NTP Hierarchy – Referenciaórák, stratum](#5-reference-clocks--ntp-hierarchy--referenciaórák-stratum)
6. [NTP Configuration – NTP kliens beállítása](#6-ntp-configuration--ntp-kliens-beállítása)
7. [NTP Server & Symmetric Active Mode – Szerver és peer mód](#7-ntp-server--symmetric-active-mode--szerver-és-peer-mód)
8. [NTP Authentication – Hitelesítés](#8-ntp-authentication--hitelesítés)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Idő a gyakorlatban](#10-network-engineer-szempont--idő-a-gyakorlatban)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. The Importance of Time – Miért fontos az idő?

- A hálózati eszközök **naplói** (log, syslog – Day 41) **időbélyeget** kapnak. Ha az eszközök órája eltér, nem lehet összevetni, mi mikor történt több eszközön (hibakeresés, biztonsági incidens).
- Pontos idő kell a **tanúsítványokhoz**, hitelesítéshez, ütemezett feladatokhoz is.

```text
R1# show logging
...
*Dec 15 09:12:44.511: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up
```

> A csillag (`*`) az időbélyeg előtt azt jelzi, hogy az óra **nem megbízható** (nincs szinkronizálva).

---

## 2. Manual Time Configuration – Kézi időbeállítás

| Óra | Leírás |
|---|---|
| **Software clock** | Ezt használja az IOS (`show clock`). Újraindításkor alaphelyzetbe áll (ha nincs hardware clock). |
| **Hardware clock** (calendar) | Elemes óra, újraindítás után is megtartja az időt. |

```text
R1# clock set 14:30:00 15 Dec 2026             ! privileged EXEC (nem config mód!)
R1# show clock detail
14:30:02.123 UTC Tue Dec 15 2026
Time source is user configuration

R1# calendar set 14:30:00 15 Dec 2026          ! hardware clock beállítása
R1# clock update-calendar                      ! calendar ← software clock
R1# clock read-calendar                        ! software clock ← calendar
R1# show calendar
```

---

## 3. Time Zone & Daylight Saving – Időzóna és nyári időszámítás

```text
R1(config)# clock timezone CET 1                                   ! UTC+1, a név tetszőleges
R1(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
```

> Magyarországon: **CET (UTC+1)**, nyáron **CEST (UTC+2)**. A `recurring` évente ismétlődő szabály: kezdő hét/nap/hónap/óra → befejező hét/nap/hónap/óra.

**Összefoglalva a kézi beállítás:** `clock set` (EXEC) · `calendar set` (EXEC) · `clock update-calendar` / `clock read-calendar` · `clock timezone` (config) · `clock summer-time` (config).

---

## 4. NTP Intro – Az NTP alapjai

- **NTP** (Network Time Protocol): az eszközök órájának automatikus szinkronizálása hálózaton keresztül.
- **UDP 123** (forrás és cél port is).
- Pontosság: LAN-on ~1 ms, interneten ~10–100 ms.
- Az NTP **kliens** egy **szerver** idejéhez igazodik. Az NTP **UTC**-t használ, az időzónát minden eszköz **helyben** állítja be.
- Cisco routerek lehetnek **kliens**, **szerver** és **symmetric active** (peer) módban, egyszerre többen is.

---

## 5. Reference Clocks & NTP Hierarchy – Referenciaórák, stratum

- **Reference clock:** nagyon pontos időforrás – **atomóra**, **GPS**.
- **Stratum:** a referenciaórától mért „távolság” (hop). Minél kisebb, annál pontosabb.

```mermaid
flowchart TB
    RC["Reference clock (atomóra, GPS)<br/>Stratum 0"] --> S1["Stratum 1 szerver<br/>(primary server)"]
    S1 --> S2a["Stratum 2"]
    S1 --> S2b["Stratum 2"]
    S2a <-. "symmetric active (peer)" .-> S2b
    S2a --> S3["Stratum 3 (pl. a te routered)"]
```

| Stratum | Jelentés |
|---|---|
| **0** | Referenciaóra (nem hálózati eszköz) |
| **1** | Közvetlenül a referenciaórához kapcsolódik (**primary server**) |
| 2–15 | **Secondary server** – NTP-n szinkronizál |
| **16** | **Szinkronizálatlan**, nem használható időforrás |

- Az azonos stratumú szerverek **peer**-ként (symmetric active mód) egymással is szinkronizálhatnak a nagyobb pontosság érdekében.

---

## 6. NTP Configuration – NTP kliens beállítása

```text
R1(config)# ntp server 216.239.35.0 prefer       ! time.google.com, előnyben részesített
R1(config)# ntp server 216.239.35.4
R1(config)# ntp source loopback0                 ! NTP üzenetek forrása (stabil cím)
R1(config)# ntp update-calendar                  ! a hardware clock-ot is NTP-ről frissítse
```

```text
R1# show ntp associations
  address         ref clock       st   when   poll reach  delay  offset   disp
*~216.239.35.0    .GOOG.           1     58     64   377  8.12   -0.231   0.97
+~216.239.35.4    .GOOG.           1     12     64   377  8.40   -0.118   1.02
 * sys.peer, # selected, + candidate, - outlyer, x falseticker, ~ configured

R1# show ntp status
Clock is synchronized, stratum 2, reference is 216.239.35.0

R1# show clock detail
Time source is NTP
```

> R1 stratumja a szerverénél **eggyel nagyobb** (szerver 1 → R1 **2**). Egy router több szervert is beállíthat; a `*` a kiválasztott (sys.peer).

---

## 7. NTP Server & Symmetric Active Mode – Szerver és peer mód

**NTP server mód:** egy NTP kliensként szinkronizált router **automatikusan szerverként** is működik a többi eszköznek.

```mermaid
flowchart LR
    G["Internet NTP<br/>stratum 1"] --> R1["R1 – stratum 2"]
    R1 --> R2["R2 – stratum 3"]
    R1 --> R3["R3 – stratum 3"]
    R2 --> R4["R4 – stratum 4"]
```

```text
R2(config)# ntp server 10.0.0.1       ! R1 loopbackje
```

**Ha nincs külső időforrás** – a router legyen **master** (saját órája a forrás):

```text
R1(config)# ntp master [stratum]      ! alapértelmezés: stratum 8
```

**Symmetric active mód** (peer) – két egyenrangú eszköz egymáshoz szinkronizál:

```text
R2(config)# ntp peer 10.0.0.3
R3(config)# ntp peer 10.0.0.2
```

| Mód | Parancs | Szerep |
|---|---|---|
| Client (+ server) | `ntp server <IP>` | Szinkronizál, és kiszolgál másokat |
| Master | `ntp master [stratum]` | Saját óra mint referencia |
| Symmetric active | `ntp peer <IP>` | Egyenrangú peerek |

---

## 8. NTP Authentication – Hitelesítés

Védi a klienst attól, hogy hamis szervertől fogadjon el időt. **Opcionális**, a kliens és a szerver kulcsának egyeznie kell.

```text
! Kliens és szerver oldalon is:
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 jelszo123
R1(config)# ntp trusted-key 1
! Csak a kliensen – melyik szervernél melyik kulcs:
R2(config)# ntp server 10.0.0.1 key 1
```

| Parancs | Feladat |
|---|---|
| `ntp authenticate` | Hitelesítés bekapcsolása |
| `ntp authentication-key <id> md5 <kulcs>` | Kulcs létrehozása |
| `ntp trusted-key <id>` | A kulcs megbízhatóként jelölése |
| `ntp server <IP> key <id>` | A szerverhez tartozó kulcs |

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik módban kell kiadni a `clock set` parancsot, és melyikben a `clock timezone`-t?

<details><summary>Megoldás</summary>

`clock set` – **privileged EXEC**; `clock timezone` – **global config**.

</details>

### Quiz 2

R3 egy stratum 3 szerverhez szinkronizál. Milyen stratumú lesz R3?

<details><summary>Megoldás</summary>

**Stratum 4.**

</details>

### Quiz 3

Milyen porton és protokollon működik az NTP?

<details><summary>Megoldás</summary>

**UDP 123.**

</details>

### Quiz 4

Egy zárt laborhálózatban nincs internet. Hogyan lesz R1 az NTP szerver?

<details><summary>Megoldás</summary>

`ntp master` (alapból stratum 8), a többi eszközön `ntp server <R1 IP>`.

</details>

### Quiz 5

Írd le a kliensoldali NTP hitelesítés parancsait (kulcs 5, jelszó `ccna`, szerver 10.1.1.1)!

<details><summary>Megoldás</summary>

```text
ntp authenticate
ntp authentication-key 5 md5 ccna
ntp trusted-key 5
ntp server 10.1.1.1 key 5
```

</details>

---

## 10. Network Engineer szempont – Idő a gyakorlatban

- Minden eszközön állíts be NTP-t, **mindig ugyanabban az időzónában** (sok cég UTC-t használ a logokhoz, hogy több ország eszközei egyezzenek).
- Állíts be **legalább 2–3** NTP szervert redundanciának.
- A `service timestamps log datetime msec localtime show-timezone` paranccsal a logok pontos, olvasható időbélyeget kapnak.
- `ntp source loopback0` – így az NTP nem függ egy fizikai interfész állapotától, és az ACL-ekben is egyszerűbb engedni.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Software / hardware clock | `clock set` / `calendar set` (EXEC); `clock update-calendar`, `clock read-calendar` |
| Időzóna | `clock timezone <név> <offset>`, `clock summer-time … recurring` |
| NTP | **UDP 123**, UTC-t szinkronizál |
| Stratum | 0 = referenciaóra, 1 = primary, 2–15 secondary, **16 = szinkronizálatlan** |
| Kliens | `ntp server <IP> [prefer]` (egyben szerver is lesz) |
| Master | `ntp master [stratum]` (alap **8**) |
| Peer | `ntp peer <IP>` (symmetric active) |
| Hitelesítés | `ntp authenticate`, `ntp authentication-key`, `ntp trusted-key`, `ntp server … key` |
| Ellenőrzés | `show ntp associations`, `show ntp status`, `show clock detail` |

### Legfontosabb megjegyzendő ismeretek

- A pontos idő a **logok összevetéséhez** kell.
- Stratum: a szerverénél **eggyel nagyobb**; 16 = nem szinkronizált.
- `ntp server` = kliens (és szerver), `ntp master` = saját óra, `ntp peer` = symmetric active.

> **Kapcsolódó későbbi tananyag:** Day 41 – Syslog (időbélyegek) · Day 42 – SSH · Day 48 – Security Fundamentals.

> 🧪 **Gyakorold:** [Day 37 Lab – NTP (időszinkronizálás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik porton működik az NTP?
- A) TCP 123
- B) UDP 123
- C) UDP 161
- D) TCP 21

<details><summary>Megoldás</summary>

**B) UDP 123.**

</details>

**2.** Mit jelent a 16-os stratum?
- A) A legpontosabb időforrás
- B) Atomóra
- C) Szinkronizálatlan eszköz
- D) GPS óra

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** Melyik paranccsal állítod be, hogy a router saját órája legyen az NTP referencia?
- A) `ntp server self`
- B) `ntp master`
- C) `ntp peer 127.0.0.1`
- D) `ntp source`

<details><summary>Megoldás</summary>

**B) `ntp master`.**

</details>

**4.** Melyik paranccsal frissíted a hardware clock-ot a software clock alapján?
- A) `clock read-calendar`
- B) `clock update-calendar`
- C) `calendar sync`
- D) `clock set calendar`

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik parancs állít be symmetric active módot?
- A) `ntp server`
- B) `ntp master`
- C) `ntp peer`
- D) `ntp symmetric`

<details><summary>Megoldás</summary>

**C) `ntp peer`.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

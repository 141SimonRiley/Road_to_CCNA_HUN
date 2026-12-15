# Day 36 – CDP & LLDP (CDP és LLDP)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 36 |
| **Témakör** | Network Access – Layer 2 Discovery Protocols |
| **Forrás** | [Day 36 – CDP & LLDP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a Layer 2 felderítő protokollok célját, a CDP és az LLDP működését, időzítőit, beállítását és ellenőrző (`show`) parancsait, valamint a két protokoll különbségeit. |

> **Videó fejezetei:** Introduction · Things we'll cover · L2 Discovery Protocols intro · CDP intro · CDP verification ('show' commands) · CDP configuration · LLDP intro · LLDP configuration · LLDP verification ('show' commands) · CDP Wireshark capture · LLDP Wireshark capture · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 36 Lab – CDP & LLDP (szomszédfelderítés)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [L2 Discovery Protocols – Layer 2 felderítő protokollok](#1-l2-discovery-protocols--layer-2-felderítő-protokollok)
2. [CDP Intro – A CDP alapjai](#2-cdp-intro--a-cdp-alapjai)
3. [CDP Verification – CDP show parancsok](#3-cdp-verification--cdp-show-parancsok)
4. [CDP Configuration – CDP beállítása](#4-cdp-configuration--cdp-beállítása)
5. [LLDP Intro – Az LLDP alapjai](#5-lldp-intro--az-lldp-alapjai)
6. [LLDP Configuration – LLDP beállítása](#6-lldp-configuration--lldp-beállítása)
7. [LLDP Verification – LLDP show parancsok](#7-lldp-verification--lldp-show-parancsok)
8. [CDP vs LLDP & Wireshark – Összehasonlítás, csomagelemzés](#8-cdp-vs-lldp--wireshark--összehasonlítás-csomagelemzés)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Felderítés és biztonság](#10-network-engineer-szempont--felderítés-és-biztonság)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. L2 Discovery Protocols – Layer 2 felderítő protokollok

A **Layer 2 discovery** protokollokkal az eszközök **hirdetik magukat** a közvetlenül csatlakozó szomszédoknak, és **információt gyűjtenek** róluk (név, modell, interfész, IP-cím, IOS verzió…).

- **Csak közvetlen szomszédok** között működnek: a hirdetéseket a szomszéd **nem továbbítja**.
- Hasznosak hálózati térkép készítéséhez és hibakereséshez („melyik switch melyik portjára dugtak?”).
- **Biztonsági kockázat:** a támadó is látja ezeket az infókat → ahol nem kell (pl. végeszközök felé), kapcsold ki.

| Protokoll | Típus | Alapból |
|---|---|---|
| **CDP** (Cisco Discovery Protocol) | **Cisco-saját** | ✅ Engedélyezve Cisco eszközökön |
| **LLDP** (Link Layer Discovery Protocol, IEEE **802.1AB**) | **Ipari szabvány** | ❌ Általában kikapcsolva Cisco eszközökön |

---

## 2. CDP Intro – A CDP alapjai

- Az üzeneteket **multicast** MAC-címre küldi: **0100.0CCC.CCCC**.
- **Időzítők:**

| Időzítő | Alapérték | Jelentés |
|---|:-:|---|
| **CDP timer** | **60 s** | Ilyen gyakran küld CDP üzenetet |
| **CDP holdtime** | **180 s** | Ennyi ideig tartja meg a szomszéd adatait új üzenet nélkül |

- **CDPv2** az alapértelmezett (több információt hordoz, pl. native VLAN, duplex).

```mermaid
flowchart LR
    R1["R1<br/>G0/0"] -- "CDP hirdetés (60 s)" --> SW1["SW1<br/>G0/1"]
    SW1 -- "CDP hirdetés (60 s)" --> R1
    SW1 -- "G0/2 ↔ G0/1" --- SW2["SW2"]
```

> R1 látja SW1-et, de **SW2-t nem** (nem közvetlen szomszéd).

---

## 3. CDP Verification – CDP show parancsok

```text
SW1# show cdp
Global CDP information:
    Sending CDP packets every 60 seconds
    Sending a holdtime value of 180 seconds
    Sending CDPv2 advertisements is enabled

SW1# show cdp traffic                         ! küldött/fogadott CDP csomagok száma
SW1# show cdp interface [g0/1]                ! melyik interfészen fut a CDP

SW1# show cdp neighbors
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability  Platform   Port ID
R1           Gig 0/1         156          R B S I   ISR4331    Gig 0/0
SW2          Gig 0/2         171          S I       WS-C2960   Gig 0/1
```

| Oszlop | Jelentés |
|---|---|
| Device ID | A szomszéd **hostname**-je |
| **Local Intrfce** | A **saját** interfész, amin a szomszéd látszik |
| Holdtme | Hátralévő holdtime (s) |
| Capability | Eszköztípus (R, S, P…) |
| Platform | Modell |
| **Port ID** | A **szomszéd** interfésze |

```text
SW1# show cdp neighbors detail     ! részletes: IP-cím, IOS verzió, native VLAN, duplex
SW1# show cdp entry R1             ! egy szomszéd részletei
```

> A `show cdp neighbors detail` a szomszéd **IP-címét** is megmutatja – így távoli eszközre SSH-zhatsz, ha nem tudod a címét.

---

## 4. CDP Configuration – CDP beállítása

```text
SW1(config)# no cdp run                    ! globálisan ki
SW1(config)# cdp run                       ! globálisan be
SW1(config)# interface g0/3
SW1(config-if)# no cdp enable              ! interfészen ki
SW1(config-if)# cdp enable                 ! interfészen be
SW1(config)# cdp timer 30                  ! küldési időköz
SW1(config)# cdp holdtime 120              ! holdtime
SW1(config)# no cdp advertise-v2           ! csak CDPv1
```

---

## 5. LLDP Intro – Az LLDP alapjai

- **IEEE 802.1AB** – szabványos, így **más gyártók** eszközeivel is működik.
- Cisco eszközökön ált. **alapból kikapcsolva**; egy eszközön a CDP és az LLDP **egyszerre** is futhat.
- Multicast MAC: **0180.C200.000E**.

| Időzítő | Alapérték | Jelentés |
|---|:-:|---|
| **LLDP timer** | **30 s** | Küldési időköz |
| **LLDP holdtime** | **120 s** | Megtartási idő |
| **LLDP reinit** | **2 s** | Várakozás az LLDP interfészen való (újra)indítása után |

---

## 6. LLDP Configuration – LLDP beállítása

```text
SW1(config)# lldp run                       ! globálisan be
SW1(config)# interface g0/1
SW1(config-if)# lldp transmit               ! küldés
SW1(config-if)# lldp receive                ! fogadás
SW1(config)# lldp timer 15
SW1(config)# lldp holdtime 60
SW1(config)# lldp reinit 3
```

> Az LLDP-nél a **küldés és fogadás külön** kapcsolható (`lldp transmit` / `lldp receive`) – a CDP-nél egyetlen `cdp enable` van. Globális `lldp run` után az interfészeken alapból mindkettő engedélyezett.

---

## 7. LLDP Verification – LLDP show parancsok

```text
SW1# show lldp
Global LLDP Information:
    Status: ACTIVE
    LLDP advertisements are sent every 30 seconds
    LLDP hold time advertised is 120 seconds
    LLDP interface reinitialisation delay is 2 seconds

SW1# show lldp traffic
SW1# show lldp interface

SW1# show lldp neighbors
Capability codes: (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
                  (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
Device ID      Local Intf     Hold-time  Capability      Port ID
R1             Gi0/1          110        R               Gi0/0
SW2            Gi0/2          95         B               Gi0/1

SW1# show lldp neighbors detail
SW1# show lldp entry R1
```

> Az LLDP-ben a switch képessége **B** (Bridge), nem S.

---

## 8. CDP vs LLDP & Wireshark – Összehasonlítás, csomagelemzés

| | **CDP** | **LLDP** |
|---|---|---|
| Szabvány | Cisco-saját | IEEE 802.1AB |
| Alapállapot Ciscón | **Bekapcsolva** | Kikapcsolva |
| Timer / holdtime | **60 / 180 s** | **30 / 120 s** (+ reinit 2 s) |
| Multicast MAC | 0100.0CCC.CCCC | 0180.C200.000E |
| Globális parancs | `cdp run` | `lldp run` |
| Interfész | `cdp enable` | `lldp transmit` + `lldp receive` |
| Switch képesség jele | S | B |

**Wireshark:**
- **CDP:** Ethernet (802.3) keret → LLC/SNAP fejléc → CDP. Az adatok **TLV**-kben (Type-Length-Value): Device ID, Addresses, Port ID, Capabilities, Software Version, Platform, Native VLAN, Duplex…
- **LLDP:** Ethernet II keret, **EtherType 0x88CC** → LLDP TLV-k: Chassis ID, Port ID, TTL (=holdtime), System Name, System Capabilities, Management Address…

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik parancs mutatja meg a szomszéd eszköz **IP-címét** CDP-vel?

<details><summary>Megoldás</summary>

`show cdp neighbors detail` (vagy `show cdp entry <név>`).

</details>

### Quiz 2

A `show cdp neighbors` kimenetben: `R1  Gig 0/1  ...  Gig 0/0`. Melyik interfész kié?

<details><summary>Megoldás</summary>

**Gig 0/1** a **saját** (Local Interface), **Gig 0/0** az **R1** interfésze (Port ID).

</details>

### Quiz 3

Melyek a CDP és az LLDP alapértelmezett időzítői?

<details><summary>Megoldás</summary>

CDP: **60 s timer, 180 s holdtime**. LLDP: **30 s timer, 120 s holdtime, 2 s reinit**.

</details>

### Quiz 4

Hogyan engedélyezed az LLDP-t egy switchen úgy, hogy a G0/5-ön csak fogadjon, de ne küldjön?

<details><summary>Megoldás</summary>

```text
lldp run
interface g0/5
 no lldp transmit
```

</details>

### Quiz 5

Biztonsági okból a G0/10 (vendég végeszköz) felé ki akarod kapcsolni a CDP-t, de máshol maradjon. Melyik parancs?

<details><summary>Megoldás</summary>

`interface g0/10` → `no cdp enable`.

</details>

---

## 10. Network Engineer szempont – Felderítés és biztonság

- A CDP/LLDP az egyik **legjobb hibakereső eszköz**: dokumentáció nélkül is kiderül, mi hova csatlakozik.
- **IP telefonok** CDP-vel/LLDP-MED-del kapják meg a **voice VLAN**-t (Day 46).
- **Biztonság:** a hozzáférési (access) portokon, internet felé néző interfészeken kapcsold ki – a hirdetések elárulják az IOS verziót, ami sebezhetőségek kereséséhez hasznos a támadónak.
- Vegyes gyártós környezetben (pl. Cisco + Aruba/HPE) **LLDP**-t használj.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| L2 discovery | Közvetlen szomszédok, nem továbbítódik; biztonsági kockázat |
| CDP | Cisco-saját, alapból **be**; 60 s / 180 s; CDPv2 |
| LLDP | IEEE **802.1AB**, alapból **ki**; 30 s / 120 s / 2 s reinit |
| CDP parancsok | `cdp run`, `cdp enable`, `cdp timer`, `cdp holdtime` |
| LLDP parancsok | `lldp run`, `lldp transmit`, `lldp receive`, `lldp timer/holdtime/reinit` |
| Ellenőrzés | `show cdp/lldp`, `… neighbors`, `… neighbors detail`, `… entry`, `… traffic`, `… interface` |
| Local Intf / Port ID | Saját interfész / a szomszéd interfésze |

### Legfontosabb megjegyzendő ismeretek

- A **CDP Cisco-saját és alapból be**, az **LLDP szabványos és alapból ki**.
- Időzítők: **CDP 60/180**, **LLDP 30/120/2**.
- `show … neighbors detail` → a szomszéd **IP-címe** és **IOS verziója**.

> **Kapcsolódó későbbi tananyag:** Day 46 – QoS Part 1 (Voice VLAN, IP telefonok) · Day 48 – Security Fundamentals.

> 🧪 **Gyakorold:** [Day 36 Lab – CDP & LLDP (szomszédfelderítés)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik IEEE szabvány írja le az LLDP-t?
- A) 802.1Q
- B) 802.1D
- C) 802.1AB
- D) 802.3ad

<details><summary>Megoldás</summary>

**C) 802.1AB.**

</details>

**2.** Mi a CDP alapértelmezett holdtime-ja?
- A) 30 s
- B) 60 s
- C) 120 s
- D) 180 s

<details><summary>Megoldás</summary>

**D) 180 s.**

</details>

**3.** Melyik paranccsal kapcsolod be az LLDP-t globálisan egy Cisco switchen?
- A) `lldp enable`
- B) `lldp run`
- C) `feature lldp`
- D) `lldp transmit`

<details><summary>Megoldás</summary>

**B) `lldp run`.**

</details>

**4.** Melyik állítás igaz a CDP-re?
- A) Ipari szabvány, minden gyártó támogatja
- B) A hirdetéseket a szomszédok továbbítják az egész hálózaton
- C) Cisco-saját, alapértelmezetten engedélyezett
- D) 30 másodpercenként küld

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik parancs mutatja meg a szomszéd IOS verzióját?
- A) `show cdp`
- B) `show cdp neighbors`
- C) `show cdp neighbors detail`
- D) `show cdp traffic`

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

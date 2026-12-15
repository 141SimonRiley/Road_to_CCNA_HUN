# Day 51 – Dynamic ARP Inspection (Dinamikus ARP-ellenőrzés)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 51 |
| **Témakör** | Security Fundamentals – Dynamic ARP Inspection (DAI) |
| **Forrás** | [Day 51 – Dynamic ARP Inspection](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az ARP és a Gratuitous ARP ismétlése, az ARP poisoning támadás megértése, a DAI működése (trusted/untrusted, DHCP Snooping binding tábla), beállítása rate-limitinggel és opcionális ellenőrzésekkel, valamint az ARP ACL-ek használata statikus címekhez. |

> **Videó fejezetei:** Introduction · Things we'll cover · ARP review · Gratuitous ARP · DAI intro · ARP Poisoning · DAI operations · DAI configuration · 'show ip arp inspection interfaces' · DAI rate limiting · DAI optional checks · ARP ACLs · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 51 Lab – Dynamic ARP Inspection (dinamikus ARP-ellenőrzés)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [ARP Review & Gratuitous ARP – ARP ismétlés](#1-arp-review--gratuitous-arp--arp-ismétlés)
2. [DAI Intro – Mi a DAI?](#2-dai-intro--mi-a-dai)
3. [ARP Poisoning – ARP mérgezés](#3-arp-poisoning--arp-mérgezés)
4. [DAI Operations – Működés](#4-dai-operations--működés)
5. [DAI Configuration – Beállítás](#5-dai-configuration--beállítás)
6. [DAI Rate Limiting – Sebességkorlát](#6-dai-rate-limiting--sebességkorlát)
7. [DAI Optional Checks – Opcionális ellenőrzések](#7-dai-optional-checks--opcionális-ellenőrzések)
8. [ARP ACLs – Statikus címek engedélyezése](#8-arp-acls--statikus-címek-engedélyezése)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – L2 védelem együtt](#10-network-engineer-szempont--l2-védelem-együtt)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. ARP Review & Gratuitous ARP – ARP ismétlés

- **ARP Request:** broadcast – „Kié a 10.0.0.1? Mondd meg a MAC-ed!”
- **ARP Reply:** unicast – „Az enyém, ez a MAC-em.”
- **Gratuitous ARP (GARP):** egy eszköz **kérés nélkül** küld ARP Replyt (broadcast, cél MAC ffff.ffff.ffff), hogy mindenki frissítse az ARP tábláját.
  - Használat: IP/MAC változás jelzése, **FHRP** átállás (Day 29), duplikált cím ellenőrzése.

---

## 2. DAI Intro – Mi a DAI?

- A **Dynamic ARP Inspection** egy switch-funkció, amely az **untrusted** portokon érkező **ARP üzeneteket** szűri.
- Csak ARP-ra vonatkozik.
- Alapból minden port **untrusted**; a switchek/routerek felé vezető portokat **trust**-ra állítjuk.
- A **DHCP Snooping binding táblát** használja az ellenőrzéshez.

---

## 3. ARP Poisoning – ARP mérgezés

- A támadó **hamis Gratuitous ARP**-okat küld: „A 10.0.0.1 (gateway) MAC-címe az enyém.”
- Az áldozatok ARP táblájába a támadó MAC-je kerül a gateway IP-hez → a forgalom a támadón megy át → **MITM**.

```mermaid
sequenceDiagram
    participant A as Támadó (MAC AAAA)
    participant PC as PC1
    participant R as R1 gateway 10.0.0.1
    A->>PC: GARP: 10.0.0.1 = AAAA
    Note over PC: ARP tábla: 10.0.0.1 → AAAA (mérgezett)
    PC->>A: Internet felé menő forgalom
    A->>R: Továbbítja (lehallgatva)
```

---

## 4. DAI Operations – Működés

Untrusted porton érkező ARP üzenet esetén a switch ellenőrzi:
- a **sender IP** és **sender MAC** egyezik-e egy bejegyzéssel a **DHCP Snooping binding táblában** (és az interfész/VLAN is).
- Ha nem egyezik (és ARP ACL sem engedi) → **eldobja**.

> Ezért a DAI-hoz szinte mindig **DHCP Snooping** is kell. Statikus IP-s eszközökhöz → **ARP ACL**.

---

## 5. DAI Configuration – Beállítás

```text
SW1(config)# ip arp inspection vlan 1             ! VLAN-onként (nincs külön globális parancs)
SW1(config)# interface range g0/0 - 1
SW1(config-if-range)# ip arp inspection trust     ! más switch/router felé
```

```text
SW1# show ip arp inspection interfaces
 Interface        Trust State     Rate (pps)    Burst Interval
 ---------------  -----------     ----------    --------------
 Gi0/0            Trusted               None    N/A
 Gi0/1            Trusted               None    N/A
 Gi0/2            Untrusted               15    1
 Gi0/3            Untrusted               15    1

SW1# show ip arp inspection [vlan 1]              ! statisztika (forwarded, dropped)
```

---

## 6. DAI Rate Limiting – Sebességkorlát

A DAI-nak a CPU-n kell ellenőriznie az ARP-okat → DoS ellen **rate limit**.

- **Alapból be van kapcsolva** az untrusted portokon: **15 pps** (packet/s), burst interval 1 s.
- Trusted portokon alapból nincs korlát.

```text
SW1(config-if)# ip arp inspection limit rate 25 burst interval 2     ! 25 ARP / 2 mp
SW1(config-if)# ip arp inspection limit rate none
```

- Túllépés → **err-disabled** (`arp-inspection` ok) → `errdisable recovery cause arp-inspection`.

---

## 7. DAI Optional Checks – Opcionális ellenőrzések

```text
SW1(config)# ip arp inspection validate dst-mac ip src-mac
```

| Ellenőrzés | Mit vizsgál |
|---|---|
| **dst-mac** | Ethernet cél MAC = ARP **target MAC** (ARP Reply-ban) |
| **ip** | Érvénytelen IP-k (0.0.0.0, 255.255.255.255, multicast) a sender/target IP-ben |
| **src-mac** | Ethernet forrás MAC = ARP **sender MAC** |

> ⚠️ Ha több ellenőrzést szeretnél, **egy sorban** add meg – egy új `validate` parancs **felülírja** az előzőt.

---

## 8. ARP ACLs – Statikus címek engedélyezése

Statikus IP-vel rendelkező eszközök (pl. szerver, nyomtató) nincsenek a DHCP Snooping táblában → az ARP-jukat eldobná a DAI. Megoldás: **ARP ACL**.

```text
SW1(config)# arp access-list ARP-ACL-1
SW1(config-arp-nacl)# permit ip host 192.168.1.100 mac host 0c29.2f1e.7700
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter ARP-ACL-1 vlan 1
```

> Az ARP ACL-t a switch **a binding tábla előtt** vizsgálja.

**Parancsösszefoglaló:**

| Parancs | Feladat |
|---|---|
| `ip arp inspection vlan X` | DAI bekapcsolása VLAN-on |
| `ip arp inspection trust` | Trusted port |
| `ip arp inspection limit rate N [burst interval S]` | Rate limit (alap 15 pps untrusted) |
| `ip arp inspection validate dst-mac ip src-mac` | Opcionális ellenőrzések (egy sorban!) |
| `arp access-list` + `ip arp inspection filter … vlan X` | ARP ACL |
| `show ip arp inspection [interfaces]` | Ellenőrzés |

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik táblát használja a DAI az ARP üzenetek ellenőrzéséhez?

<details><summary>Megoldás</summary>

A **DHCP Snooping binding táblát** (és az ARP ACL-eket).

</details>

### Quiz 2

Mennyi az alapértelmezett DAI rate limit untrusted portokon?

<details><summary>Megoldás</summary>

**15 pps** (1 s burst interval).

</details>

### Quiz 3

Kiadtad: `ip arp inspection validate ip`, majd `ip arp inspection validate src-mac`. Melyik ellenőrzés aktív?

<details><summary>Megoldás</summary>

Csak a **src-mac** – a második parancs felülírta az elsőt. Egy sorban kell: `validate ip src-mac`.

</details>

### Quiz 4

Egy statikus IP-s nyomtató nem érhető el a DAI bekapcsolása után. Miért, és mi a megoldás?

<details><summary>Megoldás</summary>

Nincs a DHCP Snooping binding táblában, ezért az ARP-ját a DAI eldobja. Megoldás: **ARP ACL** + `ip arp inspection filter`.

</details>

### Quiz 5

Melyik támadást előzi meg a DAI?

<details><summary>Megoldás</summary>

Az **ARP poisoning (ARP spoofing)** alapú MITM támadást.

</details>

---

## 10. Network Engineer szempont – L2 védelem együtt

- Tipikus access switch biztonsági csomag: **Port Security** + **DHCP Snooping** + **DAI** + **BPDU Guard** + (IP Source Guard).
- Bevezetés előtt a statikus címes eszközöket listázd (ARP ACL kell nekik), és az uplinkeket állítsd trust-ra – különben kiesések lesznek.
- A `show ip arp inspection statistics` drop számlálói jelzik a gyanús ARP forgalmat.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| GARP | Kérés nélküli ARP Reply (broadcast) |
| ARP poisoning | Hamis GARP → MITM |
| DAI | ARP szűrés untrusted portokon, DHCP Snooping tábla alapján |
| Konfig | `ip arp inspection vlan X`, `ip arp inspection trust` |
| Rate limit | Alap **15 pps** untrusted; túllépés → err-disabled |
| Validate | dst-mac, ip, src-mac – **egy sorban** |
| ARP ACL | Statikus címekhez; `ip arp inspection filter` |

### Legfontosabb megjegyzendő ismeretek

- A DAI a **DHCP Snooping binding táblára** épül.
- Untrusted portokon **alapból rate limit** van (15 pps).
- Statikus címekhez **ARP ACL** kell.

> **Kapcsolódó későbbi tananyag:** Day 52 – LAN Architectures · Day 48 – Security Fundamentals · Day 12 – Life of a Packet (ARP).

> 🧪 **Gyakorold:** [Day 51 Lab – Dynamic ARP Inspection (dinamikus ARP-ellenőrzés)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Milyen üzeneteket vizsgál a DAI?
- A) DHCP
- B) ARP
- C) ICMP
- D) STP BPDU

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Mi történik, ha egy untrusted porton túllépik a DAI rate limitet?
- A) A felesleges ARP-okat eldobja, a port működik
- B) A port err-disabled lesz
- C) A port trusted lesz
- D) Semmi

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik parancs engedélyezi a DAI-t a VLAN 10-ben?
- A) `ip arp inspection`
- B) `ip arp inspection vlan 10`
- C) `arp inspection enable vlan 10`
- D) `ip dai vlan 10`

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Mi a Gratuitous ARP?
- A) ARP Request a gateway felé
- B) Kérés nélkül küldött ARP Reply
- C) ARP Reply unicast címzéssel
- D) Inverse ARP

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik opcionális DAI ellenőrzés hasonlítja össze az Ethernet forrás MAC-et az ARP sender MAC-kel?
- A) dst-mac
- B) ip
- C) src-mac
- D) sender-mac

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

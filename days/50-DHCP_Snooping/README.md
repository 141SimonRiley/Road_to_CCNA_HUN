# Day 50 – DHCP Snooping

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 50 |
| **Témakör** | Security Fundamentals – DHCP Snooping |
| **Forrás** | [Day 50 – DHCP Snooping](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a DHCP alapú támadásokat (starvation, poisoning), a DHCP Snooping működését (trusted/untrusted portok, binding tábla, ellenőrzések), beállítani a DHCP Snoopingot rate-limitinggel, és megérteni a DHCP Option 82 szerepét. |

> **Videó fejezetei:** Introduction · Things we'll cover · DHCP Snooping intro · DHCP Starvation attack · DHCP Poisoning attack · DHCP messages · DHCP Snooping operations · DHCP Snooping configuration · DHCP Snooping rate-limiting · DHCP Option 82 (Information Option) · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 50 Lab – DHCP Snooping](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [DHCP Snooping Intro – Mi a DHCP Snooping?](#1-dhcp-snooping-intro--mi-a-dhcp-snooping)
2. [DHCP Starvation Attack – A pool kiéheztetése](#2-dhcp-starvation-attack--a-pool-kiéheztetése)
3. [DHCP Poisoning Attack – Kalóz DHCP szerver](#3-dhcp-poisoning-attack--kalóz-dhcp-szerver)
4. [DHCP Messages – Szerver- és kliensüzenetek](#4-dhcp-messages--szerver--és-kliensüzenetek)
5. [DHCP Snooping Operations – Működés](#5-dhcp-snooping-operations--működés)
6. [DHCP Snooping Configuration – Beállítás](#6-dhcp-snooping-configuration--beállítás)
7. [DHCP Snooping Rate-Limiting – Sebességkorlát](#7-dhcp-snooping-rate-limiting--sebességkorlát)
8. [DHCP Option 82 – Information Option](#8-dhcp-option-82--information-option)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Snooping bevezetése](#10-network-engineer-szempont--snooping-bevezetése)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. DHCP Snooping Intro – Mi a DHCP Snooping?

- A **DHCP Snooping** egy **switch** biztonsági funkció, amely a **DHCP üzeneteket** szűri az **untrusted** portokon.
- Csak DHCP üzenetekre vonatkozik, más forgalomra nem.
- A portok **trusted** (megbízható – a DHCP szerver / uplink felé) vagy **untrusted** (minden más – alapértelmezés) típusúak.

```mermaid
flowchart TB
    SRV["DHCP szerver"] --- R1["R1"]
    R1 -- "G0/0 – TRUSTED" --- SW1["SW1"]
    SW1 -- "untrusted" --- PC1["PC1"]
    SW1 -- "untrusted" --- PC2["PC2"]
    SW1 -- "untrusted" --- ATT["Támadó<br/>(kalóz DHCP)"]
```

---

## 2. DHCP Starvation Attack – A pool kiéheztetése

- A támadó **hamis MAC-címekkel** rengeteg DHCP **Discover**-t küld → a szerver felajánlja/kiosztja az összes címét → a **pool kimerül**, valódi kliensek nem kapnak címet (**DoS**).
- A Snooping a **chaddr** (client hardware address) és a forrás MAC egyezését ellenőrzi; a **rate-limit** és a **Port Security** is segít.

---

## 3. DHCP Poisoning Attack – Kalóz DHCP szerver

- A támadó **saját (rogue) DHCP szervert** indít, és gyorsabban válaszol, mint a valódi.
- A kliens a támadótól kap címet, és **default gateway**-ként (vagy DNS-ként) a **támadó** címét → minden forgalom rajta megy át → **MITM**.
- Gyakran a starvation után indítják: a valódi szerver már nem tud címet adni.

---

## 4. DHCP Messages – Szerver- és kliensüzenetek

| Típus | Üzenetek |
|---|---|
| **Szerver** által küldött | **OFFER**, **ACK**, NAK |
| **Kliens** által küldött | **DISCOVER**, **REQUEST**, RELEASE, DECLINE |

> Az untrusted porton **szerverüzenet nem jöhet** → ha mégis jön, a switch eldobja.

---

## 5. DHCP Snooping Operations – Működés

Untrusted porton érkező DHCP üzenetek ellenőrzése:

1. **Szerverüzenet** (OFFER, ACK, NAK) → **eldobja**.
2. **Kliensüzenet:**
   - DISCOVER/REQUEST: ellenőrzi, hogy a frame **forrás MAC** és a DHCP **chaddr** egyezik-e; ha nem → drop.
   - RELEASE/DECLINE: ellenőrzi, hogy a csomag forrás IP-je és a fogadó interfész egyezik-e a **DHCP Snooping binding táblával**; ha nem → drop.
3. Ha egy kliens sikeresen kap címet, a switch bejegyzést tesz a **binding táblába** (MAC, IP, lease, VLAN, interfész).

```text
SW1# show ip dhcp snooping binding
MacAddress          IpAddress     Lease(sec)  Type           VLAN  Interface
------------------  ------------  ----------  -------------  ----  ---------------
0C:29:2F:18:79:00   10.100.0.10   86294       dhcp-snooping  1     GigabitEthernet0/2
```

> Ezt a binding táblát használja a **DAI** (Day 51) és az IP Source Guard is.

---

## 6. DHCP Snooping Configuration – Beállítás

```text
SW1(config)# ip dhcp snooping                     ! globálisan be
SW1(config)# ip dhcp snooping vlan 1              ! VLAN-onként is engedélyezni kell!
SW1(config)# no ip dhcp snooping information option   ! Option 82 beszúrás kikapcsolása (lásd lent)
SW1(config)# interface g0/0
SW1(config-if)# ip dhcp snooping trust            ! a szerver/uplink felé
```

> Minden port alapból **untrusted** – a DHCP szerver felé vezető portot (és a switchek közti uplinkeket) **trust**-ra kell állítani, különben az OFFER/ACK sem jut el a kliensekhez!

---

## 7. DHCP Snooping Rate-Limiting – Sebességkorlát

```text
SW1(config-if)# ip dhcp snooping limit rate 1     ! max. 1 DHCP üzenet / mp
```

- Ha túllépik → a port **err-disabled** lesz (`dhcp-rate-limit` ok).
- Automatikus helyreállítás: `errdisable recovery cause dhcp-rate-limit`.

---

## 8. DHCP Option 82 – Information Option

- Az **Option 82** (Relay Agent Information) a DHCP üzenetbe szúrt információ arról, **melyik switch, melyik porton** kapta a kérést – a szerver ez alapján dönthet (pl. melyik pool).
- A DHCP Snooping alapból **beszúrja** az Option 82-t az untrusted porton érkező kliensüzenetekbe.
- Ha a switch **nem relay agent**, de beszúrja (giaddr = 0.0.0.0), a router/szerver **eldobhatja** az üzenetet → ilyenkor: `no ip dhcp snooping information option`.

```text
! Alternatíva: a relay agenten (router) elfogadjuk
R1(config-if)# ip dhcp relay information trusted
```

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi történik, ha egy untrusted porton DHCP OFFER érkezik?

<details><summary>Megoldás</summary>

A switch **eldobja** (szerverüzenet untrusted porton).

</details>

### Quiz 2

Bekapcsoltad a DHCP Snoopingot (`ip dhcp snooping` + vlan), de a kliensek nem kapnak címet. Mi lehet a leggyakoribb ok?

<details><summary>Megoldás</summary>

A szerver felé vezető port **nincs trust**-ra állítva, vagy a switch Option 82-t szúr be, amit a szerver/router eldob.

</details>

### Quiz 3

Melyik támadás célja a DHCP pool kimerítése?

<details><summary>Megoldás</summary>

**DHCP starvation**.

</details>

### Quiz 4

Mit ellenőriz a switch egy untrusted porton érkező DHCP DISCOVER esetén?

<details><summary>Megoldás</summary>

Hogy a frame **forrás MAC-címe** és a DHCP **chaddr** mező egyezik-e.

</details>

### Quiz 5

Mi történik, ha egy porton túllépik az `ip dhcp snooping limit rate` értékét?

<details><summary>Megoldás</summary>

A port **err-disabled** lesz.

</details>

---

## 10. Network Engineer szempont – Snooping bevezetése

- Bevezetés előtt térképezd fel az **összes** uplinket és DHCP szerver felé vezető portot – egy kifelejtett trust port egy egész épületet hagyhat cím nélkül.
- A binding tábla az újraindításkor elveszik – nagy hálózatban **adatbázis-ügynökkel** (`ip dhcp snooping database`) menthető.
- DHCP Snooping + DAI + IP Source Guard együtt ad erős L2 védelmet.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| DHCP Snooping | DHCP üzenetek szűrése untrusted portokon |
| Trusted / untrusted | Alap: minden untrusted; szerver/uplink felé `ip dhcp snooping trust` |
| Starvation | Hamis MAC-ekkel a pool kimerítése (DoS) |
| Poisoning | Kalóz DHCP szerver → MITM |
| Szerverüzenetek | OFFER, ACK, NAK → untrusted porton drop |
| Ellenőrzések | Src MAC = chaddr; RELEASE/DECLINE a binding tábla alapján |
| Binding tábla | MAC, IP, lease, VLAN, interfész – DAI is használja |
| Konfig | `ip dhcp snooping`, `ip dhcp snooping vlan X`, `trust`, `limit rate N` |
| Option 82 | Alapból beszúrja; `no ip dhcp snooping information option` |

### Legfontosabb megjegyzendő ismeretek

- Az untrusted porton a **szerverüzenetek** tiltottak.
- A snoopingot **globálisan és VLAN-onként** is engedélyezni kell.
- Rate-limit túllépése → **err-disabled**.

> **Kapcsolódó későbbi tananyag:** Day 51 – Dynamic ARP Inspection · Day 39 – DHCP · Day 49 – Port Security.

> 🧪 **Gyakorold:** [Day 50 Lab – DHCP Snooping](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik üzenetet dobja el a switch, ha untrusted porton érkezik?
- A) DHCP Discover
- B) DHCP Request
- C) DHCP Offer
- D) DHCP Release (érvényes binding esetén)

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Mi a portok alapértelmezett állapota DHCP Snooping bekapcsolása után?
- A) Trusted
- B) Untrusted
- C) Disabled
- D) Monitor

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik támadásban ad a támadó hamis default gateway-t a klienseknek?
- A) DHCP starvation
- B) DHCP poisoning (rogue DHCP)
- C) MAC flooding
- D) SYN flood

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik parancs szükséges a globális `ip dhcp snooping` mellett a működéshez?
- A) `ip dhcp snooping vlan <vlan>`
- B) `ip dhcp snooping enable`
- C) `ip dhcp snooping all`
- D) `ip dhcp snooping database`

<details><summary>Megoldás</summary>

**A)**

</details>

**5.** Melyik információt **nem** tartalmazza a DHCP Snooping binding tábla?
- A) MAC-cím
- B) IP-cím
- C) Default gateway
- D) Interfész

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 34 – Standard ACLs (Standard hozzáférési listák)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 34 |
| **Témakör** | Security Fundamentals – Access Control Lists (standard) |
| **Forrás** | [Day 34 – Standard ACLs](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, mire valók az ACL-ek és hogyan dolgozza fel őket a router (fentről lefelé, első egyezés, implicit deny), ismerni az ACL-típusokat, valamint standard numbered és standard named ACL-eket beállítani és a megfelelő interfészre, irányba alkalmazni. |

> **Videó fejezetei:** Introduction · Things we'll cover · What are ACLs? · How ACLs work · Implicit 'deny' · ACL Types · Standard Numbered ACLs · Standard Named ACLs · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 34 Lab – Standard ACLs (standard hozzáférési listák)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [What are ACLs? – Mik az ACL-ek?](#1-what-are-acls--mik-az-acl-ek)
2. [How ACLs Work – Hogyan működnek?](#2-how-acls-work--hogyan-működnek)
3. [Implicit Deny – A rejtett tiltás](#3-implicit-deny--a-rejtett-tiltás)
4. [ACL Types – ACL-típusok](#4-acl-types--acl-típusok)
5. [Standard Numbered ACLs – Számozott standard ACL](#5-standard-numbered-acls--számozott-standard-acl)
6. [Standard Named ACLs – Nevesített standard ACL](#6-standard-named-acls--nevesített-standard-acl)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – ACL-ek a gyakorlatban](#8-network-engineer-szempont--acl-ek-a-gyakorlatban)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. What are ACLs? – Mik az ACL-ek?

Az **ACL** (Access Control List) egy **szabálylista**, amellyel a router **szűri** a forgalmat (engedi vagy eldobja a csomagokat) a fejlécük alapján: forrás/cél IP, protokoll, port stb.

| Felhasználás | Példa |
|---|---|
| **Forgalomszűrés** (ez a CCNA fő témája) | A Sales hálózat ne érje el a szervert |
| Forgalom **kiválasztása** más funkcióhoz | NAT (Day 44), QoS, route-map |

```mermaid
flowchart LR
    A["192.168.1.0/24<br/>(Admin)"] --- R1
    S["192.168.2.0/24<br/>(Sales)"] --- R1
    R1["R1"] --- R2["R2"]
    R2 --- SRV["SRV1<br/>10.0.0.10"]
    S -. "❌ ACL tiltja" .-> SRV
    A -. "✅ engedélyezett" .-> SRV
```

---

## 2. How ACLs Work – Hogyan működnek?

- Az ACL-t a router interfészére **alkalmazzuk**, **irány** szerint:
  - **inbound** (`in`) – a beérkező csomagokat vizsgálja, **routing döntés előtt**,
  - **outbound** (`out`) – a kimenő csomagokat, **routing döntés után**.
- Interfészenként, irányonként **legfeljebb 1** ACL (protokollonként: 1 IPv4 + 1 IPv6).
- Egy ACL **ACE**-kből (Access Control Entry) áll – ezek a sorok.
- A router **fentről lefelé** vizsgálja az ACE-ket, és az **első egyezésnél** végrehajtja a műveletet (permit/deny), a többit **nem nézi**.

```text
  access-list 1 deny   192.168.1.1          ← 1. ACE
  access-list 1 permit 192.168.1.0 0.0.0.255 ← 2. ACE
  access-list 1 deny   any                   ← 3. ACE

  Csomag forrása 192.168.1.1 → az 1. sor egyezik → DENY (a 2. sort meg sem nézi)
  Csomag forrása 192.168.1.5 → a 2. sor egyezik  → PERMIT
```

> **A sorrend számít!** A specifikusabb sorokat **előre** kell tenni.

---

## 3. Implicit Deny – A rejtett tiltás

Minden ACL végén van egy **láthatatlan** `deny any` sor: ami egyik ACE-re sem illeszkedik, azt a router **eldobja**.

```text
  access-list 1 deny 192.168.2.0 0.0.0.255
  (implicit) deny any       ← EZ IS TILT MINDENT MÁST!
```

> ⚠️ **Gyakori hiba:** csak `deny` sorokat írni – ilyenkor az ACL **mindent** tilt. Ha a többi forgalmat engedni akarod, kell egy **`permit any`** a végére.

---

## 4. ACL Types – ACL-típusok

| Típus | Mire illeszt | Számtartomány |
|---|---|---|
| **Standard** | **Csak forrás IP** | **1–99**, **1300–1999** |
| **Extended** | Protokoll, forrás/cél IP, forrás/cél port… | **100–199**, **2000–2699** |

Mindkettő lehet **numbered** (számozott) vagy **named** (nevesített).

> **Elhelyezési szabály:**
> - **Standard ACL → a célhoz minél közelebb** (mert csak forrást néz; ha a forrásnál lenne, a forrás minden más célt sem érne el).
> - **Extended ACL → a forráshoz minél közelebb** (pontosan célzott, így a nem kívánt forgalom feleslegesen nem utazik a hálózaton).

---

## 5. Standard Numbered ACLs – Számozott standard ACL

```text
R(config)# access-list <1-99|1300-1999> {permit|deny} <forrás> [wildcard]
```

| Forrás megadása | Jelentés |
|---|---|
| `192.168.1.1` vagy `host 192.168.1.1` vagy `192.168.1.1 0.0.0.0` | Egyetlen hoszt (/32) |
| `192.168.1.0 0.0.0.255` | Egy hálózat (wildcard = inverz maszk) |
| `any` vagy `0.0.0.0 255.255.255.255` | Bármi |

**Példa:** R2-n tiltsuk a Sales hálózatot (192.168.2.0/24) a szerverhálózat felé, minden más mehet.

```text
R2(config)# access-list 1 remark ## SALES tiltasa a szerver fele ##
R2(config)# access-list 1 deny 192.168.2.0 0.0.0.255
R2(config)# access-list 1 permit any
R2(config)# interface g0/1                 ! a szerver felőli interfész (közel a célhoz)
R2(config-if)# ip access-group 1 out
```

```text
R2# show access-lists
Standard IP access list 1
    10 deny   192.168.2.0, wildcard bits 0.0.0.255 (12 matches)
    20 permit any (35 matches)
R2# show ip interface g0/1 | include access list
  Outgoing access list is 1
  Inbound  access list is not set
```

> A `remark` megjegyzés – nem hat a forgalomra, de segít, hogy fél év múlva is tudd, mit csinál.
> Az IOS automatikusan **sorszámot** ad (10, 20, 30…) – Day 35-ben ennek hasznát vesszük.

---

## 6. Standard Named ACLs – Nevesített standard ACL

```text
R2(config)# ip access-list standard BLOCK_SALES
R2(config-std-nacl)# remark ## SALES tiltasa ##
R2(config-std-nacl)# deny 192.168.2.0 0.0.0.255
R2(config-std-nacl)# permit any
R2(config-std-nacl)# exit
R2(config)# interface g0/1
R2(config-if)# ip access-group BLOCK_SALES out
```

| | Numbered | Named |
|---|---|---|
| Beállítás | Globális `access-list` parancsok | `ip access-list standard <név>` alparancsokkal |
| Azonosító | Szám | **Beszédes név** |
| Egyes sorok törlése | Hagyományosan csak az egész lista (`no access-list 1`) | ✅ `no <sorszám>` vagy `no deny …` |
| Sor beszúrása | Csak a végére | ✅ Sorszámmal bárhová (pl. `15 deny …`) |

> ⚠️ Numbered ACL-nél `no access-list 1 deny 192.168.2.0 0.0.0.255` → **a teljes ACL 1 törlődik**! (Day 35-ben megnézzük, hogyan kerülhető ez el.)

> **Megjegyzés:** a router a `/32` hoszt-bejegyzéseket a listán belül néha **átrendezi** (előre veszi) – ez a működést nem befolyásolja, mert csak egymást nem fedő sorokat rendez át.

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Milyen sorrendben vizsgálja a router az ACE-ket, és mi történik az első egyezésnél?

<details><summary>Megoldás</summary>

**Fentről lefelé**; az **első egyezés** műveletét végrehajtja, a többi sort nem nézi.

</details>

### Quiz 2

Az ACL csak ennyi: `access-list 5 deny host 10.1.1.1`. Mi történik a 10.1.1.2-ről érkező forgalommal?

<details><summary>Megoldás</summary>

**Eldobja** – az **implicit deny** miatt (nincs `permit any`).

</details>

### Quiz 3

Melyik sor fog egyezni a 172.16.5.9 forrásra?
```text
10 permit 172.16.0.0 0.0.255.255
20 deny 172.16.5.0 0.0.0.255
```

<details><summary>Megoldás</summary>

A **10-es** (permit) – az első egyezés nyer, a 20-as sor sosem érvényesül (rossz sorrend!).

</details>

### Quiz 4

Hova érdemes elhelyezni egy standard ACL-t: a forráshoz vagy a célhoz közel? Miért?

<details><summary>Megoldás</summary>

**A célhoz közel** – mert csak a forrást vizsgálja; a forrásnál a forrás **minden** más célt is elveszítene.

</details>

### Quiz 5

Írj nevesített standard ACL-t `PROTECT`, amely tiltja a 10.0.0.0/8-ot, de engedi a 10.1.1.1 hosztot és mindenki mást!

<details><summary>Megoldás</summary>

```text
ip access-list standard PROTECT
 permit host 10.1.1.1
 deny 10.0.0.0 0.255.255.255
 permit any
```

A hoszt-sor kerüljön **előre**.

</details>

---

## 8. Network Engineer szempont – ACL-ek a gyakorlatban

- Új ACL-t **éles** interfészre alkalmazni kockázatos: egy hiányzó `permit any` mindent elvág. Távoli eléréskor (SSH) könnyen kizárod magad! Használj `reload in 10`-et biztonsági hálónak.
- A `show access-lists` **match számlálói** sokat segítenek: látod, melyik sor kap forgalmat (`clear access-list counters`).
- A standard ACL-t a **VTY vonalakra** is lehet alkalmazni (`access-class 1 in` a `line vty 0 15` alatt) – így korlátozod, honnan lehet SSH-zni a routerre (Day 42).
- Mindig írj `remark`-ot és beszédes neveket (named ACL) – a kollégák (és a jövőbeli éned) hálásak lesznek.

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| ACL | Szabálylista csomagszűréshez (és forgalom kiválasztásához) |
| ACE | Egy sor az ACL-ben |
| Feldolgozás | **Fentről lefelé, első egyezés** |
| Implicit deny | Rejtett `deny any` a végén |
| Alkalmazás | `ip access-group <szám/név> in/out`; interfészenként, irányonként 1 |
| Standard | **Csak forrás IP**; 1–99, 1300–1999; **célhoz közel** |
| Extended | Több mező; 100–199, 2000–2699; **forráshoz közel** |
| Numbered | `access-list 1 permit …` |
| Named | `ip access-list standard NÉV` |
| Ellenőrzés | `show access-lists`, `show ip interface` |

### Legfontosabb megjegyzendő ismeretek

- **Sorrend számít**, az **első egyezés** dönt, a végén **implicit deny**.
- **Standard ACL a célhoz közel**, extended a forráshoz közel.
- In = routing **előtt**, out = routing **után**.

> **Kapcsolódó későbbi tananyag:** Day 35 – Extended ACLs · Day 42 – SSH (VTY ACL) · Day 44–45 – NAT (ACL a forgalom kiválasztására) · Day 48 – Security Fundamentals.

> 🧪 **Gyakorold:** [Day 34 Lab – Standard ACLs (standard hozzáférési listák)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mely számtartományok jelölnek **standard** IPv4 ACL-t?
- A) 1–99 és 1300–1999
- B) 100–199 és 2000–2699
- C) 1–199
- D) 1–99 és 100–199

<details><summary>Megoldás</summary>

**A)**

</details>

**2.** Mi történik azzal a csomaggal, amely az ACL egyik ACE-jére sem illeszkedik?
- A) Továbbítódik
- B) Eldobódik (implicit deny)
- C) A következő ACL-lel vizsgálja a router
- D) Visszaküldi a forrásnak

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik paranccsal alkalmazzuk az ACL 10-et egy interfész kimenő forgalmára?
- A) `access-class 10 out`
- B) `ip access-list 10 out`
- C) `ip access-group 10 out`
- D) `access-group 10 outbound`

<details><summary>Megoldás</summary>

**C) `ip access-group 10 out`.**

</details>

**4.** Mire illeszt a standard ACL?
- A) Forrás és cél IP-címre
- B) Csak a forrás IP-címre
- C) Csak a cél IP-címre
- D) Forrás IP-re és portra

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Egy interfészen hány IPv4 ACL alkalmazható egyszerre?
- A) Korlátlan
- B) 1, irányonként (1 in + 1 out)
- C) 2 in és 2 out
- D) Csak 1 összesen

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

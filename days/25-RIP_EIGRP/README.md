# Day 25 – RIP & EIGRP (RIP és EIGRP)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 25 |
| **Témakör** | IP Connectivity – Dynamic Routing (RIP, EIGRP) |
| **Forrás** | [Day 25 – RIP & EIGRP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megismerni a RIP (v1, v2) működését és konfigurálását (`network`, `passive-interface`, default route hirdetése, `show ip protocols`), az EIGRP jellemzőit és konfigurálását, a wildcard maszkokat, valamint az EIGRP router ID kiválasztását és a routing tábla EIGRP-bejegyzéseit. |

> **Videó fejezetei:** Introduction · Things we'll cover · RIP intro · RIPv1 and RIPv2 · RIP Configuration · 'network' command · 'passive-interface' command · Advertise default route via RIP · 'show ip protocols' (RIP) · EIGRP intro · EIGRP Configuration · Wildcard Masks · EIGRP Configuration (cont.) · 'show ip protocols' (EIGRP) · EIGRP Router ID · 'show ip route' (EIGRP) · Things we covered · Quiz 1–3

> 🧪 **Lab:** [Day 25 Lab – EIGRP Configuration](lab/LAB.md) (Packet Tracer, feladat megoldással)

> **Megjegyzés:** a RIP és az EIGRP **nem** szerepel kifejezetten a jelenlegi CCNA vizsgatémák között (az OSPF igen), de a működésük és a konfigurációjuk logikája (network parancs, wildcard maszk, passive-interface, router ID) az OSPF-nél is visszaköszön.

---

## Tartalom

1. [RIP intro – Mi a RIP?](#1-rip-intro--mi-a-rip)
2. [RIPv1 and RIPv2 – Verziók](#2-ripv1-and-ripv2--verziók)
3. [RIP Configuration – Konfiguráció](#3-rip-configuration--konfiguráció)
4. [The 'network' command – A network parancs](#4-the-network-command--a-network-parancs)
5. [passive-interface & default route – Passzív interfész és default route hirdetése](#5-passive-interface--default-route--passzív-interfész-és-default-route-hirdetése)
6. ['show ip protocols' (RIP)](#6-show-ip-protocols-rip)
7. [EIGRP intro – Mi az EIGRP?](#7-eigrp-intro--mi-az-eigrp)
8. [Wildcard Masks – Wildcard maszkok](#8-wildcard-masks--wildcard-maszkok)
9. [EIGRP Configuration – Konfiguráció](#9-eigrp-configuration--konfiguráció)
10. [EIGRP Router ID & 'show ip route' – Router ID és a routing tábla](#10-eigrp-router-id--show-ip-route--router-id-és-a-routing-tábla)
11. [Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)](#11-quiz-13--gyakorló-feladatok-a-videó-kvízei-alapján)
12. [Network Engineer szempont – RIP és EIGRP ma](#12-network-engineer-szempont--rip-és-eigrp-ma)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. RIP intro – Mi a RIP?

| Jellemző | Részlet |
|---|---|
| Teljes név | **Routing Information Protocol** |
| Típus | **Distance vector** IGP, **ipari szabvány** |
| Metrika | **Hop count**; max. **15**, a **16 = elérhetetlen** → csak kis hálózatokra |
| Verziók | **RIPv1**, **RIPv2** (IPv4), **RIPng** (IPv6) |
| Üzenetek | **Request** (kérés a szomszédoktól), **Response** (útvonalak hirdetése) |
| Frissítés | **30 mp-enként** elküldi a teljes routing táblát (periodikus update) |
| AD | **120** |

---

## 2. RIPv1 and RIPv2 – Verziók

| | RIPv1 | RIPv2 |
|---|---|---|
| Címzés | **Classful** – nem küld maszkot | **Classless** – küld maszkot |
| VLSM / CIDR | ❌ | ✅ |
| Hirdetések címe | **Broadcast** 255.255.255.255 | **Multicast 224.0.0.9** |
| Hitelesítés | ❌ | ✅ |

> A RIPv1 a 10.1.1.0/24-et „10.0.0.0/8”-ként érti (classful) – ezért mindig **RIPv2**-t használj.

---

## 3. RIP Configuration – Konfiguráció

```mermaid
flowchart LR
    R4["R4<br/>internet felé<br/>(default route)"] --- R1["R1"]
    R1 --- R2["R2"]
    R1 --- R3["R3"]
    R1 --- LAN["172.16.1.0/28<br/>(nincs router – passzív)"]
```

```text
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.0.0
R1(config-router)# network 172.16.0.0
R1(config-router)# passive-interface g2/0
R1(config-router)# default-information originate
```

| Parancs | Mit csinál? |
|---|---|
| `router rip` | RIP konfigurációs mód |
| `version 2` | RIPv2 |
| `no auto-summary` | Kikapcsolja a classful határokon történő automatikus összevonást (régebbi IOS-eken alapból be van kapcsolva) |
| `network <classful hálózat>` | Lásd a 4. fejezetet |
| `passive-interface <if>` | Nem küld RIP-üzenetet az interfészen, de a hálózatát hirdeti |
| `default-information originate` | A saját default route-ját hirdeti a többieknek |

---

## 4. The 'network' command – A network parancs

A `network` parancs **nem** azt mondja meg, hogy melyik hálózatot hirdesse a router! Helyette:

1. Megkeresi azokat az **interfészeket**, amelyek IP-címe a megadott tartományba esik.
2. Ezeken az interfészeken **bekapcsolja** a RIP-et (küld/fogad RIP-üzeneteket).
3. Az így aktivált interfészek **hálózati előtagját** (a tényleges alhálózatot, pl. 10.0.12.0/30) **hirdeti**.

> RIP-ben a `network` parancs **classful**: ha `network 10.0.12.0`-t írsz, a router automatikusan `network 10.0.0.0`-ra alakítja (A osztály). A `network 172.16.0.0` a teljes B osztályú tartományt fedi.

```text
  R1 interfészek:
  G0/0 10.0.12.1/30   → network 10.0.0.0 alá esik → RIP aktív, hirdeti: 10.0.12.0/30
  G1/0 10.0.13.1/30   → network 10.0.0.0 alá esik → RIP aktív, hirdeti: 10.0.13.0/30
  G2/0 172.16.1.14/28 → network 172.16.0.0 alá esik → RIP aktív (passzív), hirdeti: 172.16.1.0/28
  G3/0 203.0.113.1/30 → nincs network parancs → RIP nem aktív, nem hirdeti
```

---

## 5. passive-interface & default route – Passzív interfész és default route hirdetése

### passive-interface

A **172.16.1.0/28** LAN-on nincs másik router → felesleges oda RIP-üzeneteket küldeni (és biztonsági kockázat is). A `passive-interface g2/0`:

- **leállítja** a RIP-üzenetek küldését azon az interfészen,
- de a router **továbbra is hirdeti** az interfész hálózatát a többi szomszédnak.

> Jó gyakorlat: minden olyan interfész legyen passzív, amely mögött nincs routing protokollt beszélő szomszéd. (Az OSPF-nél és EIGRP-nél ugyanez.)

### Default route hirdetése

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# router rip
R1(config-router)# default-information originate
```

A többi routeren megjelenik: `R* 0.0.0.0/0 [120/1] via ...`

---

## 6. 'show ip protocols' (RIP)

```text
R1# show ip protocols
Routing Protocol is "rip"
  Outgoing update filter list for all interfaces is not set
  Incoming update filter list for all interfaces is not set
  Sending updates every 30 seconds, next due in 12 seconds
  Invalid after 180 seconds, hold down 180, flushed after 240
  Redistributing: rip
  Default version control: send version 2, receive version 2
    Interface             Send  Recv  Triggered RIP  Key-chain
    GigabitEthernet0/0    2     2
    GigabitEthernet1/0    2     2
  Automatic network summarization is not in effect
  Maximum path: 4
  Routing for Networks:
    10.0.0.0
    172.16.0.0
  Passive Interface(s):
    GigabitEthernet2/0
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.0.12.2            120      00:00:08
    10.0.13.3            120      00:00:05
  Distance: (default is 120)
```

| Sor | Jelentés |
|---|---|
| Update / Invalid / Hold down / Flushed | **30 / 180 / 180 / 240** mp – RIP időzítők |
| Maximum path: 4 | Max. 4 ECMP útvonal (`maximum-paths <n>`-nel módosítható) |
| Routing for Networks | A `network` parancsok |
| Routing Information Sources | A szomszédok, AD 120 |
| Distance | AD (`distance <n>`-nel módosítható) |

---

## 7. EIGRP intro – Mi az EIGRP?

| Jellemző | Részlet |
|---|---|
| Teljes név | **Enhanced Interior Gateway Routing Protocol** |
| Eredet | **Cisco-saját** volt; 2013 óta részben publikálták (RFC 7868), de főleg Cisco-eszközök támogatják |
| Típus | **Advanced distance vector** („hibrid”) |
| Konvergencia | **Sokkal gyorsabb**, mint a RIP; nincs periodikus teljes update |
| Metrika | Alapból **bandwidth** (leglassabb link) + **delay** (összes link) |
| Hop limit | Nincs 15-ös korlát (max. 255, alap 100) |
| Multicast | **224.0.0.10** |
| Különlegesség | **Unequal-cost load balancing** (nem egyenlő költségű utakon is, `variance`) |
| AD | **90** (internal), 170 (external) |

---

## 8. Wildcard Masks – Wildcard maszkok

Az EIGRP (és az OSPF, ACL) `network` parancsa **wildcard maszkot** használ.

| | Netmask | Wildcard mask |
|---|---|---|
| Bit = 0 | Host rész | **Egyeznie kell** |
| Bit = 1 | Hálózati rész | **Nem számít** („don't care”) |

**Gyors számolás:** `255.255.255.255 − netmask = wildcard`

| Netmask | Wildcard |
|---|---|
| 255.255.255.0 (/24) | 0.0.0.255 |
| 255.255.255.252 (/30) | 0.0.0.3 |
| 255.255.255.240 (/28) | 0.0.0.15 |
| 255.255.0.0 (/16) | 0.0.255.255 |
| 255.255.255.255 (/32) | 0.0.0.0 |

```text
  network 172.16.1.0 0.0.0.15
  172.16.1.  0000 xxxx   ← az első 28 bitnek egyeznie kell
  → illeszkedik: 172.16.1.0 – 172.16.1.15
```

> **Tipp:** `network 10.0.12.1 0.0.0.0` pontosan **egy** interfészt aktivál (az ezzel az IP-vel rendelkezőt).

---

## 9. EIGRP Configuration – Konfiguráció

```text
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# passive-interface g2/0
R1(config-router)# network 10.0.0.0
R1(config-router)# network 172.16.1.0 0.0.0.15
```

| Parancs | Részlet |
|---|---|
| `router eigrp <AS>` | Az **AS-számnak egyeznie kell** a szomszédoknál, különben nem lesznek szomszédok |
| `network <cím> [wildcard]` | Wildcard nélkül classful (mint RIP-nél); wildcarddal pontos |
| `no auto-summary` | Classful összevonás kikapcsolása |
| `passive-interface` | Mint RIP-nél |

### `show ip protocols` (EIGRP)

```text
R1# show ip protocols
Routing Protocol is "eigrp 100"
  ...
  EIGRP-IPv4 Protocol for AS(100)
    Metric weight K1=1, K2=0, K3=1, K4=0, K5=0
    Router-ID: 172.16.1.14
    ...
    Maximum path: 4
    Maximum hopcount 100
    Maximum metric variance 1
  ...
  Routing for Networks:
    10.0.0.0
    172.16.1.0/28
  Passive Interface(s):
    GigabitEthernet2/0
  Routing Information Sources:
    Gateway         Distance      Last Update
    10.0.12.2             90      00:02:31
  Distance: internal 90 external 170
```

| Sor | Jelentés |
|---|---|
| K1=1, K3=1 | A metrikában a **bandwidth** (K1) és a **delay** (K3) számít |
| Variance 1 | Csak egyenlő költségű utak (nagyobb értékkel unequal-cost load balancing) |

---

## 10. EIGRP Router ID & 'show ip route' – Router ID és a routing tábla

### Router ID kiválasztása (sorrendben)

1. Kézzel: `eigrp router-id 1.1.1.1`
2. A **legmagasabb** IP-című **loopback** interfész
3. A **legmagasabb** IP-című **fizikai** interfész

> Ugyanez a sorrend az **OSPF**-nél is (Day 26).

### `show ip route`

```text
R1# show ip route
...
D     10.0.24.0/30 [90/3072] via 10.0.12.2, 00:05:12, GigabitEthernet0/0
D     192.168.4.0/24 [90/3328] via 10.0.12.2, 00:05:12, GigabitEthernet0/0
D*EX  0.0.0.0/0 [170/2816] via 10.0.14.4, 00:01:02, GigabitEthernet3/0
```

| Kód | Jelentés |
|---|---|
| **D** | EIGRP (a „DUAL” algoritmusról) |
| **D EX** | EIGRP external (AD 170) |
| [90/3072] | AD 90, metric 3072 |

---

## 11. Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Milyen wildcard maszkkal aktiválod az EIGRP-t pontosan a 192.168.5.64/27 hálózat interfészein?

<details><summary>Megoldás</summary>

`network 192.168.5.64 0.0.0.31` – a /27 maszk 255.255.255.224 → 255 − 224 = 31.

</details>

### Quiz 2

R1-en nincs kézi router ID, a loopbackek: Lo0 1.1.1.1, Lo1 10.10.10.10; a legmagasabb fizikai cím 192.168.1.1. Mi lesz az EIGRP router ID?

<details><summary>Megoldás</summary>

**10.10.10.10** – a loopbackek előnyt élveznek a fizikai interfészekkel szemben; közülük a legmagasabb.

</details>

### Quiz 3

R1-en `router rip` alatt `network 172.16.5.0` van. Melyik interfészeken lesz aktív a RIP: G0/0 172.16.5.1/24, G0/1 172.16.200.1/24, G0/2 172.17.0.1/24?

<details><summary>Megoldás</summary>

**G0/0 és G0/1** – a RIP network parancsa classful, a 172.16.5.0 → **172.16.0.0/16**; a 172.17.0.1 nem esik bele.

</details>

---

## 12. Network Engineer szempont – RIP és EIGRP ma

- **RIP:** ma gyakorlatilag csak laborban; a 15 hop és a lassú konvergencia miatt nem vállalati megoldás.
- **EIGRP:** régebbi, Cisco-only vállalati hálózatokban még gyakori; új tervezésnél inkább **OSPF**.
- Mindkettőnél: `passive-interface` a LAN-okon, és a **wildcard maszkos network** parancs a pontos aktiváláshoz.
- A `show ip protocols` minden routing protokollnál az első ellenőrző parancs.

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| RIP | Distance vector, hop count (max 15), AD 120, 30 mp update |
| RIPv1 / RIPv2 | Classful, broadcast / classless, multicast 224.0.0.9 |
| `network` parancs | Interfészeken aktivál, azok hálózatát hirdeti; RIP-ben classful |
| `passive-interface` | Nem küld üzenetet, de a hálózatot hirdeti |
| `default-information originate` | Default route hirdetése |
| EIGRP | Cisco, advanced DV, bandwidth + delay, AD 90/170, 224.0.0.10 |
| `router eigrp <AS>` | Az AS-szám egyezzen |
| Wildcard | 255.255.255.255 − netmask; 0 = egyezzen, 1 = mindegy |
| Router ID | Kézi → legmagasabb loopback → legmagasabb fizikai |
| Kódok | R = RIP, D = EIGRP, D EX = EIGRP external |

### Legfontosabb megjegyzendő ismeretek

- A `network` parancs **interfészeket aktivál**, nem közvetlenül hálózatot hirdet.
- **Wildcard maszk** = fordított netmask – OSPF-hez és ACL-ekhez is kell!
- Router ID sorrend: **kézi → loopback → fizikai** (legmagasabb).
- AD: **EIGRP 90**, **RIP 120**.

> **Kapcsolódó későbbi tananyag:** Day 26–28 – OSPF · Day 34–35 – ACL-ek (wildcard maszk).

> 🧪 **Gyakorold:** [Day 25 Lab – EIGRP Configuration](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mi a RIP maximális hop count értéke, amely még elérhető?
- A) 15
- B) 16
- C) 100
- D) 255

<details><summary>Megoldás</summary>

**A) 15** – a 16 elérhetetlent jelent.

</details>

**2.** Melyik címre küldi a RIPv2 a hirdetéseit?
- A) 255.255.255.255
- B) 224.0.0.5
- C) 224.0.0.9
- D) 224.0.0.10

<details><summary>Megoldás</summary>

**C) 224.0.0.9** – a 224.0.0.10 az EIGRP, a 224.0.0.5 az OSPF.

</details>

**3.** Mi a 255.255.255.248 netmask wildcard maszkja?
- A) 0.0.0.3
- B) 0.0.0.7
- C) 0.0.0.8
- D) 0.0.0.248

<details><summary>Megoldás</summary>

**B) 0.0.0.7** – 255 − 248 = 7.

</details>

**4.** Mit csinál a `passive-interface g0/1` parancs?
- A) Leállítja az interfészt
- B) Nem küld routing üzeneteket az interfészen, de a hálózatát továbbra is hirdeti
- C) Nem hirdeti az interfész hálózatát
- D) Csak fogad routing üzeneteket, és továbbítja őket

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mi kell ahhoz, hogy két EIGRP router szomszéd legyen (a felsoroltak közül)?
- A) Azonos router ID
- B) Azonos AS-szám
- C) Azonos hostname
- D) Azonos loopback cím

<details><summary>Megoldás</summary>

**B) Azonos AS-szám** (a `router eigrp <AS>` parancsban). A router ID-nak épp egyedinek kell lennie.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 33 – IPv6 (Part 3) (IPv6 3.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 33 |
| **Témakör** | Network Fundamentals / IP Connectivity – IPv6 fejléc, NDP, SLAAC, IPv6 statikus routing |
| **Forrás** | [Day 33 – IPv6 (Part 3)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az IPv6 fejléc mezőinek ismerete, a solicited-node multicast cím képzése, a Neighbor Discovery Protocol (NS/NA, RS/RA) működése, a SLAAC és a DAD, valamint IPv6 statikus route-ok (directly attached, recursive, fully specified, link-local next hop) beállítása. |

> **Videó fejezetei:** Introduction · Things we'll cover · IPv6 Address Representation · IPv6 Header (Version, Traffic Class, Flow Label, Payload Length, Next Header, Hop Limit, Source/Destination) · Solicited-Node Multicast addresses · Neighbor Discovery Protocol (NDP) · NS · NA · IPv6 Neighbor Table · RS/RA · SLAAC · Duplicate Address Detection (DAD) · IPv6 Static Routing · Link-Local Next Hops · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 33 Lab – IPv6 Static Routes (IPv6 statikus route-ok)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [IPv6 Address Representation – A címírás szabályai (RFC 5952)](#1-ipv6-address-representation--a-címírás-szabályai-rfc-5952)
2. [IPv6 Header – Az IPv6 fejléc](#2-ipv6-header--az-ipv6-fejléc)
3. [Solicited-Node Multicast Addresses – Solicited-node multicast címek](#3-solicited-node-multicast-addresses--solicited-node-multicast-címek)
4. [Neighbor Discovery Protocol (NDP) – NS és NA](#4-neighbor-discovery-protocol-ndp--ns-és-na)
5. [IPv6 Neighbor Table – A szomszédtábla](#5-ipv6-neighbor-table--a-szomszédtábla)
6. [Router Solicitation / Advertisement – RS és RA](#6-router-solicitation--advertisement--rs-és-ra)
7. [SLAAC – Automatikus címkonfiguráció](#7-slaac--automatikus-címkonfiguráció)
8. [Duplicate Address Detection (DAD) – Ütközésvizsgálat](#8-duplicate-address-detection-dad--ütközésvizsgálat)
9. [IPv6 Static Routing – IPv6 statikus routing](#9-ipv6-static-routing--ipv6-statikus-routing)
10. [Link-Local Next Hops – Link-local next hop](#10-link-local-next-hops--link-local-next-hop)
11. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#11-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
12. [Network Engineer szempont – IPv6 hibakeresés](#12-network-engineer-szempont--ipv6-hibakeresés)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. IPv6 Address Representation – A címírás szabályai (RFC 5952)

Az **RFC 5952** egységes írásmódot ajánl, hogy ugyanazt a címet mindenki ugyanúgy írja:

| Szabály | Példa |
|---|---|
| Vezető nullák elhagyása | `0DB8` → `db8` |
| `::` a **leghosszabb** nulla-sorozatra | `2001:db8:0:0:0:1:0:0` → `2001:db8::1:0:0` |
| Egyenlőnél a **bal oldali** | `2001:0:0:1:0:0:2:3` → `2001::1:0:0:2:3` |
| **Egyetlen** 0 csoport nem rövidül `::`-ra | `2001:db8:0:1:2:3:4:5` |
| **Kisbetűk** | `2001:db8::abcd` |

> A Cisco IOS **nagybetűvel** jeleníti meg a címeket – ez nem hiba, csak nem az RFC ajánlása.

---

## 2. IPv6 Header – Az IPv6 fejléc

Az IPv6 fejléc **fix 40 bájt** (az IPv4 20–60 bájt), és **egyszerűbb**: kevesebb mező, nincs checksum, nincs fragmentálás a routereken → gyorsabb feldolgozás.

```text
  +-------+---------------+---------------------------------------+
  |Ver (4)| Traffic Class |            Flow Label (20)            |
  |       |      (8)      |                                       |
  +-------+---------------+-------------+-------------+-----------+
  |      Payload Length (16)            | Next Header | Hop Limit |
  |                                     |     (8)     |    (8)    |
  +-------------------------------------+-------------+-----------+
  |                  Source Address (128)                         |
  +---------------------------------------------------------------+
  |                Destination Address (128)                      |
  +---------------------------------------------------------------+
```

| Mező | Méret | Szerep | IPv4 megfelelő |
|---|---|---|---|
| **Version** | 4 bit | Értéke **6** | Version (4) |
| **Traffic Class** | 8 bit | QoS jelölés (DSCP + ECN) | DSCP/ECN (ToS) |
| **Flow Label** | 20 bit | Egy adott **folyam** (flow) csomagjainak azonosítása, hogy azonos módon kezeljék őket | – (új) |
| **Payload Length** | 16 bit | Az **adat** (payload) hossza, fejléc nélkül | Total Length (fejléccel) |
| **Next Header** | 8 bit | A következő fejléc / protokoll (TCP 6, UDP 17, ICMPv6 58, extension header) | Protocol |
| **Hop Limit** | 8 bit | Minden router 1-gyel csökkenti, 0-nál eldobja | TTL |
| **Source / Destination** | 128 + 128 bit | Forrás és cél IPv6 cím | Src/Dst (32 + 32) |

> **Kimaradt mezők az IPv4-hez képest:** IHL (fix a méret), Header Checksum (L2/L4 elvégzi), Identification/Flags/Fragment Offset (fragmentálás csak a küldő hoszton, extension headerrel), Options (→ extension headers).

---

## 3. Solicited-Node Multicast Addresses – Solicited-node multicast címek

Minden unicast (és anycast) címhez automatikusan tartozik egy **solicited-node multicast** cím. Erre küldjük a címfeloldási kérést (NS) – így nem kell mindenkit zavarni, mint az ARP broadcastnál.

**Képzés:** **`FF02::1:FF`** + a unicast cím **utolsó 6 hex jegye** (24 bit).

```text
  Unicast:          2001:DB8::  0A1B:2C3D
                                    ↓ utolsó 6 hex jegy: 1B:2C3D
  Solicited-node:   FF02::1:FF1B:2C3D
```

> Egy linken jó eséllyel csak egy eszköz figyel egy adott solicited-node címre (az utolsó 24 bit ritkán egyezik), így a kérés gyakorlatilag célzott.

```text
R1# show ipv6 interface g0/0
  Joined group address(es):
    FF02::1
    FF02::2
    FF02::1:FF00:1
    FF02::1:FF36:8500
```

---

## 4. Neighbor Discovery Protocol (NDP) – NS és NA

Az **NDP** az **ICMPv6** része, és több IPv4 funkciót **egyesít/helyettesít**: **ARP**, ICMP Router Discovery, Redirect. Öt üzenettípus, ebből négy CCNA-anyag:

| Üzenet | ICMPv6 típus | Cél |
|---|:-:|---|
| **NS** – Neighbor Solicitation | 135 | „Mi a MAC-címed?” (ARP request megfelelője) |
| **NA** – Neighbor Advertisement | 136 | „Ez a MAC-címem” (ARP reply megfelelője) |
| **RS** – Router Solicitation | 133 | „Vannak itt routerek?” |
| **RA** – Router Advertisement | 134 | „Itt vagyok, ez a prefix” |
| Redirect | 137 | Jobb next hop jelzése (nem kell részletesen) |

```mermaid
sequenceDiagram
    participant R1 as R1 (2001:db8::1)
    participant R2 as R2 (2001:db8::2)
    R1->>R2: NS – cél: FF02::1:FF00:2 (solicited-node), MAC: 3333.FF00.0002
    R2->>R1: NA – unicast, R2 MAC-címével
    Note over R1: R2 bekerül a neighbor táblába
```

> Az IPv6 multicast címek MAC-címe: **3333** + a multicast cím utolsó 32 bitje.

---

## 5. IPv6 Neighbor Table – A szomszédtábla

Az ARP tábla IPv6-os megfelelője:

```text
R1# show ipv6 neighbor
IPv6 Address                    Age Link-layer Addr State Interface
2001:DB8::2                       0 0c8f.4b1a.0001  REACH Gi0/0
FE80::E8F:4BFF:FE1A:1             0 0c8f.4b1a.0001  REACH Gi0/0
```

> Windowson: `netsh interface ipv6 show neighbors`.

---

## 6. Router Solicitation / Advertisement – RS és RA

- **RS:** a hoszt induláskor küldi a **FF02::2** (all routers) címre, hogy ne kelljen várnia a következő RA-ra.
- **RA:** a router **rendszeresen** (és RS-re válaszul) küldi a **FF02::1** (all nodes) címre. Tartalmazza: **prefix(ek)**, prefix hossz, a router mint **default gateway**, egyéb beállítások.

```mermaid
sequenceDiagram
    participant H as PC
    participant R as Router
    H->>R: RS → FF02::2
    R->>H: RA → FF02::1 (prefix 2001:db8:1::/64, default gateway)
```

---

## 7. SLAAC – Automatikus címkonfiguráció

**SLAAC** (Stateless Address Auto-Configuration): a hoszt **maga** állítja elő a címét az RA-ból kapott **prefix** + saját **interface ID** (EUI-64 vagy véletlen) alapján. Nincs szükség DHCP szerverre.

```text
R1(config-if)# ipv6 address autoconfig      ! a router is lehet SLAAC kliens
```

| Módszer | Cím forrása |
|---|---|
| Kézi | `ipv6 address 2001:db8::1/64` |
| EUI-64 | `ipv6 address 2001:db8::/64 eui-64` |
| **SLAAC** | `ipv6 address autoconfig` (prefix RA-ból, interface ID saját) |
| DHCPv6 | Szerverről (nem CCNA-részletesség) |

---

## 8. Duplicate Address Detection (DAD) – Ütközésvizsgálat

Mielőtt egy interfész használni kezdene egy IPv6 címet (kézi, EUI-64 vagy SLAAC), ellenőrzi, hogy **egyedi**-e:

1. NS-t küld a **saját** címére (annak solicited-node multicast címére).
2. Ha **nem jön NA** → a cím egyedi, használható.
3. Ha **jön NA** → valaki már használja → **duplikált cím**, nem használja.

```text
%IPV6_ND-4-DUPLICATE: Duplicate address 2001:DB8::1 on GigabitEthernet0/0
```

---

## 9. IPv6 Static Routing – IPv6 statikus routing

A **connected** (C) és **local** (L, /128) route-ok automatikusan bekerülnek. A **link-local** címekhez **nem** jön létre route.

```text
ipv6 route <cél-prefix/hossz> {next-hop | kimenő-interfész | interfész next-hop} [AD]
```

```mermaid
flowchart LR
    PC1["PC1<br/>2001:db8:1::/64"] --- R1
    R1["R1"] -- "G0/0 2001:db8:12::1 ↔ ::2" --- R2["R2"]
    R2 -- "G0/1 2001:db8:23::2 ↔ ::3" --- R3["R3"]
    R3 --- PC3["PC3<br/>2001:db8:3::/64"]
```

| Típus | Példa (R1 → 2001:db8:3::/64) | Megjegyzés |
|---|---|---|
| **Directly attached** | `ipv6 route 2001:db8:3::/64 g0/0` | ⚠️ **Ethernet** interfészen IPv6-ban **nem működik** (nem tudja feloldani a next hopot) – csak point-to-point (pl. serial) linken |
| **Recursive** | `ipv6 route 2001:db8:3::/64 2001:db8:12::2` | Next hop cím; a router rekurzívan keresi a kimenő interfészt |
| **Fully specified** | `ipv6 route 2001:db8:3::/64 g0/0 2001:db8:12::2` | Interfész + next hop |
| **Default route** | `ipv6 route ::/0 2001:db8:12::2` | |
| **Floating static** | `ipv6 route 2001:db8:3::/64 2001:db8:99::2 200` | AD a végén |

```text
R1# show ipv6 route
S   2001:DB8:3::/64 [1/0]
     via 2001:DB8:12::2
C   2001:DB8:12::/64 [0/0]
     via GigabitEthernet0/0, directly connected
L   2001:DB8:12::1/128 [0/0]
     via GigabitEthernet0/0, receive
```

---

## 10. Link-Local Next Hops – Link-local next hop

Next hopként **link-local** cím is megadható, de ilyenkor a **kimenő interfészt is kötelező** megadni (fully specified), mert ugyanaz a link-local cím (pl. FE80::2) több interfész mögött is létezhet.

```text
R1(config)# ipv6 route 2001:db8:3::/64 fe80::2          ! HIBA
% Interface has to be specified for a link-local nexthop
R1(config)# ipv6 route 2001:db8:3::/64 g0/0 fe80::2     ! OK
```

---

## 11. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi a solicited-node multicast címe a `2001:DB8:AB::9C4:12F7` címnek?

<details><summary>Megoldás</summary>

Utolsó 6 hex jegy: 09C4:12F7 → **C4:12F7** → **`FF02::1:FFC4:12F7`**.

</details>

### Quiz 2

Melyik IPv6 fejlécmező felel meg az IPv4 TTL-nek, és melyik a Protocol mezőnek?

<details><summary>Megoldás</summary>

**Hop Limit** a TTL, **Next Header** a Protocol megfelelője.

</details>

### Quiz 3

Melyik NDP üzenettel tudja meg egy hoszt a hálózat prefixét SLAAC-hoz?

<details><summary>Megoldás</summary>

**RA (Router Advertisement)** – kérhető RS-sel.

</details>

### Quiz 4

R1 a `ipv6 route 2001:db8:5::/64 g0/1` paranccsal állít be route-ot, a G0/1 egy Ethernet interfész. Miért nem működik?

<details><summary>Megoldás</summary>

IPv6-ban a **directly attached** statikus route **Ethernet** interfészen nem működik – adj meg **next hop** címet (recursive vagy fully specified).

</details>

### Quiz 5

Mi a hiba: `ipv6 route ::/0 fe80::1`?

<details><summary>Megoldás</summary>

Link-local next hopnál a **kimenő interfész** is kell: `ipv6 route ::/0 g0/0 fe80::1`.

</details>

---

## 12. Network Engineer szempont – IPv6 hibakeresés

- `show ipv6 neighbor` – mint az ARP tábla; ha üres, az NDP nem működik (pl. ACL blokkolja az ICMPv6-ot!).
- **IPv6 ACL-ekben** soha ne tiltsd az NDP-t (NS/NA, RS/RA) – az IPv6 ACL-ek implicit engedélyezik, de egy `deny ipv6 any any` elé tett hibás bejegyzés gondot okozhat.
- Ha egy kliens nem kap címet SLAAC-kal: kap-e RA-t? (`debug ipv6 nd`, Wireshark: ICMPv6 134).
- A `%IPV6_ND-4-DUPLICATE` üzenet DAD-hibát jelez – két eszközön ugyanaz a kézi cím.

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| IPv6 fejléc | Fix **40 bájt**; Version, Traffic Class, Flow Label, Payload Length, Next Header, Hop Limit, Src, Dst |
| Solicited-node | **FF02::1:FF** + utolsó **6 hex jegy** |
| NDP | ICMPv6; **NS (135) / NA (136)** = ARP, **RS (133) / RA (134)** = router felderítés |
| Neighbor tábla | `show ipv6 neighbor` |
| SLAAC | Prefix RA-ból + saját interface ID; `ipv6 address autoconfig` |
| DAD | NS a saját címre; ha jön NA → duplikált |
| Statikus route | `ipv6 route prefix/len next-hop`; directly attached csak p2p-n; **link-local next hop → interfész kell** |
| Default route | `ipv6 route ::/0 ...` |

### Legfontosabb megjegyzendő ismeretek

- Az **NDP** helyettesíti az **ARP**-ot; az NS a **solicited-node multicast** címre megy.
- **SLAAC** = RA prefix + saját interface ID, **DAD** előtte ellenőriz.
- IPv6 statikus route **link-local** next hoppal **csak interfésszel** együtt.

> **Kapcsolódó későbbi tananyag:** Day 34–35 – ACL-ek · Day 39 – DHCP (DHCPv6 említés) · Day 46–47 – QoS (Traffic Class/DSCP).

> 🧪 **Gyakorold:** [Day 33 Lab – IPv6 Static Routes (IPv6 statikus route-ok)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mekkora az IPv6 alapfejléc mérete?
- A) 20 bájt
- B) 32 bájt
- C) 40 bájt
- D) 20–60 bájt, változó

<details><summary>Megoldás</summary>

**C) 40 bájt, fix.**

</details>

**2.** Melyik NDP üzenet felel meg az ARP requestnek?
- A) Router Solicitation
- B) Neighbor Solicitation
- C) Neighbor Advertisement
- D) Router Advertisement

<details><summary>Megoldás</summary>

**B) Neighbor Solicitation (NS).**

</details>

**3.** Mi a `2001:DB8::1234:5678` solicited-node multicast címe?
- A) FF02::1:FF34:5678
- B) FF02::1:FF12:3456
- C) FF02::2:FF34:5678
- D) FF02::1:5678

<details><summary>Megoldás</summary>

**A)** Az utolsó 6 hex jegy: 34:5678.

</details>

**4.** Mire szolgál a DAD?
- A) A default gateway felderítésére
- B) Annak ellenőrzésére, hogy a cím egyedi-e a linken
- C) A prefix kiosztására
- D) A MAC-cím feloldására

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik IPv6 statikus route parancs **helyes**?
- A) `ipv6 route 2001:db8:2::/64 fe80::2`
- B) `ipv6 route 2001:db8:2::/64 g0/0 fe80::2`
- C) `ipv6 route 2001:db8:2:: 255.255.255.0 2001:db8:1::2`
- D) `ip route 2001:db8:2::/64 2001:db8:1::2`

<details><summary>Megoldás</summary>

**B)** – link-local next hopnál az interfész kötelező; C maszkot használ, D `ip route`.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

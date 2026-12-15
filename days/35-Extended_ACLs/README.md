# Day 35 – Extended ACLs (Kiterjesztett hozzáférési listák)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 35 |
| **Témakör** | Security Fundamentals – Access Control Lists (extended) |
| **Forrás** | [Day 35 – Extended ACLs](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Numbered ACL-ek szerkesztése named ACL módban, ACL-ek újrasorszámozása (resequencing), extended ACL-ek írása protokoll, forrás/cél IP és TCP/UDP portszám alapján, valamint egy teljes extended ACL feladat megtervezése és elhelyezése. |

> **Videó fejezetei:** Introduction · Things we'll cover · Numbered ACLs w/ subcommands · Advantages of named ACL config mode · Resequencing ACLs · Matching based on Protocol · Matching based on Src/Dst IP · Extended ACL entry practice (1) · Matching TCP/UDP port numbers · Extended ACL entry practice (2) · Extended ACL example · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 35 Lab – Extended ACLs (kiterjesztett hozzáférési listák)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Numbered ACLs w/ Subcommands – Számozott ACL named módban](#1-numbered-acls-w-subcommands--számozott-acl-named-módban)
2. [Advantages of Named ACL Config Mode – A named mód előnyei](#2-advantages-of-named-acl-config-mode--a-named-mód-előnyei)
3. [Resequencing ACLs – Újrasorszámozás](#3-resequencing-acls--újrasorszámozás)
4. [Extended ACL – Protokoll és Src/Dst IP](#4-extended-acl--protokoll-és-srcdst-ip)
5. [Extended ACL Entry Practice (1) – Gyakorlás](#5-extended-acl-entry-practice-1--gyakorlás)
6. [Matching TCP/UDP Port Numbers – Portszámok](#6-matching-tcpudp-port-numbers--portszámok)
7. [Extended ACL Entry Practice (2) – Gyakorlás portokkal](#7-extended-acl-entry-practice-2--gyakorlás-portokkal)
8. [Extended ACL Example – Teljes példa](#8-extended-acl-example--teljes-példa)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Extended ACL-ek tervezése](#10-network-engineer-szempont--extended-acl-ek-tervezése)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Numbered ACLs w/ Subcommands – Számozott ACL named módban

Egy **számozott** ACL is szerkeszthető a named ACL módban – a számot használjuk névként:

```text
R1(config)# ip access-list standard 1
R1(config-std-nacl)# deny 192.168.1.0 0.0.0.255
R1(config-std-nacl)# permit any
```

A `show running-config`-ban ettől még **hagyományos** formában jelenik meg (`access-list 1 deny …`).

---

## 2. Advantages of Named ACL Config Mode – A named mód előnyei

| Művelet | Named módban |
|---|---|
| **Egyetlen sor törlése** | `no 30` (sorszám alapján) |
| **Sor beszúrása** a lista közepére | `25 deny host 10.0.0.5` |
| Sorszám megadása | Bármely ACE elé írható sorszám |

```text
R1# show access-lists 1
Standard IP access list 1
    10 deny   192.168.1.0, wildcard bits 0.0.0.255
    20 permit any
R1(config)# ip access-list standard 1
R1(config-std-nacl)# 15 deny host 192.168.3.1
R1(config-std-nacl)# no 10
```

> Hagyományos (globális) `access-list` paranccsal **csak a végére** lehet sort írni, és a `no access-list 1 …` **az egészet** törli. Ezért érdemes **mindig named módban** szerkeszteni.

---

## 3. Resequencing ACLs – Újrasorszámozás

Ha a sorszámok „összetorlódtak” (pl. 10, 11, 12, 13), nincs hely új sornak. Újrasorszámozás:

```text
R1(config)# ip access-list resequence <ACL-szám/név> <kezdő sorszám> <lépésköz>
R1(config)# ip access-list resequence 1 10 10

R1# show access-lists 1
    10 deny   host 192.168.3.1
    20 deny   192.168.1.0, wildcard bits 0.0.0.255
    30 permit any
```

---

## 4. Extended ACL – Protokoll és Src/Dst IP

Az **extended** ACL **egyszerre több** mezőre illeszt. Alapforma:

```text
{permit|deny} <protokoll> <forrás> [wildcard] [port] <cél> [wildcard] [port]

R1(config)# access-list 100 deny tcp 10.0.0.0 0.0.0.255 host 192.168.1.10 eq 80
R1(config)# ip access-list extended NEV
R1(config-ext-nacl)# deny tcp 10.0.0.0 0.0.0.255 host 192.168.1.10 eq 80
```

**Protokoll** – név vagy szám (IPv4 Protocol mező):

| Kulcsszó | Protokoll szám | Megjegyzés |
|---|:-:|---|
| `ip` | – | **Minden** IPv4 csomag |
| `icmp` | 1 | |
| `tcp` | 6 | Portokkal szűrhető |
| `udp` | 17 | Portokkal szűrhető |
| `eigrp` | 88 | |
| `ospf` | 89 | |
| `gre` / `esp` / `ahp` | 47 / 50 / 51 | VPN-hez |

**Forrás / cél** – ugyanúgy, mint standardnál, de **mindkettő kötelező**:
- `any` · `host 10.1.1.1` · `10.1.1.0 0.0.0.255`
- ⚠️ Extended ACL-ben egy hosztnál **kötelező** a `host` kulcsszó (vagy 0.0.0.0 wildcard) – a sima `10.1.1.1` nem elég.

---

## 5. Extended ACL Entry Practice (1) – Gyakorlás

| Feladat | ACE |
|---|---|
| Minden forgalom engedése | `permit ip any any` |
| 10.0.0.0/16 → 192.168.1.1 tiltása (minden IP) | `deny ip 10.0.0.0 0.0.255.255 host 192.168.1.1` |
| ICMP tiltása 172.16.1.0/24-ről bárhova | `deny icmp 172.16.1.0 0.0.0.255 any` |
| UDP engedése 10.1.1.1-ről 10.2.2.0/24-re | `permit udp host 10.1.1.1 10.2.2.0 0.0.0.255` |
| OSPF engedése bárhonnan bárhova | `permit ospf any any` |

---

## 6. Matching TCP/UDP Port Numbers – Portszámok

Csak `tcp` vagy `udp` protokollnál. A port a **forrás** cím után (forrásport) vagy a **cél** cím után (célport) áll.

| Operátor | Jelentés | Példa |
|---|---|---|
| `eq` | egyenlő | `eq 443` |
| `gt` | nagyobb mint | `gt 1023` |
| `lt` | kisebb mint | `lt 1024` |
| `neq` | nem egyenlő | `neq 23` |
| `range` | tartomány | `range 20 21` |

Portszám helyett **név** is használható: `www` (80), `ftp` (21), `ftp-data` (20), `telnet` (23), `smtp` (25), `domain` (53), `tftp` (69), `bootps` (67), `bootpc` (68), `pop3` (110), `snmp` (161), `syslog` (514), `ntp` (123)… – a HTTPS-nek nincs kulcsszava, ott `443`.

```text
deny tcp any host 1.1.1.1 eq 80
          │   │          └── CÉLPORT (a cél után)
          │   └── cél
          └── forrás (forrásport nincs megadva = bármi)

permit udp any eq 53 any        ← FORRÁSPORT 53 (DNS válaszok)
```

> ⚠️ A port feltétel **a mögötte lévő** címre vonatkozik. A célport a **cél cím után** jön – ez gyakori vizsgacsapda!

Egyéb kulcsszavak a sor végén: `established` (TCP ACK/RST bit – csak meglévő kapcsolatok válaszai), `log`, `dscp`… (nem kell részletesen).

---

## 7. Extended ACL Entry Practice (2) – Gyakorlás portokkal

| Feladat | ACE |
|---|---|
| HTTPS engedése 10.0.0.0/24-ről a 2.2.2.2 szerverre | `permit tcp 10.0.0.0 0.0.0.255 host 2.2.2.2 eq 443` |
| DNS lekérdezések tiltása bárhonnan a 8.8.8.8 felé | `deny udp any host 8.8.8.8 eq 53` |
| Telnet tiltása bárhonnan bárhova | `deny tcp any any eq telnet` |
| SSH engedése csak 192.168.1.100-ról a 10.10.10.0/24-re | `permit tcp host 192.168.1.100 10.10.10.0 0.0.0.255 eq 22` |
| FTP (20–21) engedése a 3.3.3.3 szerverre | `permit tcp any host 3.3.3.3 range 20 21` |

---

## 8. Extended ACL Example – Teljes példa

```mermaid
flowchart LR
    A["PCs A<br/>192.168.1.0/24"] -- "G0/1" --- R1
    B["PCs B<br/>192.168.2.0/24"] -- "G0/2" --- R1
    R1["R1"] -- "G0/0" --- R2["R2"]
    R2 --- SRV1["SRV1<br/>10.0.1.100"]
    R2 --- SRV2["SRV2<br/>10.0.2.100"]
```

**Követelmények:**
1. Az **A** hálózat **ne** érje el SRV1-et HTTPS-en, minden más mehet.
2. A **B** hálózat ne érje el a **10.0.2.0/24**-et (semmilyen protokollal), minden más mehet.
3. Senki ne pingelhesse SRV1-et.

**Megoldás – a forráshoz közel, R1 bemenő interfészein:**

```text
R1(config)# ip access-list extended A_RULES
R1(config-ext-nacl)# deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config-ext-nacl)# deny icmp 192.168.1.0 0.0.0.255 host 10.0.1.100
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# interface g0/1
R1(config-if)# ip access-group A_RULES in

R1(config)# ip access-list extended B_RULES
R1(config-ext-nacl)# deny ip 192.168.2.0 0.0.0.255 10.0.2.0 0.0.0.255
R1(config-ext-nacl)# deny icmp 192.168.2.0 0.0.0.255 host 10.0.1.100
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# interface g0/2
R1(config-if)# ip access-group B_RULES in
```

> A 3. követelményt (ping tiltás) **minden** forrásra teljesíteni kell: ha a hálózatban más forrás is van, célszerűbb lehet **R2-n SRV1 felé out** irányban egy `deny icmp any host 10.0.1.100` sor.

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Írj ACE-t, amely tiltja a 172.16.0.0/16 forrásból a 10.1.1.1 felé menő HTTP forgalmat!

<details><summary>Megoldás</summary>

`deny tcp 172.16.0.0 0.0.255.255 host 10.1.1.1 eq 80` (vagy `eq www`)

</details>

### Quiz 2

Mi a hiba? `deny tcp any eq 23 host 10.0.0.1` – a cél a 10.0.0.1 Telnet szolgáltatása lenne.

<details><summary>Megoldás</summary>

Az `eq 23` a **forrás** után áll, így a **forrásportra** illeszt. Helyesen: `deny tcp any host 10.0.0.1 eq 23`.

</details>

### Quiz 3

Az ACL 100-ban 10, 20, 30 sorszámú ACE-k vannak. Hogyan szúrsz be egy új sort a 10 és 20 közé?

<details><summary>Megoldás</summary>

```text
ip access-list extended 100
 15 deny ...
```

</details>

### Quiz 4

Írj ACE-t, amely engedi a DNS lekérdezéseket (UDP) a 192.168.1.0/24-ből bárhova!

<details><summary>Megoldás</summary>

`permit udp 192.168.1.0 0.0.0.255 any eq 53` (vagy `eq domain`)

</details>

### Quiz 5

Hova helyeznéd az extended ACL-t, és miért?

<details><summary>Megoldás</summary>

A **forráshoz közel** (inbound a forrás felőli interfészen) – így a tiltott forgalom nem terheli feleslegesen a hálózatot, és a pontos illesztés miatt más forgalmat nem érint.

</details>

---

## 10. Network Engineer szempont – Extended ACL-ek tervezése

- Gondolkodj **forgalom-mátrixban**: ki → kit → milyen protokollal? Ebből jönnek a sorok.
- Ne felejtsd el, hogy a **válaszforgalom** is átmegy az interfészen! Egy szigorú inbound ACL a visszaérkező csomagokat is eldobhatja (`established` vagy állapottartó tűzfal kell).
- Az ACL-ek a **router saját forgalmát** (amit ő generál) **nem** szűrik outbound irányban.
- Routing protokollok (OSPF, EIGRP) forgalmát egy `deny ip any any` megöli – szigorú ACL-nél külön engedd (`permit ospf any any`).
- Valós környezetben a finomabb szűrést **tűzfal** végzi; a router ACL-ek inkább durva szűrésre és menedzsment-védelemre valók.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Named mód előnye | Sor törlése (`no 20`), beszúrása (`15 …`) |
| Resequence | `ip access-list resequence <acl> <kezdő> <lépés>` |
| Extended szintaxis | `permit/deny <prot> <src> [port] <dst> [port]` |
| Protokollok | ip, tcp, udp, icmp, eigrp, ospf… |
| Host | **`host x.x.x.x`** kötelező (vagy 0.0.0.0 wildcard) |
| Port operátorok | eq, gt, lt, neq, range |
| Port pozíció | Forrás után = forrásport, **cél után = célport** |
| Elhelyezés | **Forráshoz közel** |
| Számtartomány | 100–199, 2000–2699 |

### Legfontosabb megjegyzendő ismeretek

- Az **extended** ACL protokollra, forrásra, célra és portokra is illeszt.
- A **célport a cél cím után** áll.
- Named módban szerkeszthető, beszúrható és újrasorszámozható.

> **Kapcsolódó későbbi tananyag:** Day 42 – SSH (VTY ACL) · Day 44–45 – NAT · Day 48–51 – Security (Port Security, DHCP Snooping, DAI).

> 🧪 **Gyakorold:** [Day 35 Lab – Extended ACLs (kiterjesztett hozzáférési listák)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik ACE tiltja a 10.1.1.0/24-ből a 2.2.2.2 szerver HTTPS-ét?
- A) `deny tcp 10.1.1.0 0.0.0.255 eq 443 host 2.2.2.2`
- B) `deny tcp 10.1.1.0 0.0.0.255 host 2.2.2.2 eq 443`
- C) `deny udp 10.1.1.0 0.0.0.255 host 2.2.2.2 eq 443`
- D) `deny ip 10.1.1.0 0.0.0.255 host 2.2.2.2 eq 443`

<details><summary>Megoldás</summary>

**B)** – A: forrásport; C: UDP; D: `ip` mellett nincs port.

</details>

**2.** Melyik számtartomány **extended** ACL?
- A) 1–99
- B) 100–199
- C) 1300–1999
- D) 200–299

<details><summary>Megoldás</summary>

**B)** (és 2000–2699).

</details>

**3.** Melyik paranccsal lehet az ACL 101 sorait 10-től 10-esével újraszámozni?
- A) `ip access-list renumber 101 10 10`
- B) `access-list 101 resequence 10 10`
- C) `ip access-list resequence 101 10 10`
- D) `resequence access-list 101`

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Hová ajánlott elhelyezni az extended ACL-eket?
- A) A célhoz minél közelebb
- B) A forráshoz minél közelebb
- C) Mindig a WAN interfészre
- D) Mindegy

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mire illeszt a `permit tcp any any range 20 21` sor?
- A) TCP forrásport 20–21
- B) TCP célport 20–21 (FTP)
- C) UDP célport 20–21
- D) Minden TCP forgalom

<details><summary>Megoldás</summary>

**B)** – a `range` a cél (`any`) után áll.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

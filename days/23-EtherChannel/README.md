# Day 23 – EtherChannel (Portösszevonás)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 23 |
| **Témakör** | Network Access – EtherChannel (LACP, PAgP, statikus) |
| **Forrás** | [Day 23 – EtherChannel](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, miért kell az EtherChannel (oversubscription, STP-blokkolás), hogyan oszt el terhelést flow-alapon, ismerni a PAgP, LACP és statikus módokat és kombinációikat, a tagportokkal szemben támasztott követelményeket, valamint L2 és L3 EtherChannel konfigurálását és ellenőrzését. |

> **Videó fejezetei:** Introduction · Things we'll cover · Why EtherChannel is needed · EtherChannel intro · EtherChannel Load-Balancing · Load-Balancing verification and configuration · EtherChannel protocols – PAgP, LACP, Static · Configuration – PAgP · LACP · Static · Manually configure negotiation protocol · EtherChannel Requirements · Verification (show etherchannel summary / port-channel) · Layer 3 EtherChannel · Configuration/Verification command review · Quiz 1–3

> 🧪 **Lab:** [Day 23 Lab – EtherChannel](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Why EtherChannel is needed – Miért kell?](#1-why-etherchannel-is-needed--miért-kell)
2. [EtherChannel intro – Mi az EtherChannel?](#2-etherchannel-intro--mi-az-etherchannel)
3. [EtherChannel Load-Balancing – Terheléselosztás](#3-etherchannel-load-balancing--terheléselosztás)
4. [EtherChannel protocols – PAgP, LACP, Static](#4-etherchannel-protocols--pagp-lacp-static)
5. [EtherChannel Configuration – Konfiguráció](#5-etherchannel-configuration--konfiguráció)
6. [EtherChannel Requirements – Követelmények](#6-etherchannel-requirements--követelmények)
7. [EtherChannel Verification – Ellenőrzés](#7-etherchannel-verification--ellenőrzés)
8. [Layer 3 EtherChannel – L3 EtherChannel](#8-layer-3-etherchannel--l3-etherchannel)
9. [Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-13--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – EtherChannel a gyakorlatban](#10-network-engineer-szempont--etherchannel-a-gyakorlatban)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Why EtherChannel is needed – Miért kell?

Egy access switchre sok végeszköz csatlakozik, de csak egy-két uplink vezet a distribution switch felé. Ha a végeszközök egyszerre sok forgalmat küldenek, az uplink **torlódik** – ez az **oversubscription** (túljegyzés).

**Első ötlet:** több kábelt kötünk a két switch közé. **Probléma:** az **STP** ezeket **hurokként** látja, és egy kivételével mindet **blokkolja** → nem nő a sávszélesség.

```text
  ASW1 ════ DSW1     4 link, de STP: 1 forwarding, 3 blocking
       ════            → továbbra is 1 Gbps
       ════
       ════
```

---

## 2. EtherChannel intro – Mi az EtherChannel?

### Definíció

Az **EtherChannel** több fizikai interfészt egyetlen **logikai interfésszé** (**Port-channel**) fog össze. Az STP ezt **egyetlen interfésznek** látja, így nem blokkol semmit, és a forgalom **minden tagporton** megoszlik.

| Elnevezés | Jelentés |
|---|---|
| EtherChannel | Cisco elnevezés |
| Port channel | A logikai interfész neve (`interface port-channel 1`) |
| LAG (Link Aggregation Group) | Általános / szabványos elnevezés |

| Jellemző | Részlet |
|---|---|
| Tagportok száma | Max. **8 aktív** (LACP: 16 konfigurálható, 8 aktív + 8 standby) |
| Redundancia | Ha egy tagport kiesik, a forgalom a többin megy tovább, STP-átállás nélkül |

```mermaid
flowchart LR
    A["ASW1"] == "Po1 = Gi0/0 + Gi0/1 + Gi0/2 + Gi0/3<br/>(4 Gbps, STP: egy link)" === D["DSW1"]
```

---

## 3. EtherChannel Load-Balancing – Terheléselosztás

Az EtherChannel **flow**-alapon osztja el a forgalmat: egy adott **flow** (pl. ugyanaz a forrás–cél pár) **mindig ugyanazon a tagporton** megy, így a frame-ek sorrendje nem borul fel.

A tagport kiválasztása egy **hash** alapján történik, amelynek bemenete lehet:

| Beállítás | Hash bemenete |
|---|---|
| `src-mac` / `dst-mac` / `src-dst-mac` | MAC-címek |
| `src-ip` / `dst-ip` / `src-dst-ip` | IP-címek |
| (platformtól függően) `src-port` / `dst-port` / `src-dst-port` | L4 portok |

```text
ASW1# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-dst-ip
...
ASW1(config)# port-channel load-balance src-dst-mac
```

> A beállítás **globális** (az egész switchre vonatkozik), és a két oldalnak nem kell egyeznie. Érdemes olyan módszert választani, amely sok különböző flow-t eredményez (pl. `src-dst-ip`).

---

## 4. EtherChannel protocols – PAgP, LACP, Static

| Protokoll | Szabvány | Módok | Létrejön, ha… |
|---|---|---|---|
| **PAgP** (Port Aggregation Protocol) | **Cisco-saját** | `desirable` (aktív) · `auto` (passzív) | desirable + desirable · desirable + auto |
| **LACP** (Link Aggregation Control Protocol) | **IEEE 802.3ad** (ma 802.1AX) | `active` · `passive` | active + active · active + passive |
| **Static** (statikus) | – | `on` | **on + on** |

| Kombináció | Eredmény |
|---|---|
| auto + auto / passive + passive | ❌ Nem jön létre (mindkettő passzív) |
| on + desirable / on + active | ❌ Nem jön létre (az `on` nem beszél protokollt) |
| PAgP + LACP | ❌ Nem kompatibilis |

> Gyakorlatban az **LACP** a javasolt: szabványos, más gyártókkal is működik, és véd a hibás kábelezés ellen (a statikus `on` nem).

---

## 5. EtherChannel Configuration – Konfiguráció

### PAgP

```text
ASW1(config)# interface range g0/0 - 3
ASW1(config-if-range)# channel-group 1 mode desirable
Creating a port-channel interface Port-channel 1
```

### LACP

```text
ASW1(config-if-range)# channel-group 1 mode active
```

### Static

```text
ASW1(config-if-range)# channel-group 1 mode on
```

### Protokoll kézi megadása

```text
ASW1(config-if-range)# channel-protocol lacp      ← csak LACP módok engedélyezettek
ASW1(config-if-range)# channel-protocol pagp      ← csak PAgP módok engedélyezettek
```

### A Port-channel interfész beállítása

A trunk és egyéb L2 beállításokat a **Port-channel** interfészen végezd – a tagportok átveszik:

```text
ASW1(config)# interface port-channel 1
ASW1(config-if)# switchport trunk encapsulation dot1q
ASW1(config-if)# switchport mode trunk
```

| Parancs | Mit csinál? |
|---|---|
| `channel-group <n> mode <mód>` | A tagport hozzáadása, a Port-channel létrehozása |
| `interface port-channel <n>` | A logikai interfész konfigurálása |
| `port-channel load-balance <módszer>` | Terheléselosztási módszer |

> A **channel-group szám** csak helyben érvényes: a két switchen **nem kell** egyeznie (de átláthatóság miatt érdemes).

---

## 6. EtherChannel Requirements – Követelmények

A tagportoknak **azonos** beállításokkal kell rendelkezniük, különben nem kerülnek bele a csatornába (**suspended** / **stand-alone** állapotúak lesznek):

| Egyezzen | Példa |
|---|---|
| **Speed** | Mind 1 Gbps |
| **Duplex** | Mind full |
| **Switchport mode** | Mind access, vagy mind trunk |
| **Access VLAN** | Access portoknál ugyanaz |
| **Allowed VLANs / native VLAN** | Trunk portoknál ugyanaz |

---

## 7. EtherChannel Verification – Ellenőrzés

### `show etherchannel summary`

```text
ASW1# show etherchannel summary
Flags:  D - down        P - bundled in port-channel
        I - stand-alone s - suspended
        H - Hot-standby (LACP only)
        R - Layer3      S - Layer2
        U - in use      N - not in use, no aggregation
...
Number of channel-groups in use: 1
Number of aggregators:           1

Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         PAgP      Gi0/0(P)    Gi0/1(P)    Gi0/2(P)
                                 Gi0/3(P)
```

| Jelölés | Jelentés |
|---|---|
| **Po1(SU)** | Layer 2 (**S**), használatban (**U**) – ez a jó állapot |
| **(P)** | A tagport a csatornában van (bundled) |
| **(s)** / **(I)** / **(D)** | Suspended / stand-alone / down → hiba |
| **(RU)** | Layer 3 EtherChannel, használatban |

### `show etherchannel port-channel`

Részletesebb kimenet: protokoll, tagportok, a Port-channel létrejöttének ideje, LACP/PAgP módok.

```text
show etherchannel port-channel
show interfaces port-channel 1
show spanning-tree        ← az STP csak a Po1-et látja
```

---

## 8. Layer 3 EtherChannel – L3 EtherChannel

Multilayer switchen (Day 18) az EtherChannel **routed** is lehet: a Port-channel IP-címet kap.

```text
DSW1(config)# interface range g0/0 - 3
DSW1(config-if-range)# no switchport                   ← előbb a tagportok legyenek routed portok
DSW1(config-if-range)# channel-group 1 mode active
DSW1(config-if-range)# exit
DSW1(config)# interface port-channel 1
DSW1(config-if)# ip address 10.0.0.1 255.255.255.252
```

```text
DSW1# show etherchannel summary
1      Po1(RU)         LACP      Gi0/0(P)    Gi0/1(P)    Gi0/2(P)    Gi0/3(P)
```

> A `no switchport`-ot a tagportokon a `channel-group` **előtt** kell kiadni; az IP-cím a **Port-channel** interfészre kerül.

### Parancsösszefoglaló

```text
port-channel load-balance <mód>           ← globális
channel-group <n> mode desirable|auto|active|passive|on
channel-protocol lacp|pagp
interface port-channel <n>
show etherchannel load-balance
show etherchannel summary
show etherchannel port-channel
```

---

## 9. Quiz 1–3 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

SW1 portjai `channel-group 1 mode auto`, SW2 portjai `channel-group 1 mode passive`. Létrejön az EtherChannel?

<details><summary>Megoldás</summary>

**Nem.** Az `auto` PAgP, a `passive` LACP mód – a két protokoll nem kompatibilis, ráadásul mindkettő passzív.

</details>

### Quiz 2

A `show etherchannel summary` szerint `Po1(SD)`, a tagportok `Gi0/0(s) Gi0/1(s)`. Mi a gond?

<details><summary>Megoldás</summary>

A Port-channel **down**, a tagportok **suspended** állapotúak – tipikusan **eltérő beállítások** (speed, duplex, trunk/access, VLAN-ok) vagy a két oldal **nem kompatibilis** módja miatt.

</details>

### Quiz 3

Négy 1 Gbps-os tagportból álló EtherChannel van két switch között. Egyetlen PC fájlt másol egyetlen szerverre. Mekkora sávszélességet érhet el ez az egy flow?

<details><summary>Megoldás</summary>

**Legfeljebb 1 Gbps** – egy flow mindig **egy tagporton** megy; a 4 Gbps csak sok flow együttesére vonatkozik.

</details>

---

## 10. Network Engineer szempont – EtherChannel a gyakorlatban

- **LACP active** mindkét oldalon – szabványos és véd a hibás kábelezés ellen.
- Mindig a **Port-channel** interfészt konfiguráld (trunk, VLAN-ok), ne egyenként a tagportokat.
- A load-balance módszert a forgalomhoz igazítsd (pl. sok kliens – kevés szerver → `src-dst-ip`).
- Szerverek, hypervisorok és tűzfalak felé is gyakori (NIC teaming / bonding ↔ LACP).
- Haladó: két switchet egy logikai egységként kezelő technológiák (StackWise, VSS, vPC) lehetővé teszik, hogy egy EtherChannel **két külön switchre** fusson (multi-chassis EtherChannel).

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| EtherChannel | Több fizikai link = egy logikai (Port-channel); STP egy linknek látja |
| Max. aktív tagport | 8 |
| Terheléselosztás | Flow-alapú hash (MAC / IP / port) |
| PAgP | Cisco; desirable / auto |
| LACP | IEEE 802.3ad; active / passive |
| Static | `on` – csak on + on |
| Nem működik | auto + auto, passive + passive, on + protokoll, PAgP + LACP |
| Követelmények | Azonos speed, duplex, mód, VLAN-ok |
| L3 EtherChannel | `no switchport` a tagportokon, IP a Port-channelen |
| Ellenőrzés | `show etherchannel summary` – SU / RU, (P) |

### Legfontosabb megjegyzendő ismeretek

- Az EtherChannel nélkül az STP blokkolná a párhuzamos linkeket.
- A mód-kombinációkat **fejből** kell tudni (desirable/auto, active/passive, on).
- A tagportok beállításainak **egyezniük** kell.
- Egy flow mindig egy tagporton megy.

> **Kapcsolódó későbbi tananyag:** Day 24 – Dynamic Routing (ECMP) · Day 29 – FHRP · Day 52 – LAN Architectures.

> 🧪 **Gyakorold:** [Day 23 Lab – EtherChannel](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik mód-kombináció hoz létre EtherChannelt?
- A) auto + auto
- B) passive + passive
- C) active + passive
- D) on + active

<details><summary>Megoldás</summary>

**C) active + passive** – az LACP active kezdeményez, a passive válaszol.

</details>

**2.** Melyik az IEEE szabványos EtherChannel-protokoll?
- A) PAgP
- B) LACP
- C) DTP
- D) VTP

<details><summary>Megoldás</summary>

**B) LACP** (802.3ad / 802.1AX).

</details>

**3.** Mit jelent a `Po1(SU)` a `show etherchannel summary` kimenetében?
- A) Layer 3, down
- B) Layer 2, in use
- C) Suspended, unused
- D) Stand-alone

<details><summary>Megoldás</summary>

**B)** – **S** = Layer 2, **U** = in use.

</details>

**4.** Mit kell kiadni a tagportokon egy Layer 3 EtherChannel létrehozása előtt?
- A) `switchport mode trunk`
- B) `no switchport`
- C) `ip routing`
- D) `channel-protocol lacp`

<details><summary>Megoldás</summary>

**B) `no switchport`** – a tagportoknak routed portoknak kell lenniük; az IP-cím a Port-channelre kerül.

</details>

**5.** Hogyan osztja el az EtherChannel a forgalmat a tagportok között?
- A) Frame-enként körbeforgó módon (round-robin)
- B) Flow-alapú hash alapján
- C) Mindig az első tagporton, a többi tartalék
- D) A legkevésbé terhelt porton

<details><summary>Megoldás</summary>

**B)** – egy flow mindig ugyanazon a tagporton megy (`port-channel load-balance`).

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

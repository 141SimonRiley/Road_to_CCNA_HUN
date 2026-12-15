# Day 29 – First Hop Redundancy Protocols (Átjáró-redundancia protokollok)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 29 |
| **Témakör** | IP Connectivity – First Hop Redundancy Protocols (HSRP, VRRP, GLBP) |
| **Forrás** | [Day 29 – First Hop Redundancy Protocols](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, miért kell a default gateway redundanciája, hogyan működik egy FHRP (virtuális IP és MAC, active/standby, gratuitous ARP, preemption), összehasonlítani a HSRP, VRRP és GLBP protokollokat, valamint a HSRP konfigurálását és ellenőrzését. |

> **Videó fejezetei:** Introduction · Things we'll cover · FHRP intro · FHRP summary · HSRP · VRRP · HSRP/VRRP chart · GLBP · HSRP/VRRP/GLBP chart · HSRP Configuration · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 29 Lab – HSRP Configuration (HSRP beállítása)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [FHRP intro – Miért kell?](#1-fhrp-intro--miért-kell)
2. [How FHRP works – Hogyan működik?](#2-how-fhrp-works--hogyan-működik)
3. [FHRP summary – Összefoglalás](#3-fhrp-summary--összefoglalás)
4. [HSRP – Hot Standby Router Protocol](#4-hsrp--hot-standby-router-protocol)
5. [VRRP – Virtual Router Redundancy Protocol](#5-vrrp--virtual-router-redundancy-protocol)
6. [GLBP – Gateway Load Balancing Protocol](#6-glbp--gateway-load-balancing-protocol)
7. [HSRP/VRRP/GLBP chart – Összehasonlítás](#7-hsrpvrrpglbp-chart--összehasonlítás)
8. [HSRP Configuration – Konfiguráció](#8-hsrp-configuration--konfiguráció)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – FHRP a gyakorlatban](#10-network-engineer-szempont--fhrp-a-gyakorlatban)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. FHRP intro – Miért kell?

A végeszközök (PC-k) egyetlen **default gateway** címet ismernek. Ha két router van a hálózat kijáratánál, de a PC-k csak R1-et ismerik gatewayként, R1 kiesésekor **elvész** a kapcsolat a külvilággal, pedig R2 működik.

```text
  PC1 (GW: 10.1.1.1) ──┐
  PC2 (GW: 10.1.1.1) ──┼── SW ──┬── R1 10.1.1.1   ✗ kiesik
  PC3 (GW: 10.1.1.1) ──┘        └── R2 10.1.1.2   ✓ működik, de senki nem használja
```

A **First Hop Redundancy Protocol** (FHRP) a „first hop”, azaz a default gateway redundanciáját biztosítja.

---

## 2. How FHRP works – Hogyan működik?

| Elem | Részlet |
|---|---|
| **Virtuális IP (VIP)** | Egy közös IP-cím (pl. 10.1.1.254), ez a PC-k **default gateway**-e |
| **Virtuális MAC** | A VIP-hez tartozó közös MAC-cím – a PC-k ARP-pal ezt kapják meg |
| **Active / Standby** | Az aktív router válaszol a VIP-re és továbbítja a forgalmat; a standby figyel |
| **Hello üzenetek** | A routerek multicast Hello-kkal figyelik egymást |
| **Átállás** | Ha az aktív router kiesik, a standby lesz aktív, és **gratuitous ARP**-ot küld |

```mermaid
flowchart LR
    PC["PC-k<br/>GW: 10.1.1.254"] --- SW["Switch"]
    SW --- R1["R1 – Active<br/>10.1.1.1<br/>VIP 10.1.1.254"]
    SW --- R2["R2 – Standby<br/>10.1.1.2"]
    R1 --- WAN(("Internet"))
    R2 --- WAN
```

### Gratuitous ARP

Átálláskor az új aktív router **kéretlen ARP Reply**-t küld broadcastként (cél MAC: ffff.ffff.ffff) a virtuális MAC-kel. Így a **switchek** frissítik a MAC-táblájukat: a virtuális MAC mostantól R2 portján érhető el. A PC-knek **semmit nem kell** tenniük – ugyanaz a gateway IP és MAC.

### Preemption

- **Nem preemptív** (HSRP alapértelmezés): ha a régi aktív router visszatér, **nem** veszi vissza az aktív szerepet automatikusan.
- **Preemptív**: a magasabb prioritású router visszaveszi az aktív szerepet (kézzel bekapcsolható: `preempt`).

---

## 3. FHRP summary – Összefoglalás

- A routerek egy **virtuális IP-t** és **virtuális MAC-et** osztanak meg.
- Egy **active** router továbbít, a többi **standby**.
- A PC-k gateway-e a **VIP**.
- Átálláskor **gratuitous ARP** frissíti a switchek MAC-tábláit.
- Alapból **nem preemptív** (HSRP, GLBP); a VRRP alapból preemptív.

---

## 4. HSRP – Hot Standby Router Protocol

| Jellemző | Részlet |
|---|---|
| Gyártó | **Cisco-saját** |
| Szerepek | **Active** és **Standby** |
| Verziók | **HSRPv1** (IPv4) · **HSRPv2** (IPv4 és **IPv6**, több csoport) |
| Multicast | v1: **224.0.0.2** · v2: **224.0.0.102** |
| Virtuális MAC | v1: **0000.0c07.acXX** (XX = csoportszám hexában) · v2: **0000.0c9f.fXXX** |
| Csoportszám | v1: 0–255 · v2: 0–4095 |
| Priority | Alap **100**; a **magasabb** nyer, egyenlőségnél a **magasabb IP** |

### Terheléselosztás több csoporttal

Egy alhálózaton belül csak egy aktív router van. Ha **több VLAN/alhálózat** van, csoportonként más router lehet aktív → **terheléselosztás** (pl. VLAN 10: R1 active, VLAN 20: R2 active).

```mermaid
flowchart TB
    V10["VLAN 10 – GW 10.0.10.254"] --> R1["R1: VLAN 10 active, VLAN 20 standby"]
    V20["VLAN 20 – GW 10.0.20.254"] --> R2["R2: VLAN 20 active, VLAN 10 standby"]
```

> Ugyanez a logika, mint az STP terheléselosztásnál (Day 21): érdemes, hogy a VLAN STP root bridge-e és a HSRP active routere **ugyanaz** az eszköz legyen.

---

## 5. VRRP – Virtual Router Redundancy Protocol

| Jellemző | Részlet |
|---|---|
| Szabvány | **Nyílt szabvány** (IETF) – több gyártó támogatja |
| Szerepek | **Master** és **Backup** |
| Multicast | **224.0.0.18** |
| Virtuális MAC | **0000.5e00.01XX** (XX = csoportszám) |
| Preemption | **Alapból bekapcsolva** |
| Terheléselosztás | Több csoporttal, mint a HSRP |

---

## 6. GLBP – Gateway Load Balancing Protocol

| Jellemző | Részlet |
|---|---|
| Gyártó | **Cisco-saját** |
| Különlegesség | **Egy alhálózaton belül** is terheléselosztás több router között |
| Szerepek | **AVG** (Active Virtual Gateway) – egy darab; **AVF** (Active Virtual Forwarder) – max. **4** |
| Működés | Az AVG a PC-k ARP Requestjeire **különböző** virtuális MAC-ekkel válaszol (egy-egy AVF-ét), így a PC-k más-más routert használnak ugyanazzal a VIP-pel |
| Multicast | **224.0.0.102** |
| Virtuális MAC | **0007.b400.XXYY** (XX = csoport, YY = AVF száma) |

```mermaid
flowchart LR
    PC1["PC1 → ARP: VIP?"] -- "válasz: R1 virt. MAC" --> R1["R1 (AVG + AVF)"]
    PC2["PC2 → ARP: VIP?"] -- "válasz: R2 virt. MAC" --> R2["R2 (AVF)"]
```

---

## 7. HSRP/VRRP/GLBP chart – Összehasonlítás

| | **HSRP** | **VRRP** | **GLBP** |
|---|---|---|---|
| Szabvány | Cisco | **Nyílt** (IETF) | Cisco |
| Szerepek | Active / Standby | Master / Backup | AVG / AVF |
| Multicast | 224.0.0.2 (v1), 224.0.0.102 (v2) | 224.0.0.18 | 224.0.0.102 |
| Virtuális MAC | 0000.0c07.acXX (v1), 0000.0c9f.fXXX (v2) | 0000.5e00.01XX | 0007.b400.XXYY |
| Preemption alapból | ❌ | ✅ | ❌ |
| Terheléselosztás | Csoportonként (alhálózatonként) | Csoportonként | **Alhálózaton belül** is |

> **CCNA vizsgafókusz:** a táblázat (különösen a multicast címek, virtuális MAC-ek, Cisco/nyílt, preemption) gyakori kérdés.

---

## 8. HSRP Configuration – Konfiguráció

```text
R1(config)# interface g0/0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 172.16.0.254
R1(config-if)# standby 1 priority 200
R1(config-if)# standby 1 preempt

R2(config)# interface g0/0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 172.16.0.254
```

| Parancs | Mit csinál? |
|---|---|
| `standby version 2` | HSRPv2 (a két oldalon egyezzen) |
| `standby <csoport> ip <VIP>` | Virtuális IP – a csoportszámnak egyeznie kell |
| `standby <csoport> priority <0–255>` | Prioritás (alap 100) |
| `standby <csoport> preempt` | A magasabb prioritású router visszaveszi az aktív szerepet |

### Ellenőrzés

```text
R1# show standby
GigabitEthernet0/0 - Group 1 (version 2)
  State is Active
    2 state changes, last state change 00:01:12
  Virtual IP address is 172.16.0.254
  Active virtual MAC address is 0000.0c9f.f001
    Local virtual MAC address is 0000.0c9f.f001 (v2 default)
  Hello time 3 sec, hold time 10 sec
  Preemption enabled
  Active router is local
  Standby router is 172.16.0.252, priority 100 (expires in 9.536 sec)
  Priority 200 (configured 200)
  Group name is "hsrp-Gi0/0-1" (default)

R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       1    200 P Active  local           172.16.0.252    172.16.0.254
```

| Kimenet | Jelentés |
|---|---|
| Hello / hold time | **3 / 10 mp** (HSRP alap) |
| Active virtual MAC | v2-ben 0000.0c9f.f**001** (csoport 1) |

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Egy PC ARP-táblájában a gateway MAC-je `0000.0c07.ac0a`. Melyik FHRP és melyik csoport?

<details><summary>Megoldás</summary>

**HSRPv1**, csoport **10** (0x0a = 10).

</details>

### Quiz 2

Melyik FHRP nyílt szabvány, és mi az alapértelmezett preemption beállítása?

<details><summary>Megoldás</summary>

A **VRRP**; a preemption alapból **be van kapcsolva**.

</details>

### Quiz 3

R1 (priority 110, active) kiesik, R2 (priority 100) lesz az aktív. R1 visszatér. Ki lesz az aktív, ha nincs `preempt` beállítva?

<details><summary>Megoldás</summary>

**R2 marad aktív** – a HSRP alapból nem preemptív.

</details>

### Quiz 4

Melyik FHRP oszt el terhelést egyetlen alhálózaton belül több router között, és hogyan?

<details><summary>Megoldás</summary>

A **GLBP** – az AVG különböző AVF virtuális MAC-ekkel válaszol a PC-k ARP-kéréseire.

</details>

### Quiz 5

Mit küld az új aktív router átálláskor, és mi a célja?

<details><summary>Megoldás</summary>

**Gratuitous ARP**-ot (broadcast ARP Reply a virtuális MAC-kel), hogy a switchek frissítsék a MAC-táblájukat.

</details>

---

## 10. Network Engineer szempont – FHRP a gyakorlatban

- A distribution L3 switchek **SVI**-in (Day 18) szinte mindig fut HSRP vagy VRRP – minden VLAN-nak redundáns gatewaye van.
- Állítsd be a **preempt**-et és a prioritást, hogy a tervezett router legyen aktív, és igazítsd össze az **STP root**-tal VLAN-onként.
- Vegyes gyártós környezetben **VRRP**.
- Az aktív router uplinkjének kiesésére az **interface tracking** / object tracking csökkentheti a prioritást (CCNP-téma).

```text
show standby [brief]
show vrrp [brief]
show glbp [brief]
```

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| FHRP | Default gateway redundancia: VIP + virtuális MAC |
| Átállás | Gratuitous ARP a switchek MAC-táblájának frissítésére |
| HSRP | Cisco; active/standby; 224.0.0.2 (v1) / 224.0.0.102 (v2); 0000.0c07.acXX / 0000.0c9f.fXXX |
| VRRP | Nyílt; master/backup; 224.0.0.18; 0000.5e00.01XX; preempt alapból |
| GLBP | Cisco; AVG/AVF (max. 4); 224.0.0.102; 0007.b400.XXYY; alhálózaton belüli terheléselosztás |
| HSRP priority | Alap 100, magasabb nyer, egyenlőségnél magasabb IP |
| Preemption | HSRP/GLBP: alapból ki · VRRP: alapból be |
| Konfiguráció | `standby <g> ip`, `priority`, `preempt`, `version 2` |
| Ellenőrzés | `show standby [brief]` |

### Legfontosabb megjegyzendő ismeretek

- Az FHRP a PC-k számára **átlátszó**: ugyanaz a gateway IP és MAC marad.
- **HSRP, GLBP = Cisco**, **VRRP = nyílt szabvány**.
- A multicast címeket és a virtuális MAC formátumokat érdemes megjegyezni.
- **Preemption** nélkül a visszatérő router nem veszi vissza az aktív szerepet (kivéve VRRP).

> **Kapcsolódó későbbi tananyag:** Day 30 – TCP & UDP · Day 39 – DHCP (a gateway kiosztása) · Day 52 – LAN Architectures.

> 🧪 **Gyakorold:** [Day 29 Lab – HSRP Configuration (HSRP beállítása)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik FHRP nyílt szabvány?
- A) HSRP
- B) GLBP
- C) VRRP
- D) Mindhárom

<details><summary>Megoldás</summary>

**C) VRRP.**

</details>

**2.** Mi a HSRP alapértelmezett prioritása?
- A) 0
- B) 1
- C) 100
- D) 255

<details><summary>Megoldás</summary>

**C) 100.**

</details>

**3.** Melyik a HSRPv1 multicast címe?
- A) 224.0.0.2
- B) 224.0.0.18
- C) 224.0.0.5
- D) 224.0.0.10

<details><summary>Megoldás</summary>

**A) 224.0.0.2** (v2: 224.0.0.102, VRRP: 224.0.0.18).

</details>

**4.** Melyik paranccsal érhető el, hogy a magasabb prioritású HSRP router visszavegye az aktív szerepet?
- A) `standby 1 priority 200`
- B) `standby 1 preempt`
- C) `standby 1 track`
- D) `standby version 2`

<details><summary>Megoldás</summary>

**B) `standby 1 preempt`.**

</details>

**5.** Hány AVF lehet egy GLBP csoportban?
- A) 1
- B) 2
- C) 4
- D) 8

<details><summary>Megoldás</summary>

**C) 4.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

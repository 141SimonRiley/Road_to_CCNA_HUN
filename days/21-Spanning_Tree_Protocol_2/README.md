# Day 21 – Spanning Tree Protocol, Part 2 + STP Toolkit (Feszítőfa-protokoll, 2. rész + STP-eszköztár)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 21 (Part 1–4) |
| **Témakör** | Network Access – Spanning Tree Protocol (STP), STP Toolkit |
| **Forrás** | [Day 21 – Spanning Tree Protocol (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) · Day 21 Part 2 – *BPDU Guard and BPDU Filter* · Day 21 Part 3 – *Root Guard* · Day 21 Part 4 – *Loop Guard* (a kiegészítő videók Jeremy [CCNA playlistjében](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) a Day 21 után) |
| **Tanulási cél** | Megismerni az STP port állapotait és időzítőit, a BPDU felépítését, az STP mód, a root bridge, a port cost / port priority beállítását és a VLAN-onkénti terheléselosztást; valamint részletesen az STP Toolkit elemeit: PortFast, BPDU Guard, ErrDisable és helyreállítása, BPDU Filter, Root Guard és Loop Guard. |

> **Part 1 fejezetei:** STP Port States (Blocking, Listening, Learning, Forwarding) · STP Port States Chart · STP Timers (Hello, Forward Delay, Max Age) · STP BPDU (Wireshark) · STP Toolkit – PortFast · BPDU Guard · Root Guard/Loop Guard · STP Configuration – Mode · Root Bridge · STP Load-Balancing · STP Quiz 7 · Port Cost/Priority · STP Quiz 8–10
>
> **Part 2 fejezetei:** PortFast and BPDUs · BPDU Guard – the problem · BPDU Guard – the solution · BPDU Guard configuration · ErrDisable · ErrDisable Recovery · BPDU Filter – the problem · BPDU Filter – the solution
>
> **Part 3 fejezetei:** Root Bridge placement · Root Guard: the problem · Root Guard: the solution · Root Guard: CLI demonstration
>
> **Part 4 fejezetei:** Unidirectional links · Loop Guard – the problem · Loop Guard – the solution · Loop Guard: CLI demonstration · Loop Guard & Root Guard

> 🧪 **Lab:** [Day 21 Lab – Configuring Spanning Tree (STP konfigurálása)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

**1. rész – Spanning Tree Protocol (Part 2)**

1. [STP Port States – Port állapotok](#1-stp-port-states--port-állapotok)
2. [STP Port States Chart – Összefoglaló táblázat](#2-stp-port-states-chart--összefoglaló-táblázat)
3. [STP Timers – Időzítők](#3-stp-timers--időzítők)
4. [STP BPDU (Wireshark) – A BPDU felépítése](#4-stp-bpdu-wireshark--a-bpdu-felépítése)
5. [STP Toolkit – áttekintés](#5-stp-toolkit--áttekintés)
6. [STP Configuration – Mode & Root Bridge – Mód és root bridge](#6-stp-configuration--mode--root-bridge--mód-és-root-bridge)
7. [STP Load-Balancing – Terheléselosztás](#7-stp-load-balancing--terheléselosztás)
8. [STP Configuration – Port Cost/Priority](#8-stp-configuration--port-costpriority)
9. [STP Quiz 7–10 – Gyakorló feladatok (a videó kvízei alapján)](#9-stp-quiz-710--gyakorló-feladatok-a-videó-kvízei-alapján)

**2. rész – PortFast, BPDU Guard, ErrDisable, BPDU Filter**

10. [PortFast and BPDUs – PortFast és a BPDU-k](#10-portfast-and-bpdus--portfast-és-a-bpdu-k)
11. [BPDU Guard – a probléma és a megoldás](#11-bpdu-guard--a-probléma-és-a-megoldás)
12. [BPDU Guard configuration – Konfiguráció](#12-bpdu-guard-configuration--konfiguráció)
13. [ErrDisable & ErrDisable Recovery – Letiltott portok és helyreállításuk](#13-errdisable--errdisable-recovery--letiltott-portok-és-helyreállításuk)
14. [BPDU Filter – a probléma és a megoldás](#14-bpdu-filter--a-probléma-és-a-megoldás)

**3. rész – Root Guard**

15. [Root Bridge placement – Hol legyen a root bridge?](#15-root-bridge-placement--hol-legyen-a-root-bridge)
16. [Root Guard – a probléma és a megoldás](#16-root-guard--a-probléma-és-a-megoldás)
17. [Root Guard: CLI demonstration – Root Guard a gyakorlatban](#17-root-guard-cli-demonstration--root-guard-a-gyakorlatban)

**4. rész – Loop Guard**

18. [Unidirectional links – Egyirányú linkek](#18-unidirectional-links--egyirányú-linkek)
19. [Loop Guard – a probléma és a megoldás](#19-loop-guard--a-probléma-és-a-megoldás)
20. [Loop Guard: CLI demonstration – Loop Guard a gyakorlatban](#20-loop-guard-cli-demonstration--loop-guard-a-gyakorlatban)
21. [Loop Guard & Root Guard – Melyiket hova?](#21-loop-guard--root-guard--melyiket-hova)

**Lezárás**

22. [Network Engineer szempont – STP-védelem a gyakorlatban](#22-network-engineer-szempont--stp-védelem-a-gyakorlatban)
23. [Összefoglalás – CCNA vizsgafókusz](#23-összefoglalás--ccna-vizsgafókusz)
24. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

# 1. rész – Spanning Tree Protocol (Part 2)

## 1. STP Port States – Port állapotok

| Állapot | Típus | Mit csinál? |
|---|---|---|
| **Blocking** | Stabil | A **non-designated** portok állapota. Nem továbbít forgalmat, **nem tanul** MAC-et, BPDU-t **fogad**, de **nem küld**. |
| **Listening** | Átmeneti (15 mp) | Csak designated vagy root port lehet, ami épp blocking → forwarding felé tart. BPDU-t **küld és fogad**, MAC-et **nem tanul**, nem továbbít. |
| **Learning** | Átmeneti (15 mp) | BPDU-t küld/fogad, **MAC-címeket tanul**, de még **nem továbbít** adatforgalmat. |
| **Forwarding** | Stabil | **Root** és **designated** portok. Küld/fogad BPDU-t, tanul, **továbbít**. |
| **Disabled** | – | Adminisztratívan leállított (`shutdown`) port. |

> **Miért kell a learning állapot?** Hogy a port forwardingba váltáskor már legyenek MAC-bejegyzések, és ne kelljen minden frame-et floodolni.

---

## 2. STP Port States Chart – Összefoglaló táblázat

| Állapot | BPDU küld/fogad | MAC tanulás | Adat továbbítás | Stabil/átmeneti |
|---|---|---|---|---|
| Blocking | csak fogad | ❌ | ❌ | Stabil |
| Listening | ✅ / ✅ | ❌ | ❌ | Átmeneti (15 mp) |
| Learning | ✅ / ✅ | ✅ | ❌ | Átmeneti (15 mp) |
| Forwarding | ✅ / ✅ | ✅ | ✅ | Stabil |

```mermaid
flowchart LR
    B["Blocking<br/>(max age: 20 mp)"] --> L["Listening<br/>(forward delay: 15 mp)"]
    L --> LR["Learning<br/>(forward delay: 15 mp)"]
    LR --> F["Forwarding"]
```

---

## 3. STP Timers – Időzítők

| Időzítő | Alapérték | Jelentés |
|---|---|---|
| **Hello** | **2 mp** | Milyen gyakran küldi a root bridge a BPDU-kat |
| **Forward Delay** | **15 mp** | Mennyi ideig van a port **listening**, majd **learning** állapotban |
| **Max Age** | **20 mp** (10 × hello) | Ennyi ideig vár egy port BPDU nélkül, mielőtt változást feltételez |

- **Csak a root bridge** generál BPDU-kat; a többi switch a root portján fogadja, és a **designated** portjain **továbbítja** (az időzítőket is a root határozza meg).
- Ha egy port nem kap BPDU-t **max age** (20 mp) ideig, újraértékeli az STP-t: egy blocking port **listening** állapotba léphet.
- Ha közben újra jön BPDU, a max age időzítő újraindul.

```text
  Blocking → Forwarding átmenet egy közvetett hibánál:
  Max Age (20) + Listening (15) + Learning (15) = akár 50 másodperc!
```

> Ez a lassú konvergencia az egyik oka a **Rapid STP** létezésének (Day 22).

---

## 4. STP BPDU (Wireshark) – A BPDU felépítése

| Cél MAC | Melyik STP? |
|---|---|
| `0180.c200.0000` | Szabványos IEEE STP |
| `0100.0ccc.cccd` | Cisco **PVST+** |

| BPDU mező | Jelentés |
|---|---|
| Protocol Identifier | 0 (STP) |
| Protocol Version | 0 = STP, 2 = RSTP |
| BPDU Type | Configuration BPDU / TCN |
| Flags | Topology Change (TC), TC Acknowledgment |
| **Root Identifier** | A root bridge Bridge ID-ja |
| **Root Path Cost** | A küldő root costja |
| **Bridge Identifier** | A küldő switch Bridge ID-ja |
| **Port Identifier** | A küldő port ID-ja |
| Message Age | A BPDU „kora” (hoponként nő) |
| Max Age / Hello Time / Forward Delay | Időzítők (a root bridge-től) |

---

## 5. STP Toolkit – áttekintés

A fő videó röviden bemutatja az STP Toolkit elemeit; mindegyiket a **2–4. rész** tárgyalja részletesen.

| Funkció | Hová? | Mit csinál? | Részletesen |
|---|---|---|---|
| **PortFast** | Végeszköz felé (access port) | Azonnal forwarding | [10. fejezet](#10-portfast-and-bpdus--portfast-és-a-bpdu-k) |
| **BPDU Guard** | PortFast portok | BPDU esetén **err-disabled** | [11–13. fejezet](#11-bpdu-guard--a-probléma-és-a-megoldás) |
| **BPDU Filter** | PortFast portok | Nem küld BPDU-t | [14. fejezet](#14-bpdu-filter--a-probléma-és-a-megoldás) |
| **Root Guard** | Designated portok (a hálózat széle) | Superior BPDU → **root-inconsistent** | [16–17. fejezet](#16-root-guard--a-probléma-és-a-megoldás) |
| **Loop Guard** | Root / alternate (blokkolt) portok | BPDU-hiány → **loop-inconsistent** | [19–20. fejezet](#19-loop-guard--a-probléma-és-a-megoldás) |

---

## 6. STP Configuration – Mode & Root Bridge – Mód és root bridge

### STP mód

```text
SW1(config)# spanning-tree mode ?
  mst         Multiple spanning tree mode
  pvst        Per-Vlan spanning tree mode
  rapid-pvst  Per-Vlan rapid spanning tree mode
```

| Mód | Jelentés |
|---|---|
| `pvst` | PVST+ (802.1D alapú, Cisco alapértelmezés) |
| `rapid-pvst` | Rapid PVST+ (802.1w alapú, Day 22) |
| `mst` | Multiple Spanning Tree (802.1s) |

### Root bridge beállítása

```text
SW1(config)# spanning-tree vlan 1 root primary
SW2(config)# spanning-tree vlan 1 root secondary
! vagy közvetlenül:
SW1(config)# spanning-tree vlan 1 priority 4096
```

| Parancs | Hatás |
|---|---|
| `root primary` | Priority = **24576**, vagy ha a jelenlegi root priority-je ennél kisebb/egyenlő, akkor **4096-tal kisebb** a jelenlegi rootnál |
| `root secondary` | Priority = **28672** (tartalék root) |
| `priority <érték>` | Közvetlen beállítás, **4096 többszöröse** |

> A `root primary/secondary` egy **makró**: a konfigurációba a kiszámolt `spanning-tree vlan 1 priority …` sor kerül.

---

## 7. STP Load-Balancing – Terheléselosztás

PVST+ mellett **VLAN-onként más** root bridge lehet → a redundáns uplinkek **mindegyike** dolgozik.

```mermaid
flowchart TB
    SW1["SW1<br/>VLAN 10 root (primary)<br/>VLAN 20 secondary"]
    SW2["SW2<br/>VLAN 20 root (primary)<br/>VLAN 10 secondary"]
    SW3["SW3 (access)"]
    SW1 --- SW2
    SW3 -- "VLAN 10: forwarding<br/>VLAN 20: blocking" --- SW1
    SW3 -- "VLAN 20: forwarding<br/>VLAN 10: blocking" --- SW2
```

```text
SW1(config)# spanning-tree vlan 10 root primary
SW1(config)# spanning-tree vlan 20 root secondary
SW2(config)# spanning-tree vlan 20 root primary
SW2(config)# spanning-tree vlan 10 root secondary
```

---

## 8. STP Configuration – Port Cost/Priority

```text
SW3(config)# interface g0/0
SW3(config-if)# spanning-tree vlan 1 cost 200
SW3(config-if)# spanning-tree vlan 1 port-priority 64
```

| Parancs | Hatás |
|---|---|
| `spanning-tree vlan X cost <n>` | A port STP-költsége a VLAN-ban (a root port választást befolyásolja **ezen** a switchen) |
| `spanning-tree vlan X port-priority <n>` | Port priority (0–240, **16 többszöröse**, alap 128) – a **szomszéd** root port választását befolyásolja |

> Emlékezz: a port ID a **szomszéd** switch döntésében számít (Day 20, neighbor Port ID), a cost pedig a **saját** root cost számításban.

---

## 9. STP Quiz 7–10 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok – előbb gondold végig, aztán nyisd ki a megoldást!

### Quiz 7 – Terheléselosztás

SW1 és SW2 a core, SW3 access switch mindkettőhöz bekötve. Azt szeretnéd, hogy a VLAN 10 forgalma SW1 felé, a VLAN 20 forgalma SW2 felé menjen SW3-ról. Mit konfigurálsz?

<details><summary>Megoldás</summary>

```text
SW1(config)# spanning-tree vlan 10 root primary
SW1(config)# spanning-tree vlan 20 root secondary
SW2(config)# spanning-tree vlan 20 root primary
SW2(config)# spanning-tree vlan 10 root secondary
```

Így SW3 root portja VLAN 10-ben SW1, VLAN 20-ban SW2 felé lesz; a másik uplink az adott VLAN-ban blokkol.

</details>

### Quiz 8 – Időzítők

Egy blocking port a hálózat közvetett hibája miatt (nem a saját linkje szakad meg) nem kap több BPDU-t. Mennyi idő múlva kezd adatot továbbítani?

<details><summary>Megoldás</summary>

**50 mp:** max age 20 mp (vár a BPDU-ra) → listening 15 mp → learning 15 mp → forwarding.

</details>

### Quiz 9 – Port állapotok

Melyik állapotban tanul MAC-címet a port, de még nem továbbít adatot? És melyikben fogad BPDU-t, de nem küld?

<details><summary>Megoldás</summary>

- **Learning:** tanul, de nem továbbít.
- **Blocking:** fogad BPDU-t, de nem küld.

</details>

### Quiz 10 – Konfiguráció

Az irodai access portokra (Gi0/1–24) végeszközök csatlakoznak. Hogyan éred el, hogy azonnal forwardingba lépjenek, de ha valaki switchet köt be, a port leálljon?

<details><summary>Megoldás</summary>

```text
SW1(config)# interface range g0/1 - 24
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# spanning-tree bpduguard enable
```

(Vagy globálisan: `spanning-tree portfast default` + `spanning-tree portfast bpduguard default`.)

</details>

---

# 2. rész – PortFast, BPDU Guard, ErrDisable, BPDU Filter

## 10. PortFast and BPDUs – PortFast és a BPDU-k

A **PortFast** a végeszközök felé néző portokat **azonnal forwarding** állapotba teszi (kihagyja a 30 mp listening + learning időt), hiszen egy PC nem okozhat hurkot.

```text
SW1(config-if)# spanning-tree portfast              ← egy interfészen
SW1(config)# spanning-tree portfast default         ← minden access porton
SW1(config-if)# spanning-tree portfast trunk        ← trunk porton (pl. hypervisor felé)
SW1(config-if)# spanning-tree portfast disable      ← egy portról levenni (ha globálisan be van kapcsolva)
```

| Fontos tudnivaló | Részlet |
|---|---|
| A PortFast port **továbbra is küld BPDU-t** | 2 mp-enként, a végeszköz felé is |
| Ha a PortFast port **BPDU-t kap** | **Elveszti a PortFast státuszát**, és normál STP portként viselkedik |
| Ez elég védelem? | **Nem**: a bekötött switch ettől még megváltoztathatja a topológiát, akár root is lehet → ezért kell a **BPDU Guard** |

---

## 11. BPDU Guard – a probléma és a megoldás

### A probléma

Egy felhasználó a fali aljzatba (PortFast access port) **saját switchet** köt be, és azt két porttal is a hálózatba kapcsolja, vagy a switch kisebb Bridge ID-jú, mint a root. Következmény:

- **hurok** keletkezhet, mielőtt az STP reagálna,
- az STP-topológia **megváltozik** (akár új root bridge),
- a hálózat egy része kieshet.

```mermaid
flowchart LR
    CORE["SW1 (core, root)"] --- ACC["SW2 (access)"]
    ACC -- "Gi0/5 PortFast" --- ROGUE["Jogosulatlan switch<br/>(BPDU-t küld!)"]
    ROGUE --- PC["PC"]
```

### A megoldás

A **BPDU Guard** a PortFast porton figyeli a BPDU-kat: ha **bármilyen BPDU** érkezik, a portot azonnal **err-disabled** állapotba teszi (leállítja).

> **Logika:** egy végeszköz felé néző porton **soha** nem szabadna BPDU-t kapni – ha mégis, ott switch van, ami nem oda való.

---

## 12. BPDU Guard configuration – Konfiguráció

```text
! 1. módszer – interfészenként
SW2(config)# interface g0/5
SW2(config-if)# spanning-tree bpduguard enable

! 2. módszer – globálisan, minden PortFast porton
SW2(config)# spanning-tree portfast bpduguard default

! egy portról levenni (ha globálisan be van kapcsolva)
SW2(config-if)# spanning-tree bpduguard disable
```

| Parancs | Hatókör |
|---|---|
| `spanning-tree bpduguard enable` (interfész) | Az adott porton, **PortFast-tól függetlenül** |
| `spanning-tree portfast bpduguard default` (globális) | Minden **PortFast** porton |

Amikor BPDU érkezik:

```text
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi0/5 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Gi0/5, putting Gi0/5 in err-disable state
%LINK-3-UPDOWN: Interface GigabitEthernet0/5, changed state to down
```

---

## 13. ErrDisable & ErrDisable Recovery – Letiltott portok és helyreállításuk

### ErrDisable

Az **err-disabled** állapot azt jelenti, hogy a switch egy hiba vagy biztonsági esemény miatt **automatikusan leállította** a portot.

```text
SW2# show interfaces status
Port      Name   Status       Vlan  Duplex  Speed Type
Gi0/5            err-disabled 1     auto    auto  RJ45
```

| Tipikus ok (cause) | Mi váltja ki? |
|---|---|
| `bpduguard` | BPDU Guard porton BPDU érkezett |
| `psecure-violation` | Port Security megsértése (Day 49) |
| `dhcp-rate-limit` | DHCP Snooping rate limit (Day 50) |
| `arp-inspection` | Dynamic ARP Inspection (Day 51) |

### Kézi helyreállítás

1. **Szüntesd meg az okot** (pl. húzd ki a jogosulatlan switchet) – különben a port azonnal újra leáll.
2. `shutdown` → `no shutdown` az interfészen.

```text
SW2(config)# interface g0/5
SW2(config-if)# shutdown
SW2(config-if)# no shutdown
```

### ErrDisable Recovery – automatikus helyreállítás

```text
SW2(config)# errdisable recovery cause bpduguard
SW2(config)# errdisable recovery interval 180
SW2# show errdisable recovery
ErrDisable Reason            Timer Status
-----------------            --------------
bpduguard                    Enabled
psecure-violation            Disabled
...
Timer interval: 180 seconds

Interfaces that will be enabled at the next timeout:
Interface       Errdisable reason       Time left(sec)
---------       -----------------       --------------
Gi0/5                  bpduguard           163
```

| Parancs | Hatás |
|---|---|
| `errdisable recovery cause <ok>` | Az adott okból leállított portok automatikus visszakapcsolása (alapból **minden ok ki van kapcsolva**) |
| `errdisable recovery interval <mp>` | Mennyi idő után (alap: **300 mp**) – ez minden okra közös |

> Ha az ok továbbra is fennáll, a port a visszakapcsolás után **újra** err-disabled lesz.

---

## 14. BPDU Filter – a probléma és a megoldás

### A probléma

A PortFast port **2 mp-enként BPDU-t küld** a végeszköz felé. Ez felesleges (a PC nem használja), és egy támadó a BPDU-kból információt szerezhet a hálózat STP-topológiájáról.

### A megoldás – BPDU Filter

A **BPDU Filter** megakadályozza, hogy a port BPDU-t küldjön. Kétféleképpen konfigurálható, és **eltérően működnek**:

| Konfiguráció | Parancs | Működés |
|---|---|---|
| **Globális** | `spanning-tree portfast bpdufilter default` | Minden **PortFast** porton: link up után néhány BPDU-t még küld, aztán **abbahagyja**. Ha a port **BPDU-t kap**, elveszíti a PortFast és a BPDU Filter státuszt, és **normál STP portként** működik tovább → **biztonságosabb** |
| **Interfész** | `spanning-tree bpdufilter enable` | **Feltétel nélkül**: nem küld BPDU-t, és a beérkező BPDU-kat is **figyelmen kívül hagyja** → gyakorlatilag **kikapcsolja az STP-t** a porton → **veszélyes**, hurkot okozhat |

> ⚠️ Az interfész-szintű BPDU Filter mellett a **BPDU Guard sem működik** (hiszen a BPDU-kat eldobja). Jeremy ajánlása: access portokon **PortFast + BPDU Guard**; BPDU Filtert csak indokolt esetben, inkább globálisan.

---

# 3. rész – Root Guard

## 15. Root Bridge placement – Hol legyen a root bridge?

A root bridge helye meghatározza a forgalom útját: minden switch a root felé vezető úton továbbít, a többi linket blokkolja.

| Rossz elhelyezés | Jó elhelyezés |
|---|---|
| Egy **access** switch (vagy egy régi, gyenge switch – legkisebb MAC) a root | A **core / distribution** switch a root, mellette egy **secondary** |
| A forgalom **kerülőutakon** halad, szűk linkeken torlódik | A forgalom **optimális** utakon halad |

```text
  Rossz:                               Jó:
        Core1     Core2                      Core1 (root)   Core2 (secondary)
          \       /                            /    \        /    \
         ACC1  ACC2 (root!)                 ACC1        ACC2
  → ACC1 forgalma ACC2-n át kerül        → minden access a core-on át
```

> Ezért kell a root bridge-et **kézzel** beállítani (`root primary/secondary`, 6. fejezet).

---

## 16. Root Guard – a probléma és a megoldás

### A probléma

Ha a hálózatod egy **nem általad kezelt** hálózathoz kapcsolódik (pl. szolgáltató, másik cég, ügyfél switchei), ott valaki beállíthat **kisebb Bridge ID-t**, mint a te rootod. Ekkor az ő switche lesz a **root bridge** a te hálózatodban is → a topológia megváltozik, a forgalom rossz irányba megy, akár kiesés is lehet.

```mermaid
flowchart LR
    subgraph SAJAT["Saját hálózat"]
        C1["Core1 (root, 4096)"] --- D1["SW2"]
    end
    subgraph IDEGEN["Idegen hálózat"]
        X["SWX (priority 0!)<br/>superior BPDU"]
    end
    D1 -- "Gi0/1 – Root Guard" --- X
```

### A megoldás – Root Guard

A **Root Guard** egy **designated** porton gondoskodik róla, hogy a port **soha ne váljon root porttá**:

- Ha a porton **superior BPDU** (jobb, azaz kisebb root Bridge ID-t hirdető BPDU) érkezik, a port **broken / root-inconsistent** állapotba kerül → nem továbbít (gyakorlatilag blokkol).
- **Nem** err-disabled! Ha a superior BPDU-k megszűnnek (max age után), a port **automatikusan** helyreáll, és újra listening → learning → forwarding lesz.

| | BPDU Guard | Root Guard |
|---|---|---|
| Kiváltó ok | **Bármilyen** BPDU | Csak **superior** BPDU |
| Állapot | err-disabled | root-inconsistent (broken) |
| Helyreállás | Kézi / errdisable recovery | **Automatikus** |
| Hová? | Végeszköz felé | Más (nem saját) switch felé |

---

## 17. Root Guard: CLI demonstration – Root Guard a gyakorlatban

```text
SW2(config)# interface g0/1
SW2(config-if)# spanning-tree guard root
%SPANTREE-2-ROOTGUARD_CONFIG_CHANGE: Root guard enabling on port GigabitEthernet0/1.
```

Ha a túloldalon valaki superior BPDU-t kezd küldeni:

```text
%SPANTREE-2-ROOTGUARD_BLOCK: Root guard blocking port GigabitEthernet0/1 on VLAN0001.

SW2# show spanning-tree
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- ------------------
Gi0/0               Root FWD 4         128.1    P2p
Gi0/1               Desg BKN*4         128.2    P2p *ROOT_Inc

SW2# show spanning-tree inconsistentports
Name                 Interface                Inconsistency
-------------------- ------------------------ ------------------
VLAN0001             GigabitEthernet0/1       Root Inconsistent
```

Ha a superior BPDU-k megszűnnek:

```text
%SPANTREE-2-ROOTGUARD_UNBLOCK: Root guard unblocking port GigabitEthernet0/1 on VLAN0001.
```

| Kimenet | Jelentés |
|---|---|
| `BKN*` | Broken állapot |
| `*ROOT_Inc` | Root-inconsistent (Root Guard miatt) |

---

# 4. rész – Loop Guard

## 18. Unidirectional links – Egyirányú linkek

Az **egyirányú (unidirectional) link** olyan hiba, amikor a link **fizikailag up**, de a forgalom **csak az egyik irányba** halad. Tipikus ok: optikai kábelnél az egyik szál (TX vagy RX) megsérül, vagy hibás a transceiver.

```text
   SW1 Gi0/1 ──────── TX → RX ────────► SW3 Gi0/1     (működik)
   SW1 Gi0/1 ◄─────── RX ← TX ──X────── SW3 Gi0/1     (szakadt szál)
   → SW3 felől semmi nem jut át, de mindkét port "up"
```

---

## 19. Loop Guard – a probléma és a megoldás

### A probléma

Ha egy **blokkoló** (non-designated / alternate) port egyirányú link miatt **nem kap többé BPDU-t** a designated porttól:

1. A max age (20 mp) lejár.
2. A port azt hiszi, nincs ott senki → **designated** lesz, és listening → learning → **forwarding** állapotba lép.
3. A túloldal designated portja is forwardingol → **hurok** (broadcast storm).

```mermaid
flowchart LR
    A["Designated port (FWD)<br/>küldi a BPDU-t"] -- "BPDU elvész<br/>(egyirányú link)" --x B["Blokkoló port<br/>20 mp után → FORWARDING"]
    B --> C["L2 hurok!"]
```

### A megoldás – Loop Guard

A **Loop Guard** a **root** és **non-designated (alternate)** portokon: ha a port **nem kap BPDU-t**, nem lesz belőle designated/forwarding, hanem **loop-inconsistent** (broken) állapotba kerül.

- Ha a BPDU-k **újra megérkeznek**, a port **automatikusan** helyreáll.
- Nem err-disabled.

---

## 20. Loop Guard: CLI demonstration – Loop Guard a gyakorlatban

```text
! interfészen
SW3(config)# interface g0/1
SW3(config-if)# spanning-tree guard loop

! globálisan (minden point-to-point porton)
SW3(config)# spanning-tree loopguard default
```

Ha a BPDU-k elmaradnak:

```text
%SPANTREE-2-LOOPGUARD_BLOCK: Loop guard blocking port GigabitEthernet0/1 on VLAN0001.

SW3# show spanning-tree
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- ------------------
Gi0/0               Root FWD 4         128.1    P2p
Gi0/1               Desg BKN*4         128.2    P2p *LOOP_Inc
```

BPDU-k visszatérésekor:

```text
%SPANTREE-2-LOOPGUARD_UNBLOCK: Loop guard unblocking port GigabitEthernet0/1 on VLAN0001.
```

---

## 21. Loop Guard & Root Guard – Melyiket hova?

| | Root Guard | Loop Guard |
|---|---|---|
| Parancs | `spanning-tree guard root` | `spanning-tree guard loop` |
| Védett port szerep | **Designated** | **Root** és **alternate / non-designated** |
| Kiváltó ok | **Superior** BPDU érkezik | **Nem érkezik** BPDU |
| Állapot | root-inconsistent (`*ROOT_Inc`) | loop-inconsistent (`*LOOP_Inc`) |
| Helyreállás | Automatikus | Automatikus |

- A kettő **ugyanazon a porton nem** használható együtt: mindkettő a `spanning-tree guard` parancs, az egyik beállítása **felülírja** a másikat.
- Érthető is: Root Guard ott kell, ahol a port **sosem** lehet root port; Loop Guard ott, ahol a port root vagy blokkoló.

```mermaid
flowchart TB
    CORE["Core (root)"]
    DIST["Distribution"]
    ACC["Access switch"]
    PC["PC"]
    EXT["Idegen switch"]
    CORE -- "Root Guard a core oldalon (designated)" --- DIST
    DIST -- "Loop Guard az access uplinkjén (root/alternate)" --- ACC
    ACC -- "PortFast + BPDU Guard" --- PC
    CORE -- "Root Guard" --- EXT
```

---

# Lezárás

## 22. Network Engineer szempont – STP-védelem a gyakorlatban

- Minden **access** portra: **PortFast + BPDU Guard** – ez az egyik leggyakoribb vállalati alapbeállítás (`spanning-tree portfast default` + `spanning-tree portfast bpduguard default`).
- A root bridge-et és a secondaryt **mindig** kézzel állítsd (core/distribution), VLAN-onként a terheléselosztáshoz.
- **Root Guard** a hálózat széle felé és a core/distribution designated portjain az access felé; **Loop Guard** a redundáns uplinkek blokkolt/root portjain (optikánál különösen).
- **Errdisable recovery**-t érdemes bekapcsolni (pl. 300 mp), de a logokat figyeld: ha egy port folyamatosan leáll–feláll, keresd meg az okát.
- Interfész-szintű **BPDU Filter**-t kerüld – csendben kikapcsolja az STP-t.
- Új hálózatban használj **Rapid PVST+**-t (Day 22).

Hasznos ellenőrző parancsok:

```text
show spanning-tree                          ← szerepek, állapotok (BKN*, ROOT_Inc, LOOP_Inc)
show spanning-tree summary                  ← mód, PortFast / BPDU Guard / Filter / Loop Guard alapértékek
show spanning-tree interface g0/2 detail    ← PortFast, BPDU-számlálók, guard
show spanning-tree inconsistentports        ← root- / loop-inconsistent portok
show interfaces status err-disabled         ← leállított portok és okuk
show errdisable recovery                    ← automatikus visszaállítás
```

---

## 23. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Blocking / Listening / Learning / Forwarding | Stabil / 15 mp / 15 mp / stabil |
| Hello / Forward Delay / Max Age | 2 / 15 / 20 mp |
| BPDU cél MAC | STP: 0180.c200.0000 · PVST+: 0100.0ccc.cccd |
| `root primary` / `secondary` | 24576 (vagy root − 4096) / 28672 |
| Port priority | 0–240, 16-os lépés, alap 128 |
| Load balancing | VLAN-onként más root (PVST+) |
| PortFast | Azonnal forwarding; BPDU-t küld; BPDU fogadásakor elveszti a PortFast státuszt |
| BPDU Guard | Bármilyen BPDU → **err-disabled** |
| ErrDisable recovery | `errdisable recovery cause …`, `interval` (alap 300 mp) |
| BPDU Filter globális | PortFast portokon nem küld BPDU-t; BPDU fogadásakor normál STP port |
| BPDU Filter interfész | Nem küld és **figyelmen kívül hagy** → STP kikapcsolva (veszélyes) |
| Root Guard | Designated porton: **superior BPDU** → root-inconsistent, automatikus helyreállás |
| Loop Guard | Root/alternate porton: **BPDU-hiány** → loop-inconsistent, automatikus helyreállás |
| Root Guard + Loop Guard | Egy porton nem használhatók együtt |

### Legfontosabb megjegyzendő ismeretek

- Port állapotok: **Blocking → Listening → Learning → Forwarding**; időzítők **2 / 15 / 20** mp.
- Access portokra **PortFast + BPDU Guard**; a BPDU Guard **err-disabled** állapotba tesz, ami kézzel vagy **errdisable recovery**-vel állítható vissza.
- A **BPDU Filter** interfész-szinten kikapcsolja az STP-t – kerülendő.
- **Root Guard:** védi a root helyét (superior BPDU ellen). **Loop Guard:** véd az egyirányú link okozta hurok ellen (BPDU-hiány ellen). Mindkettő automatikusan helyreáll.
- A root bridge-et kézzel állítsd: `spanning-tree vlan X root primary` / `priority`.

> **Kapcsolódó későbbi tananyag:** Day 22 – Rapid STP (gyors konvergencia, alternate/backup port) · Day 23 – EtherChannel · Day 48–51 – Security (err-disabled, Port Security, DHCP Snooping, DAI) · Day 52 – LAN Architectures.

> 🧪 **Gyakorold:** [Day 21 Lab – Configuring Spanning Tree (STP konfigurálása)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik STP port állapotban tanul a port MAC-címeket, de még nem továbbít adatforgalmat?
- A) Blocking
- B) Listening
- C) Learning
- D) Forwarding

<details><summary>Megoldás</summary>

**C) Learning.**

</details>

**2.** Jelenleg a root bridge priority-je 24576. Milyen priority-t állít be a `spanning-tree vlan 1 root primary` egy másik switchen?
- A) 24576
- B) 28672
- C) 20480
- D) 4096

<details><summary>Megoldás</summary>

**C) 20480** – ha a jelenlegi root priority-je ≤ 24576, a parancs **4096-tal kisebb** értéket állít: 24576 − 4096 = 20480.

</details>

**3.** Egy PortFast porton (BPDU Guard nélkül) BPDU érkezik. Mi történik?
- A) A port err-disabled lesz
- B) A port elveszti a PortFast státuszát, és normál STP portként működik
- C) A switch eldobja a BPDU-t, a port PortFast marad
- D) A port root port lesz

<details><summary>Megoldás</summary>

**B)** – a PortFast port BPDU fogadásakor normál STP portként viselkedik. Err-disabled csak **BPDU Guard** mellett lesz.

</details>

**4.** Egy BPDU Guard miatt leállt portot szeretnél 3 perc múlva automatikusan visszakapcsolni. Melyik parancsok kellenek?
- A) `spanning-tree bpduguard recovery 180`
- B) `errdisable recovery cause bpduguard` és `errdisable recovery interval 180`
- C) `no spanning-tree bpduguard` és `shutdown`
- D) `spanning-tree portfast bpdufilter default`

<details><summary>Megoldás</summary>

**B)** – az errdisable recovery okonként kapcsolható be, az intervallum (alap 300 mp) közös.

</details>

**5.** Mi a különbség a globális (`spanning-tree portfast bpdufilter default`) és az interfész-szintű (`spanning-tree bpdufilter enable`) BPDU Filter között?
- A) Nincs különbség
- B) A globális BPDU fogadásakor visszaáll normál STP-re; az interfész-szintű a beérkező BPDU-kat is figyelmen kívül hagyja
- C) Az interfész-szintű err-disabled állapotba tesz
- D) A globális kikapcsolja az STP-t az összes porton

<details><summary>Megoldás</summary>

**B)** – az interfész-szintű BPDU Filter gyakorlatilag kikapcsolja az STP-t a porton, ezért veszélyes.

</details>

**6.** Melyik funkció akadályozza meg, hogy egy idegen, kisebb Bridge ID-jú switch átvegye a root bridge szerepet, és mi lesz a port állapota?
- A) BPDU Guard – err-disabled
- B) Loop Guard – loop-inconsistent
- C) Root Guard – root-inconsistent (broken)
- D) PortFast – forwarding

<details><summary>Megoldás</summary>

**C)** – a Root Guard superior BPDU esetén root-inconsistent állapotba teszi a portot, és automatikusan helyreáll, ha a superior BPDU-k megszűnnek.

</details>

**7.** Egy optikai uplink egyik szála megszakad, és a blokkoló port nem kap több BPDU-t. Melyik funkció akadályozza meg, hogy a port forwardingba váltson és hurok alakuljon ki?
- A) Root Guard
- B) Loop Guard
- C) BPDU Filter
- D) PortFast

<details><summary>Megoldás</summary>

**B) Loop Guard** – BPDU-hiány esetén loop-inconsistent állapotba teszi a root/alternate portot.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

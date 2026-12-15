# Day 21 – Spanning Tree Protocol, Part 2 (Feszítőfa-protokoll, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 21 |
| **Témakör** | Network Access – Spanning Tree Protocol (STP) |
| **Forrás** | [Day 21 – Spanning Tree Protocol (Part 2)](https://www.youtube.com/watch?v=nWpldCc8msY) |
| **Tanulási cél** | Megismerni az STP port állapotait (blocking, listening, learning, forwarding) és időzítőit (hello, forward delay, max age), a BPDU felépítését, az STP toolkit elemeit (PortFast, BPDU Guard, Root Guard, Loop Guard), valamint az STP mód, a root bridge, a port cost / port priority beállítását és a VLAN-onkénti terheléselosztást. |

> **Videó fejezetei:** Introduction · Things we'll cover · STP Port States (Blocking, Listening, Learning, Forwarding) · STP Port States Chart · STP Timers (Hello, Forward Delay, Max Age) · STP BPDU (Wireshark) · STP Toolkit – PortFast · BPDU Guard · Root Guard/Loop Guard · STP Configuration – Mode · Root Bridge · STP Load-Balancing · STP Quiz 7 · Port Cost/Priority · Things we covered · STP Quiz 8–10

---

## Tartalom

1. [STP Port States – Port állapotok](#1-stp-port-states--port-állapotok)
2. [STP Port States Chart – Összefoglaló táblázat](#2-stp-port-states-chart--összefoglaló-táblázat)
3. [STP Timers – Időzítők](#3-stp-timers--időzítők)
4. [STP BPDU (Wireshark) – A BPDU felépítése](#4-stp-bpdu-wireshark--a-bpdu-felépítése)
5. [STP Toolkit – PortFast](#5-stp-toolkit--portfast)
6. [STP Toolkit – BPDU Guard](#6-stp-toolkit--bpdu-guard)
7. [STP Toolkit – Root Guard / Loop Guard](#7-stp-toolkit--root-guard--loop-guard)
8. [STP Configuration – Mode & Root Bridge – Mód és root bridge](#8-stp-configuration--mode--root-bridge--mód-és-root-bridge)
9. [STP Load-Balancing – Terheléselosztás](#9-stp-load-balancing--terheléselosztás)
10. [STP Configuration – Port Cost/Priority](#10-stp-configuration--port-costpriority)
11. [STP Quiz 7–10 – Gyakorló feladatok (a videó kvízei alapján)](#11-stp-quiz-710--gyakorló-feladatok-a-videó-kvízei-alapján)
12. [Network Engineer szempont – STP-védelem a gyakorlatban](#12-network-engineer-szempont--stp-védelem-a-gyakorlatban)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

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

### Hogyan működnek?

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

> PVST+ esetén a BPDU-k (az extended system ID-n keresztül) VLAN-onként külön mennek a trunkön.

---

## 5. STP Toolkit – PortFast

A végeszközök (PC, nyomtató) felé néző access portoknak nem kell 30 mp-et (listening + learning) várniuk – nem okozhatnak hurkot.

```text
SW1(config)# interface g0/2
SW1(config-if)# spanning-tree portfast
%Warning: portfast should only be enabled on ports connected to a single
 host. Connecting hubs, concentrators, switches, bridges, etc... to this
 interface  when portfast is enabled, can cause temporary bridging loops.
 Use with CAUTION
```

| Parancs | Hatás |
|---|---|
| `spanning-tree portfast` (interfész) | A port **azonnal forwarding** állapotba lép |
| `spanning-tree portfast default` (globális) | Minden **access** porton bekapcsolja |
| `spanning-tree portfast trunk` | Trunk porton (pl. szerver/hypervisor felé) |

> ⚠️ **Csak végeszköz felé!** Switch felé bekapcsolva hurkot okozhat.

---

## 6. STP Toolkit – BPDU Guard

Ha egy PortFast porton (ahol csak végeszköz lehet) **BPDU érkezik** – valaki switchet kötött be –, a **BPDU Guard** a portot **err-disabled** állapotba teszi.

```text
SW1(config-if)# spanning-tree bpduguard enable            ← interfészen
SW1(config)# spanning-tree portfast bpduguard default     ← minden PortFast porton
```

```text
%SPANTREE-2-BLOCK_BPDUGUARD: Received BPDU on port Gi0/2 with BPDU Guard enabled. Disabling port.
%PM-4-ERR_DISABLE: bpduguard error detected on Gi0/2, putting Gi0/2 in err-disable state
```

| Visszaállítás | Hogyan? |
|---|---|
| Kézi | `shutdown` → `no shutdown` (miután megszüntetted az okot) |
| Automatikus | `errdisable recovery cause bpduguard` (+ `errdisable recovery interval <mp>`, alap 300 mp) |

---

## 7. STP Toolkit – Root Guard / Loop Guard

| Funkció | Parancs | Működés |
|---|---|---|
| **Root Guard** | `spanning-tree guard root` | Ha a porton **superior BPDU** érkezik (valaki root akar lenni), a port **root-inconsistent** (broken) állapotba kerül – így a **root bridge helye védett**. Megszűnéskor magától helyreáll. |
| **Loop Guard** | `spanning-tree guard loop` | Ha egy root/alternate port **nem kap BPDU-t** (pl. egyirányú link hiba), nem vált forwardingba, hanem **loop-inconsistent** állapotba kerül – így nem alakul ki hurok. |

> **Root Guard:** a hálózat széle felé (más cég, ügyfél switchei) – **Loop Guard:** a switchek közötti, blokkolt/alternate portokon.

---

## 8. STP Configuration – Mode & Root Bridge – Mód és root bridge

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

## 9. STP Load-Balancing – Terheléselosztás

PVST+ mellett **VLAN-onként más** root bridge lehet → a redundáns uplinkek **mindegyike** dolgozik (az egyik VLAN-nál az egyik, a másiknál a másik link blokkol).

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

## 10. STP Configuration – Port Cost/Priority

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

## 11. STP Quiz 7–10 – Gyakorló feladatok (a videó kvízei alapján)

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

## 12. Network Engineer szempont – STP-védelem a gyakorlatban

- Minden **access** portra: **PortFast + BPDU Guard** – ez az egyik leggyakoribb vállalati alapbeállítás.
- A root bridge-et és a secondaryt **mindig** kézzel állítsd (a core/distribution switchekre), VLAN-onként a terheléselosztáshoz.
- A hálózat széle felé (pl. ügyfél switch) **Root Guard**, a switchek közötti linkeken **Loop Guard** (vagy UDLD).
- Új hálózatban használj **Rapid PVST+**-t (`spanning-tree mode rapid-pvst`) a gyors konvergencia miatt (Day 22).
- Err-disabled portnál először keresd meg az **okot** (`show interfaces status err-disabled`), csak utána kapcsold vissza.

Hasznos ellenőrző parancsok:

```text
show spanning-tree                          ← szerepek, állapotok, időzítők
show spanning-tree summary                  ← mód, PortFast/BPDU Guard alapértékek
show spanning-tree interface g0/2 detail    ← PortFast, BPDU-számlálók
show interfaces status err-disabled         ← leállított portok
show errdisable recovery                    ← automatikus visszaállítás
```

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Blocking | Stabil, csak BPDU-t fogad |
| Listening | 15 mp, BPDU küld/fogad, nincs tanulás |
| Learning | 15 mp, MAC tanulás, nincs továbbítás |
| Forwarding | Stabil, minden működik |
| Hello / Forward Delay / Max Age | 2 / 15 / 20 mp |
| BPDU cél MAC | STP: 0180.c200.0000 · PVST+: 0100.0ccc.cccd |
| PortFast | Azonnal forwarding, csak végeszköz felé |
| BPDU Guard | BPDU esetén err-disabled |
| Root Guard | Superior BPDU → root-inconsistent |
| Loop Guard | BPDU hiány → loop-inconsistent |
| `root primary` / `secondary` | 24576 (vagy root − 4096) / 28672 |
| Port priority | 0–240, 16-os lépés, alap 128 |
| Load balancing | VLAN-onként más root (PVST+) |

### Legfontosabb megjegyzendő ismeretek

- Port állapotok sorrendje: **Blocking → Listening → Learning → Forwarding** (az átmenetiek 15-15 mp).
- Időzítők: **hello 2, forward delay 15, max age 20** mp; csak a **root** generál BPDU-t.
- **PortFast + BPDU Guard** az access portokon; Root Guard és Loop Guard a védelemre.
- A root bridge-et kézzel állítsd: `spanning-tree vlan X root primary` / `priority`.
- PVST+ mellett VLAN-onkénti root = **terheléselosztás**.

> **Kapcsolódó későbbi tananyag:** Day 22 – Rapid STP (gyors konvergencia, alternate/backup port) · Day 23 – EtherChannel · Day 48–51 – Security (err-disabled, port security) · Day 52 – LAN Architectures.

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

**2.** Mennyi az alapértelmezett forward delay időzítő?
- A) 2 mp
- B) 15 mp
- C) 20 mp
- D) 30 mp

<details><summary>Megoldás</summary>

**B) 15 mp** – ennyi a listening és ennyi a learning állapot is.

</details>

**3.** Egy PortFast + BPDU Guard porton BPDU érkezik. Mi történik?
- A) A port blocking állapotba kerül
- B) A port err-disabled lesz
- C) A port root port lesz
- D) A switch figyelmen kívül hagyja a BPDU-t

<details><summary>Megoldás</summary>

**B)** – a BPDU Guard err-disabled állapotba teszi a portot.

</details>

**4.** Jelenleg a root bridge priority-je 24576. Milyen priority-t állít be a `spanning-tree vlan 1 root primary` egy másik switchen?
- A) 24576
- B) 28672
- C) 20480
- D) 4096

<details><summary>Megoldás</summary>

**C) 20480** – ha a jelenlegi root priority-je ≤ 24576, a parancs **4096-tal kisebb** értéket állít: 24576 − 4096 = 20480.

</details>

**5.** Melyik funkció akadályozza meg, hogy egy nem kívánt switch átvegye a root bridge szerepet?
- A) PortFast
- B) BPDU Filter
- C) Loop Guard
- D) Root Guard

<details><summary>Megoldás</summary>

**D) Root Guard** – superior BPDU esetén root-inconsistent állapotba teszi a portot.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

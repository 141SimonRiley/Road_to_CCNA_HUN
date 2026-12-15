# Day 20 – Spanning Tree Protocol, Part 1 (Feszítőfa-protokoll, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 20 |
| **Témakör** | Network Access – Spanning Tree Protocol (STP) |
| **Forrás** | [Day 20 – Spanning Tree Protocol (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, miért kell redundancia és miért okoz a redundáns L2 hálózat hurkot (broadcast storm, MAC flapping), hogyan előzi meg ezt az STP, hogyan választja ki a root bridge-et (Bridge ID, priority, extended system ID), a root portokat (root cost, neighbor bridge ID, neighbor port ID), a designated és a non-designated (blocking) portokat. |

> **Videó fejezetei:** Introduction · Things we'll cover · Network Redundancy · Layer 2 Loops (Broadcast Storms) · STP Intro · Hubs, bridges, and switches · STP Demonstration · STP BPDUs, Root Bridge election · PVST, Extended System ID · STP Quiz 1–2 (Root Bridge) · Root Port selection (Root Cost, Neighbor Bridge ID, Neighbor Port ID) · STP Quiz 3–4 · Blocking Ports · Non-Designated Port selection · STP Process Summary · STP Quiz 5–6

> 🧪 **Lab:** [Day 20 Lab – Analyzing STP (Az STP elemzése)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Network Redundancy – Hálózati redundancia](#1-network-redundancy--hálózati-redundancia)
2. [Layer 2 Loops (Broadcast Storms) – L2 hurkok](#2-layer-2-loops-broadcast-storms--l2-hurkok)
3. [STP Intro – Mi az STP?](#3-stp-intro--mi-az-stp)
4. [STP BPDUs, Root Bridge election – A root bridge kiválasztása](#4-stp-bpdus-root-bridge-election--a-root-bridge-kiválasztása)
5. [PVST, Extended System ID – VLAN-onkénti STP](#5-pvst-extended-system-id--vlan-onkénti-stp)
6. [Root Port selection – Root port kiválasztása](#6-root-port-selection--root-port-kiválasztása)
7. [Blocking Ports / Non-Designated Port selection – Melyik port blokkol?](#7-blocking-ports--non-designated-port-selection--melyik-port-blokkol)
8. [STP Process Summary – Az STP lépései](#8-stp-process-summary--az-stp-lépései)
9. [STP Quiz 1–6 – Gyakorló feladatok (a videó kvízei alapján)](#9-stp-quiz-16--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Root bridge tervezés](#10-network-engineer-szempont--root-bridge-tervezés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Network Redundancy – Hálózati redundancia

A modern hálózatoktól elvárt a folyamatos működés. A **redundancia** azt jelenti, hogy nincs **single point of failure** (egyetlen meghibásodási pont): ha egy eszköz, kábel vagy interfész kiesik, a forgalom egy **másik úton** halad tovább.

```mermaid
flowchart TB
    R1(("R1")) --- SW1["SW1"]
    R2(("R2")) --- SW2["SW2"]
    SW1 --- SW2
    SW1 --- SW3["SW3"]
    SW2 --- SW3
    SW3 --- PC["PC1"]
```

Redundáns elemek: több router, több uplink, switchek közötti körkörös kapcsolatok. **Probléma:** L2 szinten a körök **hurkot** okoznak.

---

## 2. Layer 2 Loops (Broadcast Storms) – L2 hurkok

Az **Ethernet-fejlécben nincs TTL** mező (az IP-fejlécben van, Day 10). Egy körbe küldött frame ezért **örökké** keringhet.

| Jelenség | Magyarázat |
|---|---|
| **Broadcast storm** | Egy broadcast (pl. ARP Request) minden switch floodolja → a hurokban sokszorozódik, végül **leterheli a linkeket és a CPU-t** |
| **MAC address flapping** | Ugyanaz a forrás-MAC különböző portokon érkezik → a switch MAC-táblája folyamatosan változik |
| Egyéb | Unknown unicast frame-ek is hurokba kerülnek |

```text
  PC1 ARP Request ──► SW1 ──► SW2 ──► SW3 ──► SW1 ──► SW2 ...
                       │                        ▲
                       └────────────────────────┘
                       (a frame örökké kering és sokszorozódik)
```

---

## 3. STP Intro – Mi az STP?

### Definíció

A **Spanning Tree Protocol (STP, IEEE 802.1D)** a redundáns L2 hálózatban bizonyos portokat **blokkoló (blocking)** állapotba tesz, így **logikailag hurokmentes fát** alakít ki, miközben a fizikai redundancia megmarad.

| Fogalom | Részlet |
|---|---|
| Szabvány | IEEE **802.1D** (a klasszikus STP) |
| Alapállapot | A Cisco switcheken **alapból be van kapcsolva** |
| Forwarding port | Normálisan küld és fogad |
| Blocking port | **Nem** továbbít forgalmat (csak STP-üzeneteket, **BPDU**-kat fogad) |
| Hiba esetén | Egy blokkolt port **forwarding** állapotba válthat → az alternatív út él |

> **Hubs, bridges, switches:** az STP nevében a „bridge” a switch elődjéből ered. A **bridge** = kevés portú, szoftveres switch; a modern switch lényegében „sok portú, gyors bridge” – az STP terminológiában a switchet **bridge**-nek hívjuk.

---

## 4. STP BPDUs, Root Bridge election – A root bridge kiválasztása

### BPDU

A switchek **BPDU**-kat (Bridge Protocol Data Unit) küldenek egymásnak, alapból **2 másodpercenként**. Ezekből tudják meg a többi switch **Bridge ID**-ját és a fa szerkezetét.

### Bridge ID

```text
  Bridge ID (8 bájt)
  +----------------------+---------------------------+----------------------+
  | Bridge Priority      | Extended System ID        | MAC address          |
  | 4 bit                | 12 bit (= VLAN ID)        | 48 bit               |
  +----------------------+---------------------------+----------------------+
  |<---- Bridge Priority (16 bit, alap: 32768 + VLAN) ---->|
```

| Elem | Részlet |
|---|---|
| **Bridge Priority** | Alapértelmezett: **32768**; csak **4096 többszöröse** lehet (0, 4096, 8192, …, 61440) |
| **Extended System ID** | A **VLAN ID** – ezt hozzáadja a priorityhez → VLAN 1-ben **32769** |
| **MAC address** | A switch MAC-címe |

### Root bridge választás

1. Kezdetben **minden switch** magát tekinti root bridge-nek, és ezzel a hittel küld BPDU-t.
2. Ha egy switch **kisebb (superior)** Bridge ID-t lát, elfogadja azt rootként, és az ő BPDU-it továbbítja.
3. **A legkisebb Bridge ID nyer:**
   - először a **legkisebb priority**,
   - egyezés esetén a **legkisebb MAC-cím**.

> **A root bridge minden portja designated port** (forwarding).

---

## 5. PVST, Extended System ID – VLAN-onkénti STP

| Változat | Jellemző |
|---|---|
| Klasszikus 802.1D STP | **Egy** fa az összes VLAN-ra |
| **PVST+** (Per-VLAN Spanning Tree Plus) | **Cisco**: VLAN-onként **külön** STP-példány → VLAN-onként más root bridge és más blokkolt port lehet (**load balancing**, Day 21) |

Ezért kell az **extended system ID**: a BPDU-ban a VLAN azonosítja, melyik STP-példányhoz tartozik.

```text
SW1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0c29.2f19.3d00
             This bridge is the root
             Hello Time   2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0c29.2f19.3d00
...
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- ------------------
Gi0/0               Desg FWD 4         128.1    P2p
Gi0/1               Desg FWD 4         128.2    P2p
```

---

## 6. Root Port selection – Root port kiválasztása

Minden **nem root** switch **pontosan egy** **root portot** választ: azt a portját, amelyen a legjobb úton éri el a root bridge-et. A root port **forwarding** állapotú.

### 1. lépés – Legkisebb root cost

A **root cost** a root bridge-ig vezető úton lévő **kimenő** (a root felé eső) portok STP-költségeinek összege. A BPDU-ban a szomszéd a saját root costját hirdeti, a fogadó ehhez hozzáadja a **saját fogadó portja** költségét.

| Sebesség | STP cost (rövid metódus) |
|---|---|
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

### 2. lépés – Döntetlen: legkisebb neighbor Bridge ID

Ha két út root costja egyenlő, azt a portot választja, amelynek a **szomszédja** kisebb Bridge ID-jú.

### 3. lépés – Döntetlen: legkisebb neighbor Port ID

Ha ugyanahhoz a szomszédhoz két link fut (azonos cost), a **szomszéd** port ID-ja dönt.

```text
  Port ID = Port priority (alap: 128) + port szám
  pl. Gi0/1 → 128.1, Gi0/2 → 128.2  (a port szám platformfüggő – a kisebb nyer)
```

> ⚠️ Vigyázz: a 2. és 3. lépésben a **szomszéd** Bridge ID-ja / Port ID-ja számít, **nem** a sajátod!

---

## 7. Blocking Ports / Non-Designated Port selection – Melyik port blokkol?

Minden **szegmensen** (switchek közötti linken) **egy designated port** van (forwarding). A többi port **non-designated** → **blocking**.

| Helyzet | Döntés |
|---|---|
| Az egyik oldal **root port** | A másik oldal **designated** |
| A root bridge portja | Mindig **designated** |
| Egyik sem root port | Az a switch nyer (designated), amelyiknek **kisebb a root costja**; döntetlen esetén a **kisebb Bridge ID** |
| A vesztes port | **Non-designated → blocking** |

---

## 8. STP Process Summary – Az STP lépései

```mermaid
flowchart TB
    A["1. Root bridge választás<br/>legkisebb Bridge ID (priority, majd MAC)<br/>→ minden portja designated"] --> B["2. Minden nem-root switch:<br/>egy ROOT PORT<br/>root cost → neighbor Bridge ID → neighbor Port ID"]
    B --> C["3. Minden szegmensen egy DESIGNATED port<br/>root port másik oldala, vagy<br/>kisebb root cost → kisebb Bridge ID"]
    C --> D["4. A maradék portok:<br/>NON-DESIGNATED → BLOCKING"]
```

| Port szerep | Állapot |
|---|---|
| Root port | Forwarding |
| Designated port | Forwarding |
| Non-designated port | **Blocking** |

---

## 9. STP Quiz 1–6 – Gyakorló feladatok (a videó kvízei alapján)

> A videóban Jeremy hat feladatot old meg. Az alábbiak **hasonló felépítésű saját feladatok**: próbáld meg megoldani, mielőtt kinyitod a megoldást!

### Quiz 1 – Melyik a root bridge?

| Switch | Priority | MAC |
|---|---|---|
| SW1 | 32769 | 0000.1111.aaaa |
| SW2 | 32769 | 0000.0aaa.bbbb |
| SW3 | 28673 | 0000.ffff.cccc |
| SW4 | 32769 | 0000.0000.dddd |

<details><summary>Megoldás</summary>

**SW3** – a **priority** dönt először: 28673 (28672 + VLAN 1) a legkisebb. A MAC-cím csak egyenlő priority esetén számít.

</details>

### Quiz 2 – Melyik a root bridge?

| Switch | Priority | MAC |
|---|---|---|
| SW1 | 32769 | 0c11.2222.0001 |
| SW2 | 32769 | 0c11.1111.0009 |
| SW3 | 32769 | 0c11.2222.0000 |

<details><summary>Megoldás</summary>

**SW2** – egyenlő priority mellett a **legkisebb MAC** nyer: 0c11.**1**111.0009 < 0c11.**2**222.xxxx.

</details>

### Quiz 3 – Root bridge és root portok

```text
                 SW1 (root)
          Gi0/0 /          \ Gi0/1
               / 1G      1G \
        Gi0/0 /              \ Gi0/0
   SW2 (32769, 0000.0000.0002)   SW3 (32769, 0000.0000.0003)
        Gi0/1 \              / Gi0/1
               \ 1G      1G /
          Gi0/0 \          / Gi0/1
                     SW4
```

Melyik SW2, SW3 és SW4 root portja?

<details><summary>Megoldás</summary>

- **SW2:** Gi0/0 (közvetlenül a root felé, root cost 4)
- **SW3:** Gi0/0 (root cost 4)
- **SW4:** mindkét út root costja **8** (4 + 4) → döntetlen → **kisebb neighbor Bridge ID**: SW2 (…0002) < SW3 (…0003) → **SW4 Gi0/0** (SW2 felé).

</details>

### Quiz 4 – Root port két párhuzamos linkkel

```text
   SW1 (root)                      SW2
   Gi0/1 (128.1) ────── 1G ────── Gi0/2 (128.2)
   Gi0/2 (128.2) ────── 1G ────── Gi0/1 (128.1)
```

Melyik SW2 root portja?

<details><summary>Megoldás</summary>

**SW2 Gi0/2** – a root cost egyenlő (4), a neighbor Bridge ID is ugyanaz (SW1), így a **szomszéd Port ID-ja** dönt: SW1 Gi0/1 (128.1) a kisebb, és az SW2 **Gi0/2**-jéhez csatlakozik. (A saját port ID nem számít!)

</details>

### Quiz 5 – Melyik port blokkol? (a Quiz 3 topológiáján)

<details><summary>Megoldás</summary>

- SW1 (root) Gi0/0, Gi0/1: **designated**.
- SW2 Gi0/0, SW3 Gi0/0: **root port**; SW4 Gi0/0: **root port**.
- SW2 Gi0/1 – SW4 Gi0/0 szegmens: a túloldal root port → SW2 Gi0/1 **designated**.
- SW3 Gi0/1 – SW4 Gi0/1 szegmens: egyik sem root port → kisebb root cost nyer: SW3 (4) < SW4 (8) → SW3 Gi0/1 **designated**, **SW4 Gi0/1 non-designated → blocking**.

</details>

### Quiz 6 – Vegyes sebességek

```text
                SW2 (24577, 0000.0000.000c)
          Fa0/1 /                  \ Gi0/2
         100M  /                    \ 1G
         Fa0/1 /                      \ Gi0/2
   SW1 (32769, 0000.0000.000a) ── 1G ── SW3 (32769, 0000.0000.000b)
                       Gi0/3          Gi0/3
```

Root bridge, root portok, designated és blokkolt portok?

<details><summary>Megoldás</summary>

- **Root bridge: SW2** (priority 24577 a legkisebb – a MAC itt nem számít).
- **SW3 root port:** Gi0/2 (cost 4).
- **SW1 root port:** közvetlenül 19 (Fa), SW3-on át 4 + 4 = **8** → **Gi0/3** (SW3 felé)!
- SW2 Fa0/1 és Gi0/2: **designated** (root bridge).
- SW1–SW3 szegmens: SW1 Gi0/3 root port → **SW3 Gi0/3 designated**.
- SW1 Fa0/1: a túloldal (SW2) designated → **SW1 Fa0/1 non-designated → blocking**.

Tanulság: nem mindig a közvetlen link a legjobb út!

</details>

---

## 10. Network Engineer szempont – Root bridge tervezés

- **Soha ne hagyd** az alapértelmezett root választást: a legkisebb MAC gyakran a **legrégebbi, leggyengébb** switch. Állítsd be kézzel a root bridge-et (a **core/distribution** switch), és egy **secondary** rootot (Day 21).
- PVST+ mellett VLAN-onként más root → **terheléselosztás** a redundáns uplinkeken.
- Hibakeresés: ha a hálózat „lassú” és a switchek CPU-ja magas, gyanakodj **broadcast stormra**; nézd meg a `show spanning-tree` kimenetét és a MAC flapping logokat (`%SW_MATM-4-MACFLAP_NOTIF`).

Hasznos ellenőrző parancsok:

```text
show spanning-tree                    ← root ID, bridge ID, port szerepek és állapotok
show spanning-tree vlan 10            ← egy VLAN STP-példánya
show spanning-tree root               ← root bridge VLAN-onként
show spanning-tree interface g0/0     ← egy port szerepe VLAN-onként
```

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| L2 hurok | Nincs TTL az Ethernetben → broadcast storm, MAC flapping |
| STP | IEEE 802.1D, blocking portokkal hurokmentes fa |
| BPDU | STP-üzenet, alapból 2 mp-enként |
| Bridge ID | Priority (4 bit) + Extended System ID (12 bit, VLAN) + MAC |
| Alap priority | 32768 (+ VLAN → VLAN 1-ben 32769), lépésköz 4096 |
| Root bridge | Legkisebb Bridge ID; minden portja designated |
| PVST+ | Cisco, VLAN-onként külön STP |
| STP cost | 10M = 100, 100M = 19, 1G = 4, 10G = 2 |
| Root port | Legkisebb root cost → neighbor Bridge ID → neighbor Port ID |
| Designated port | Szegmensenként egy; root port túloldala, vagy kisebb root cost / Bridge ID |
| Non-designated | Blocking |

### Legfontosabb megjegyzendő ismeretek

- Az **STP** blokkolja a redundáns utakat, hogy ne legyen **L2 hurok**.
- **Root bridge = legkisebb Bridge ID** (először priority, aztán MAC).
- Minden nem-root switchnek **egy root portja** van; minden szegmensen **egy designated port**; a többi **blocking**.
- Döntetlennél mindig a **szomszéd** Bridge ID-ja / Port ID-ja számít.
- Az STP költségtáblát (100 / 19 / 4 / 2) **fejből** kell tudni.

> **Kapcsolódó későbbi tananyag:** Day 21 – STP Part 2 (port állapotok, időzítők, PortFast, BPDU Guard, konfiguráció) · Day 22 – Rapid STP · Day 23 – EtherChannel · Day 52 – LAN Architectures.

> 🧪 **Gyakorold:** [Day 20 Lab – Analyzing STP (Az STP elemzése)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Miért okoz végtelen keringést egy broadcast frame egy redundáns L2 hálózatban STP nélkül?
- A) Mert a switchek nem tanulják a MAC-címeket
- B) Mert az Ethernet-fejlécben nincs TTL mező
- C) Mert a broadcast frame-et a router visszaküldi
- D) Mert a frame FCS-e hibás lesz

<details><summary>Megoldás</summary>

**B)** – az Ethernetben nincs TTL, ezért a frame nem „hal meg”, a switchek folyamatosan floodolják.

</details>

**2.** Egy switch priority-je VLAN 10-ben a `show spanning-tree` szerint 32778. Mi a beállított bridge priority?
- A) 32778
- B) 32768
- C) 4096
- D) 10

<details><summary>Megoldás</summary>

**B) 32768** – a kijelzett érték = priority + extended system ID (VLAN 10): 32768 + 10 = 32778.

</details>

**3.** Mi az STP-költsége egy 1 Gbps-os interfésznek (rövid költségmetódus)?
- A) 19
- B) 100
- C) 4
- D) 2

<details><summary>Megoldás</summary>

**C) 4** – 10M = 100, 100M = 19, 1G = 4, 10G = 2.

</details>

**4.** Két út root costja megegyezik egy nem-root switchen. Mi dönti el a root portot elsőként?
- A) A saját port ID
- B) A szomszéd switch Bridge ID-ja
- C) A saját MAC-cím
- D) Az interfész sebessége

<details><summary>Megoldás</summary>

**B)** – a sorrend: root cost → **neighbor Bridge ID** → neighbor Port ID.

</details>

**5.** Milyen szerepűek a root bridge portjai?
- A) Root portok
- B) Designated portok
- C) Non-designated portok
- D) Alternate portok

<details><summary>Megoldás</summary>

**B)** – a root bridge minden portja **designated** (forwarding); root portja nincs.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

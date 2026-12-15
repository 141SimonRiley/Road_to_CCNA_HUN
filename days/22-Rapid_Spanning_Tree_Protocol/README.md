# Day 22 – Rapid Spanning Tree Protocol (Gyors feszítőfa-protokoll)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 22 |
| **Témakör** | Network Access – Rapid PVST+ Spanning Tree Protocol |
| **Forrás** | [Day 22 – Rapid Spanning Tree Protocol](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Összehasonlítani az STP-változatokat (802.1D, PVST+, 802.1w, Rapid PVST+, 802.1s), megérteni az RSTP újdonságait: új költségek, discarding állapot, alternate és backup port szerep (UplinkFast/BackboneFast beépítve), gyorsabb BPDU-kezelés, link típusok (edge, point-to-point, shared), valamint a Rapid PVST+ konfigurálása és ellenőrzése. |

> **Videó fejezetei:** Introduction · Things we'll cover · STP Version Comparison · RSTP Intro · STP/RSTP Similarities · RSTP Port Costs · STP Port States · RSTP Port States · RSTP Port Roles · Alternate (+UplinkFast) · BackboneFast · UplinkFast/BackboneFast Summary · Backup · RSTP Quiz 1 · RSTP Configuration/Verification · RSTP BPDU (Wireshark) · RSTP Hello timer, Aging · RSTP Link Types (Edge, Point-to-Point, Shared) · Things we covered · RSTP Quiz 2–4

> 🧪 **Lab:** [Day 22 Lab – Rapid STP](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [STP Version Comparison – STP-változatok](#1-stp-version-comparison--stp-változatok)
2. [RSTP Intro & Similarities – Mi az RSTP és mi maradt ugyanaz?](#2-rstp-intro--similarities--mi-az-rstp-és-mi-maradt-ugyanaz)
3. [RSTP Port Costs – Új portköltségek](#3-rstp-port-costs--új-portköltségek)
4. [RSTP Port States – Port állapotok](#4-rstp-port-states--port-állapotok)
5. [RSTP Port Roles – Port szerepek (Alternate, Backup)](#5-rstp-port-roles--port-szerepek-alternate-backup)
6. [UplinkFast & BackboneFast – Beépített gyors átállás](#6-uplinkfast--backbonefast--beépített-gyors-átállás)
7. [RSTP Configuration/Verification – Konfiguráció és ellenőrzés](#7-rstp-configurationverification--konfiguráció-és-ellenőrzés)
8. [RSTP BPDU, Hello timer, Aging – BPDU-k és időzítés](#8-rstp-bpdu-hello-timer-aging--bpdu-k-és-időzítés)
9. [RSTP Link Types – Link típusok](#9-rstp-link-types--link-típusok)
10. [RSTP Quiz 1–4 – Gyakorló feladatok (a videó kvízei alapján)](#10-rstp-quiz-14--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – Rapid PVST+ a gyakorlatban](#11-network-engineer-szempont--rapid-pvst-a-gyakorlatban)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. STP Version Comparison – STP-változatok

| | Szabvány (IEEE) | Cisco-változat |
|---|---|---|
| **Klasszikus STP** | **802.1D** – egy fa minden VLAN-ra | **PVST+** – VLAN-onként külön fa |
| **Rapid STP** | **802.1w** (RSTP) – egy fa minden VLAN-ra | **Rapid PVST+** – VLAN-onként külön RSTP |
| **Multiple STP** | **802.1s** (MSTP) – VLAN-csoportok, csoportonként egy fa | – |

- A Cisco switchek a **PVST+**, **Rapid PVST+** és **MSTP** módot támogatják (`spanning-tree mode pvst | rapid-pvst | mst`).
- **MSTP:** sok VLAN esetén (pl. több száz) nem kell VLAN-onként külön STP-példány, a VLAN-okat **instance**-okba csoportosítja – nagy hálózatokban hasznos.

> **CCNA vizsgafókusz:** a CCNA a **Rapid PVST+**-ra fókuszál; a 802.1D / 802.1w / 802.1s számokat és a Cisco-megfelelőket érdemes tudni.

---

## 2. RSTP Intro & Similarities – Mi az RSTP és mi maradt ugyanaz?

Az **RSTP** (802.1w) a klasszikus STP **sokkal gyorsabb** változata: az átállás (konvergencia) másodpercek töredéke alatt is megtörténhet a 30–50 mp helyett.

| Ugyanaz, mint az STP-ben | Részlet |
|---|---|
| **Root bridge választás** | Legkisebb Bridge ID |
| **Root port választás** | Legkisebb root cost → neighbor Bridge ID → neighbor Port ID |
| **Designated port választás** | Ugyanúgy, mint 802.1D-ben |

> A Day 20 kiválasztási szabályai tehát **RSTP-ben is érvényesek**.

---

## 3. RSTP Port Costs – Új portköltségek

Az RSTP (és a 802.1t) **hosszú** költségmetódust használ, hogy a gyors linkeket is meg tudja különböztetni:

| Sebesség | STP (rövid) | RSTP (hosszú) |
|---|---|---|
| 10 Mbps | 100 | 2 000 000 |
| 100 Mbps | 19 | 200 000 |
| 1 Gbps | 4 | 20 000 |
| 10 Gbps | 2 | 2 000 |
| 100 Gbps | – | 200 |
| 1 Tbps | – | 20 |

```text
SW1(config)# spanning-tree pathcost method long     ← hosszú költségek bekapcsolása
```

> Cisco switcheken a Rapid PVST+ alapból gyakran még a **rövid** költségeket használja; a hosszú metódust a fenti paranccsal kell bekapcsolni (mindenhol egységesen).

---

## 4. RSTP Port States – Port állapotok

| STP (802.1D) | RSTP (802.1w) | Stabil / átmeneti |
|---|---|---|
| Disabled | **Discarding** | Stabil |
| Blocking | **Discarding** | Stabil |
| Listening | **Discarding** | Átmeneti |
| Learning | **Learning** | Átmeneti |
| Forwarding | **Forwarding** | Stabil |

> Az RSTP-ben a **disabled, blocking és listening** állapot egyetlen **discarding** állapotba olvad össze: a port nem továbbít és nem tanul.

---

## 5. RSTP Port Roles – Port szerepek (Alternate, Backup)

| Szerep | Leírás |
|---|---|
| **Root port** | Ugyanaz, mint STP-ben |
| **Designated port** | Ugyanaz, mint STP-ben |
| **Alternate port** | Discarding. **Másik switchtől** kap superior BPDU-t → a **root port tartaléka** |
| **Backup port** | Discarding. **Ugyanannak a switchnek egy másik portjáról** kap superior BPDU-t (csak **shared** szegmensen, pl. hubon keresztül) → a **designated port tartaléka** |
| Disabled | Leállított port |

A 802.1D **non-designated** szerepét az RSTP tehát **alternate** és **backup** szerepre bontja.

```mermaid
flowchart TB
    R["SW1 (root)"]
    A["SW2"]
    B["SW3"]
    H(("Hub"))
    R -- "SW1: Desg · SW2: Root" --- A
    R -- "SW1: Desg · SW3: Root" --- B
    A -- "SW2: Desg · SW3: Alternate" --- B
    B -- "SW3 Gi0/2: Desg" --- H
    B -- "SW3 Gi0/3: Backup" --- H
```

> **Az alternate port** azonnal **forwardingba** léphet, ha a root port kiesik – nincs 30–50 mp várakozás.

---

## 6. UplinkFast & BackboneFast – Beépített gyors átállás

A klasszikus STP-hez a Cisco két **saját** kiegészítést fejlesztett; az RSTP ezeket **beépítve** tartalmazza (külön nem kell konfigurálni).

| Funkció | Klasszikus STP-ben | RSTP-ben |
|---|---|---|
| **UplinkFast** | Ha a root port kiesik, egy blokkolt (tartalék) port **azonnal** forwardingba lép | Az **alternate port** pontosan ezt csinálja |
| **BackboneFast** | **Közvetett** hiba esetén (a switch inferior BPDU-t kap) nem várja ki a **max age** 20 mp-t → 50 helyett ~30 mp | Az RSTP alapból gyorsan reagál: nem kell kivárni a max age-et |

---

## 7. RSTP Configuration/Verification – Konfiguráció és ellenőrzés

```text
SW1(config)# spanning-tree mode rapid-pvst

SW1# show spanning-tree vlan 1
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    Priority    32769
             Address     0c47.d7a6.6100
             Cost        4
             Port        1 (GigabitEthernet0/0)
...
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Gi0/0               Root FWD 4         128.1    P2p
Gi0/1               Altn BLK 4         128.2    P2p
Gi0/2               Desg FWD 4         128.3    P2p Edge
```

| Kimenet | Jelentés |
|---|---|
| `protocol rstp` | Rapid PVST+ fut |
| `Altn` / `Back` | Alternate / Backup szerep |
| `BLK` | A Cisco a discarding állapotot is **BLK**-ként mutatja |
| `P2p` / `Shr` / `Edge` | Link típus (9. fejezet) |

> Az RSTP **kompatibilis** a klasszikus STP-vel: ha egy porton 802.1D BPDU érkezik, azon a porton a switch klasszikus STP-ként működik (és elveszti a gyorsaság előnyét).

---

## 8. RSTP BPDU, Hello timer, Aging – BPDU-k és időzítés

| | STP (802.1D) | RSTP (802.1w) |
|---|---|---|
| Protocol Version | 0 | **2** |
| BPDU-t generál | **Csak a root**; a többiek továbbítják | **Minden switch** a saját BPDU-ját küldi hello-nként (2 mp) |
| Flags mező | Csak TC, TCA | Mind a 8 bit: proposal, agreement, port szerep, learning, forwarding, TC |
| Szomszéd elvesztése | Max age (20 mp) | **3 kimaradt hello** (3 × 2 = **6 mp**) |

- Az RSTP a BPDU-kat **„keepalive”**-ként használja: ha egy szomszédtól 3 hello-ig nem jön BPDU, a kapcsolatot elveszettnek tekinti, és **azonnal** kiüríti az érintett MAC-bejegyzéseket.
- A gyors átállás a **proposal/agreement** kézfogással történik point-to-point linkeken (nem kell időzítőkre várni).

---

## 9. RSTP Link Types – Link típusok

| Típus | Hová? | Viselkedés | Beállítás |
|---|---|---|---|
| **Edge** | Végeszköz felé | Azonnal forwarding (mint a **PortFast**) | `spanning-tree portfast` |
| **Point-to-point** | **Full duplex** link egy másik switch felé | Gyors átállás proposal/agreement-tel | Automatikus (full duplex); kézzel: `spanning-tree link-type point-to-point` |
| **Shared** | **Half duplex** link (hub) | A klasszikus STP-hez hasonlóan, lassabban | Automatikus (half duplex); kézzel: `spanning-tree link-type shared` |

```mermaid
flowchart LR
    PC["PC"] -- "Edge" --- SW1["SW1"]
    SW1 -- "Point-to-point (full duplex)" --- SW2["SW2"]
    SW2 -- "Shared (half duplex)" --- HUB(("Hub"))
    HUB --- SW3["SW3"]
```

---

## 10. RSTP Quiz 1–4 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1 – Port szerepek RSTP-ben

```text
                 SW1 (root, priority 4096)
              Gi0/0 /           \ Gi0/1
               1G  /             \ 1G
           Gi0/0  /               \ Gi0/0
   SW2 (32769, ...0002)  ── 1G ──  SW3 (32769, ...0003)
                  Gi0/1          Gi0/1
                                 SW3 Gi0/2 ──┐
                                             HUB  (egy szegmens)
                                 SW3 Gi0/3 ──┘
```

Mi a szerepe SW2 és SW3 portjainak?

<details><summary>Megoldás</summary>

- **SW1:** Gi0/0, Gi0/1 designated.
- **SW2:** Gi0/0 root port; Gi0/1 – az SW2–SW3 szegmensen mindkettő root costja 4 → kisebb Bridge ID: SW2 → **SW2 Gi0/1 designated**.
- **SW3:** Gi0/0 root port; Gi0/1 **alternate** (másik switchtől, SW2-től kap superior BPDU-t).
- **SW3 Gi0/2 és Gi0/3** a hubon: ugyanazon a szegmensen; a kisebb port ID-jú Gi0/2 **designated**, a Gi0/3 **backup** (a saját switch másik portjától kap superior BPDU-t).

</details>

### Quiz 2 – Állapotok

Melyik három 802.1D-állapot olvad össze az RSTP discarding állapotában?

<details><summary>Megoldás</summary>

**Disabled, blocking, listening.**

</details>

### Quiz 3 – Időzítés

RSTP-ben mennyi idő alatt veszi észre a switch, hogy a szomszédja elérhetetlen (alapértelmezett időzítőkkel)?

<details><summary>Megoldás</summary>

**6 mp** – 3 kimaradt hello (3 × 2 mp).

</details>

### Quiz 4 – Link típus

Egy switch Gi0/5 portja full duplexben egy másik switchhez csatlakozik, a Gi0/6 egy PC-hez (PortFast). Mi a link típusuk?

<details><summary>Megoldás</summary>

- **Gi0/5:** point-to-point (full duplex, automatikusan).
- **Gi0/6:** edge (PortFast).

</details>

---

## 11. Network Engineer szempont – Rapid PVST+ a gyakorlatban

- Új hálózatban **mindig** `spanning-tree mode rapid-pvst` – a modern Cisco switcheken gyakran már ez az alapértelmezés.
- A switchek közötti linkek legyenek **full duplex**-ek (point-to-point), különben nincs gyors átállás.
- Az access portokon továbbra is **PortFast (edge) + BPDU Guard** (Day 21).
- Ha a hálózatban maradt régi 802.1D-s switch, annak portjain az RSTP visszaesik klasszikus módra – érdemes egységesíteni.

```text
show spanning-tree                ← protocol rstp, Altn/Back szerepek, P2p/Edge/Shr
show spanning-tree summary        ← Switch is in rapid-pvst mode
show spanning-tree detail         ← topológia-változások száma, ideje
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| 802.1D / 802.1w / 802.1s | STP / RSTP / MSTP |
| PVST+ / Rapid PVST+ | Cisco, VLAN-onkénti STP / RSTP |
| Kiválasztási szabályok | Ugyanazok, mint STP-ben |
| RSTP költségek | 10M 2 000 000 · 100M 200 000 · 1G 20 000 · 10G 2 000 |
| Port állapotok | Discarding · Learning · Forwarding |
| Alternate port | Root port tartaléka (másik switch BPDU-ja) |
| Backup port | Designated port tartaléka (saját switch másik portja, shared szegmens) |
| UplinkFast / BackboneFast | Beépítve az RSTP-be |
| BPDU | Minden switch küld 2 mp-enként; 3 kimaradt hello = 6 mp |
| Link típusok | Edge (PortFast) · Point-to-point (full duplex) · Shared (half duplex) |
| Konfiguráció | `spanning-tree mode rapid-pvst` |

### Legfontosabb megjegyzendő ismeretek

- Az RSTP a root bridge / root port / designated port választásban **ugyanaz**, mint az STP, csak **gyorsabb**.
- Állapotok: **discarding, learning, forwarding**; szerepek: root, designated, **alternate, backup**.
- Az alternate port azonnal átveheti a root port szerepét (UplinkFast beépítve).
- Link típusok: **edge, point-to-point, shared**.

> **Kapcsolódó későbbi tananyag:** Day 23 – EtherChannel · Day 52 – LAN Architectures · Day 48–51 – Security.

> 🧪 **Gyakorold:** [Day 22 Lab – Rapid STP](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik a Cisco VLAN-onkénti RSTP-változata?
- A) PVST+
- B) Rapid PVST+
- C) MSTP
- D) 802.1D

<details><summary>Megoldás</summary>

**B) Rapid PVST+** – a 802.1w VLAN-onkénti Cisco-megvalósítása.

</details>

**2.** Mi az 1 Gbps-os port RSTP (hosszú) költsége?
- A) 4
- B) 19
- C) 20 000
- D) 200 000

<details><summary>Megoldás</summary>

**C) 20 000.**

</details>

**3.** Melyik RSTP port szerep a root port tartaléka?
- A) Backup
- B) Alternate
- C) Designated
- D) Edge

<details><summary>Megoldás</summary>

**B) Alternate** – egy másik switchtől kap superior BPDU-t, és azonnal átveheti a root port szerepét.

</details>

**4.** Milyen link típusú egy RSTP port, amely half duplexben egy hubhoz csatlakozik?
- A) Edge
- B) Point-to-point
- C) Shared
- D) Backup

<details><summary>Megoldás</summary>

**C) Shared** – a half duplex linkeket az RSTP shared típusúnak tekinti.

</details>

**5.** Melyik paranccsal kapcsolod be a Rapid PVST+-t?
- A) `spanning-tree rapid enable`
- B) `spanning-tree mode rstp`
- C) `spanning-tree mode rapid-pvst`
- D) `spanning-tree version 2`

<details><summary>Megoldás</summary>

**C)** `spanning-tree mode rapid-pvst`.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

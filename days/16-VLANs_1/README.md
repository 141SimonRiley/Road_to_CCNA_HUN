# Day 16 – VLANs, Part 1 (VLAN-ok, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 16 |
| **Témakör** | Network Access – VLANs / Network Fundamentals – Switching |
| **Forrás** | [Day 16 – VLANs (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, mi a LAN és a broadcast domain, miért kell a hálózatot szegmentálni, mi a különbség az L3 (alhálózat) és az L2 (VLAN) szegmentálás között, valamint VLAN-ok létrehozása, elnevezése és access portok hozzárendelése egy Cisco switchen. |

> **Videó fejezetei:** VLANs Part 1 · What is a LAN? · LANs/Broadcast Domains · What is a VLAN? · Segmenting at Layer 3 (Subnets) · Segmenting at Layer 2 (VLANs) · VLANs Summary · VLAN Configuration · Things we covered

> 🧪 **Lab:** [Day 16 Lab – VLANs Part 1](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [What is a LAN? – Mi a LAN?](#1-what-is-a-lan--mi-a-lan)
2. [LANs / Broadcast Domains – Broadcast tartományok](#2-lans--broadcast-domains--broadcast-tartományok)
3. [Segmenting at Layer 3 (Subnets) – Szegmentálás alhálózatokkal](#3-segmenting-at-layer-3-subnets--szegmentálás-alhálózatokkal)
4. [What is a VLAN? / Segmenting at Layer 2 – VLAN-ok](#4-what-is-a-vlan--segmenting-at-layer-2--vlan-ok)
5. [VLANs Summary – Miért jó a VLAN?](#5-vlans-summary--miért-jó-a-vlan)
6. [VLAN Configuration – VLAN-ok konfigurálása](#6-vlan-configuration--vlan-ok-konfigurálása)
7. [Network Engineer szempont – VLAN-terv és jó gyakorlatok](#7-network-engineer-szempont--vlan-terv-és-jó-gyakorlatok)
8. [Összefoglalás – CCNA vizsgafókusz](#8-összefoglalás--ccna-vizsgafókusz)
9. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. What is a LAN? – Mi a LAN?

### Definíció

A **LAN** (Local Area Network) eddig egyszerűen „egy kis területen lévő hálózat” volt (otthon, iroda). Jeremy pontosabb definíciója:

> **A LAN egyetlen broadcast domain**, amely minden olyan eszközt tartalmaz, amely megkapja a többiek által küldött broadcast frame-eket.

---

## 2. LANs / Broadcast Domains – Broadcast tartományok

### Definíció

A **broadcast domain** azon eszközök csoportja, amelyek megkapják egymás broadcast frame-jeit (cél MAC: `ffff.ffff.ffff`, pl. ARP Request).

| Eszköz | Broadcast frame-et… | Hatás |
|---|---|---|
| **Switch** | Minden portján floodolja (a beérkezőt kivéve) | Egy switch (VLAN nélkül) = **egy** broadcast domain |
| **Router** | **Nem** továbbítja | Minden routerinterfész **külön** broadcast domain |

```mermaid
flowchart LR
    subgraph BD1["Broadcast domain 1"]
        PC1["PC1"] --- SW1["SW1"]
        PC2["PC2"] --- SW1
    end
    subgraph BD2["Broadcast domain 2"]
        SW2["SW2"] --- PC3["PC3"]
        SW2 --- PC4["PC4"]
    end
    SW1 --- R1(("R1"))
    R1 --- SW2
```

| Eszköz | Collision domain (Day 9) | Broadcast domain |
|---|---|---|
| Hub | 1 az összes porton | 1 |
| Switch | Portonként 1 | 1 (VLAN nélkül) |
| Router | Portonként 1 | **Portonként 1** |

> **CCNA vizsgafókusz:** a router **elválasztja** a broadcast domaineket, a switch alapból **nem**. Tipikus kérdés: „Hány broadcast és collision domain van a képen?”

---

## 3. Segmenting at Layer 3 (Subnets) – Szegmentálás alhálózatokkal

Jeremy példája: egy cégnél **három részleg** van egyetlen switchen: **Engineering, HR, Sales**. Biztonsági és teljesítmény okokból el kell őket választani.

**Első próbálkozás:** külön **alhálózat** minden részlegnek.

| Részleg | Alhálózat | Gateway (R1) |
|---|---|---|
| Engineering | 192.168.1.0/26 | 192.168.1.62 |
| HR | 192.168.1.64/26 | 192.168.1.126 |
| Sales | 192.168.1.128/26 | 192.168.1.190 |

**Probléma:** L3 szinten el vannak választva (más hálózat → a forgalomnak a routeren kellene átmennie), **de**:

- Mind egy switchen vannak → **egy broadcast domain**. Egy Engineering-gép ARP Requestje (vagy bármely broadcast) **eljut a HR és Sales gépekhez is**.
- Ha a switch nem ismeri a cél MAC-et (unknown unicast), azt is **mindenhova floodolja**.
- Egy rosszindulatú felhasználó egyszerűen **átírhatja az IP-címét** egy másik részleg alhálózatára, és máris „ott van”.

```text
  Egy switch, három alhálózat:
  [ENG ENG ENG | HR HR | SALES SALES]   ← a broadcast mindenkit elér
```

> **Tanulság:** az alhálózatokra bontás az L3 szegmentálás, de **L2 szinten** (broadcast, flooding) nem választja el az eszközöket.

---

## 4. What is a VLAN? / Segmenting at Layer 2 – VLAN-ok

### Definíció

A **VLAN** (Virtual LAN) egy switch (vagy több switch) portjait **logikailag** külön LAN-okra, azaz **külön broadcast domainekre** osztja, mintha fizikailag külön switchek lennének.

- A VLAN-ok **Layer 2** szinten választják el a forgalmat.
- A switch **nem továbbít** forgalmat **közvetlenül** egyik VLAN-ból a másikba, még akkor sem, ha a cél MAC ismert.
- A VLAN-ok **közötti** forgalomhoz **router** (vagy L3 switch) kell: ez az **inter-VLAN routing**.

```mermaid
flowchart TB
    subgraph V10["VLAN 10 – Engineering<br/>192.168.1.0/26"]
        E1["ENG PC1"]
        E2["ENG PC2"]
    end
    subgraph V20["VLAN 20 – HR<br/>192.168.1.64/26"]
        H1["HR PC1"]
    end
    subgraph V30["VLAN 30 – Sales<br/>192.168.1.128/26"]
        S1["SALES PC1"]
    end
    E1 --- SW1(("SW1"))
    E2 --- SW1
    H1 --- SW1
    S1 --- SW1
    SW1 -- "G0/0 (VLAN 10)" --- R1(("R1"))
    SW1 -- "G0/1 (VLAN 20)" --- R1
    SW1 -- "G0/2 (VLAN 30)" --- R1
```

Ebben a részben a router **minden VLAN-hoz külön fizikai interfésszel** csatlakozik. (Ez nem skálázódik jól; a jobb megoldás a **trunk** és a **Router on a Stick** a Day 17-ben.)

### Az ENG PC1 → HR PC1 forgalom útja

1. ENG PC1 a HR-alhálózatot nem a sajátjának látja → a **gatewaynek** küldi (R1 G0/0).
2. R1 a routing tábla alapján G0/1-en (VLAN 20) küldi tovább.
3. SW1 a VLAN 20-as portokon továbbítja HR PC1-nek.

> Így a VLAN-ok közötti forgalom a **routeren** halad át, ahol később **ACL-ekkel** (Day 34–35) szűrhető is.

---

## 5. VLANs Summary – Miért jó a VLAN?

| Előny | Magyarázat |
|---|---|
| **Teljesítmény** | Kisebb broadcast domainek → kevesebb felesleges broadcast és flooding |
| **Biztonság** | A részlegek L2 szinten elválasztva; a forgalom csak a routeren (szűrhetően) mehet át |
| **Rugalmasság** | A csoportosítás logikai, nem fizikai: egy részleg gépei bárhol lehetnek, akár több switchen |
| **Költség** | Nem kell részlegenként külön switch |

> **Szabály:** általában **egy VLAN = egy alhálózat**. A kettő kéz a kézben jár: VLAN az L2, alhálózat az L3 szegmentálás.

---

## 6. VLAN Configuration – VLAN-ok konfigurálása

### Alapállapot

```text
SW1# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
                                                Gi1/0, Gi1/1, Gi1/2, Gi1/3
1002 fddi-default                     act/unsup
1003 token-ring-default               act/unsup
1004 fddinet-default                  act/unsup
1005 trnet-default                    act/unsup
```

| Megfigyelés | Jelentés |
|---|---|
| **VLAN 1** | Alapértelmezett VLAN: **minden port** ide tartozik |
| **VLAN 1002–1005** | Régi technológiákhoz (FDDI, Token Ring); **nem törölhetők** |
| VLAN 1 | Nem törölhető és nem nevezhető át |

| VLAN-tartomány | Megnevezés |
|---|---|
| 1 – 1005 | **Normal range** VLAN-ok |
| 1006 – 4094 | **Extended range** VLAN-ok |
| 0 és 4095 | Fenntartott |

### Access portok hozzárendelése

```text
SW1(config)# interface range g1/0 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
% Access VLAN does not exist. Creating vlan 10
SW1(config-if-range)# interface range g2/0 - 1
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# interface range g2/2 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
```

| Parancs | Mit csinál? |
|---|---|
| `switchport mode access` | A portot **access port**tá teszi: egyetlen VLAN-hoz tartozik, végeszközök (PC, nyomtató) felé |
| `switchport access vlan <id>` | Hozzárendeli a portot a VLAN-hoz; ha a VLAN nem létezik, **létrehozza** |

### VLAN-ok elnevezése

```text
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# vlan 30
SW1(config-vlan)# name SALES
```

A `vlan <id>` parancs **létrehozza** a VLAN-t (ha még nincs), és belép a VLAN-konfigurációs módba.

### Ellenőrzés

```text
SW1# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi0/2, Gi0/3
10   ENGINEERING                      active    Gi1/0, Gi1/1, Gi1/2, Gi1/3
20   HR                               active    Gi2/0, Gi2/1
30   SALES                            active    Gi2/2, Gi2/3
1002 fddi-default                     act/unsup
...
```

> **Fontos:** a VLAN-ok **nem** a `running-config`-ban, hanem a flash **`vlan.dat`** fájljában tárolódnak (normal range esetén). A `show vlan brief` csak az **access** portokat listázza, a trunk portokat nem (Day 17).

> **CCNA vizsgafókusz:** a `show vlan brief` kimenetét értelmezni kell tudni; a `switchport mode access`, `switchport access vlan`, `vlan` és `name` parancsokat fejből kell tudni.

---

## 7. Network Engineer szempont – VLAN-terv és jó gyakorlatok

- Készíts **VLAN-tervet**: VLAN ID, név, alhálózat, gateway. Pl. VLAN 10 = 10.x.10.0/24 – a VLAN-szám és a harmadik oktett egyezése megkönnyíti a hibakeresést.
- **Ne használd a VLAN 1-et** felhasználói forgalomra; a nem használt portokat tedd egy külön, „parkoló” (nem routolt) VLAN-ba, és tiltsd le őket (Day 9, Day 48).
- Az access portokat **mindig** állítsd be kifejezetten `switchport mode access` módba (a DTP miatt, Day 19).
- Beszédes, nagybetűs VLAN-nevek: `ENGINEERING`, `HR`, `VOICE`, `MGMT`.

| VLAN | Név | Alhálózat | Gateway |
|---|---|---|---|
| 10 | ENGINEERING | 192.168.1.0/26 | 192.168.1.62 |
| 20 | HR | 192.168.1.64/26 | 192.168.1.126 |
| 30 | SALES | 192.168.1.128/26 | 192.168.1.190 |

Hasznos ellenőrző parancsok:

```text
show vlan brief                         ← VLAN-ok és access portjaik
show interfaces g1/0 switchport         ← a port módja és VLAN-ja
show interfaces status                  ← Vlan oszlop (Day 9)
show mac address-table vlan 10          ← tanult MAC-ek VLAN-onként
```

---

## 8. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| LAN | Egyetlen broadcast domain |
| Broadcast domain | Akik megkapják egymás broadcastjait |
| Switch | Alapból egy broadcast domain |
| Router | Minden interfésze külön broadcast domain |
| Alhálózat | L3 szegmentálás (L2 broadcast nem válik el) |
| VLAN | L2 szegmentálás: külön broadcast domainek egy switchen |
| Inter-VLAN forgalom | **Routeren** keresztül |
| Alap VLAN | VLAN 1, minden port ebben van |
| VLAN 1002–1005 | Nem törölhetők |
| Normal / extended range | 1–1005 / 1006–4094 |
| `switchport mode access` | Access port |
| `switchport access vlan X` | Port → VLAN X (létrehozza, ha nincs) |
| `vlan X` + `name` | VLAN létrehozása, elnevezése |
| `show vlan brief` | VLAN-ok és access portjaik |

### Legfontosabb megjegyzendő ismeretek

- A **LAN = broadcast domain**; a switch alapból **nem** választja szét, a router **igen**.
- Az **alhálózatok** csak L3 szinten választanak el; a **VLAN-ok** L2 szinten is (broadcast, flooding).
- A switch **nem** továbbít közvetlenül VLAN-ok között: ehhez **router** kell.
- Általában **egy VLAN = egy alhálózat**.
- Konfiguráció: `switchport mode access` → `switchport access vlan X` → `vlan X` → `name NÉV`, ellenőrzés: `show vlan brief`.

> **Kapcsolódó későbbi tananyag:** Day 17 – VLANs Part 2 (trunk, 802.1Q, Router on a Stick) · Day 18 – VLANs Part 3 (native VLAN, L3 switch, SVI) · Day 19 – DTP/VTP · Day 34–35 – ACL-ek · Day 46 – Voice VLAN.

---

## Quiz – Ellenőrző kérdések

**1.** Hány broadcast domain van egy VLAN nélküli switchen, amelyhez 10 PC csatlakozik?
- A) 10
- B) 1
- C) 2
- D) 0

<details><summary>Megoldás</summary>

**B) 1** – VLAN nélkül egy switch **egy broadcast domain**.

</details>

**2.** Mi szükséges a VLAN-ok közötti forgalomhoz?
- A) Semmi, a switch továbbítja
- B) Router (vagy L3 switch)
- C) Hub
- D) Trunk nélkül nem lehetséges

<details><summary>Megoldás</summary>

**B) Router (vagy L3 switch)** – A switch nem továbbít közvetlenül VLAN-ok között; **inter-VLAN routing** kell.

</details>

**3.** Melyik parancs rendel egy access portot a VLAN 20-hoz?
- A) `vlan 20`
- B) `switchport access vlan 20`
- C) `switchport trunk vlan 20`
- D) `interface vlan 20`

<details><summary>Megoldás</summary>

**B) `switchport access vlan 20`** – `switchport mode access` + **`switchport access vlan 20`**.

</details>

**4.** Hol tárolódnak a normal range VLAN-ok?
- A) running-config
- B) startup-config
- C) flash: vlan.dat
- D) NVRAM: vlan.cfg

<details><summary>Megoldás</summary>

**C) flash: vlan.dat** – A VLAN-adatbázis a flash **vlan.dat** fájljában van.

</details>

**5.** Melyik VLAN-ok nem törölhetők?
- A) 1 és 1002–1005
- B) Csak az 1
- C) 1–10
- D) 4094

<details><summary>Megoldás</summary>

**A) 1 és 1002–1005** – A **VLAN 1** és a régi technológiák **1002–1005** VLAN-jai nem törölhetők.

</details>

> 🧪 **Gyakorold:** [Day 16 Lab – VLANs Part 1](lab/LAB.md)

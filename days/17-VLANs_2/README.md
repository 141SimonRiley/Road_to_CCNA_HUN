# Day 17 – VLANs, Part 2 (VLAN-ok, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 17 |
| **Témakör** | Network Access – VLANs, Trunking (802.1Q) / IP Connectivity – Inter-VLAN routing |
| **Forrás** | [Day 17 – VLANs (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, mi a trunk port és miért kell, hogyan jelöli a 802.1Q a frame-ek VLAN-ját (TPID, PCP, DEI, VID mezők), mi a native VLAN, valamint trunk portok, engedélyezett VLAN-ok, native VLAN és a Router on a Stick (ROAS) konfigurálása. |

> **Videó fejezetei:** Introduction · Things we'll cover · Review of Topology · Trunk Ports · VLAN Tagging (ISL/802.1Q) · 802.1Q Tag (TPID, PCP, DEI, VID) · VLAN Ranges · Traffic over Trunk Ports · Native VLAN · Trunk Configuration · Modifying allowed VLANs · Native VLAN Configuration · Router on a Stick (ROAS) · ROAS Configuration · ROAS Review · Things we covered

> 🧪 **Lab:** [Day 17 Lab – VLANs Part 2 (Trunk és Router on a Stick)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Review of Topology – A kiinduló topológia](#1-review-of-topology--a-kiinduló-topológia)
2. [Trunk Ports – Trunk portok](#2-trunk-ports--trunk-portok)
3. [VLAN Tagging (ISL / 802.1Q) – VLAN-címkézés](#3-vlan-tagging-isl--8021q--vlan-címkézés)
4. [802.1Q Tag – A 802.1Q címke felépítése](#4-8021q-tag--a-8021q-címke-felépítése)
5. [VLAN Ranges – VLAN-tartományok](#5-vlan-ranges--vlan-tartományok)
6. [Traffic over Trunk Ports & Native VLAN – Forgalom a trunkön és a native VLAN](#6-traffic-over-trunk-ports--native-vlan--forgalom-a-trunkön-és-a-native-vlan)
7. [Trunk Configuration – Trunk konfigurálása](#7-trunk-configuration--trunk-konfigurálása)
8. [Modifying allowed VLANs – Engedélyezett VLAN-ok módosítása](#8-modifying-allowed-vlans--engedélyezett-vlan-ok-módosítása)
9. [Native VLAN Configuration – Native VLAN beállítása](#9-native-vlan-configuration--native-vlan-beállítása)
10. [Router on a Stick (ROAS) – Inter-VLAN routing egy interfészen](#10-router-on-a-stick-roas--inter-vlan-routing-egy-interfészen)
11. [ROAS Configuration & Review – ROAS konfigurálása és áttekintés](#11-roas-configuration--review--roas-konfigurálása-és-áttekintés)
12. [Network Engineer szempont – Trunk jó gyakorlatok](#12-network-engineer-szempont--trunk-jó-gyakorlatok)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Review of Topology – A kiinduló topológia

A Day 16-ban egy switch volt, három VLAN-nal (10 – ENGINEERING, 20 – HR, 30 – SALES), és a router **minden VLAN-hoz külön fizikai interfésszel** csatlakozott.

Most a hálózat **két switchre** bővül: ugyanaz a VLAN (pl. VLAN 10) mindkét switchen jelen van. Ha minden VLAN-nak külön kábel kellene a switchek között és a router felé is, az gyorsan elfogyasztaná a portokat:

```text
  Trunk NÉLKÜL (VLAN-onként külön kábel):

        R1
     |  |  |          ← 3 routerinterfész (VLAN 10, 20, 30)
        SW2
     |  |  |          ← 3 kábel a switchek között
        SW1

  10 VLAN = 10 kábel minden link helyett → nem skálázódik!
```

> **Megoldás:** a **trunk port**, amely egyetlen fizikai linken több VLAN forgalmát is szállítja.

---

## 2. Trunk Ports – Trunk portok

### Definíció

| Port típusa | Hány VLAN? | Hova csatlakozik tipikusan? |
|---|---|---|
| **Access port** | **Egy** VLAN | Végeszköz (PC, nyomtató, szerver) |
| **Trunk port** | **Több** VLAN | Másik switch, router (ROAS), szerver hypervisor |

A trunk porton keresztül küldött frame-eknek **jelölést (tag)** kell kapniuk, különben a fogadó switch nem tudná, melyik VLAN-ba tartoznak.

```mermaid
flowchart LR
    subgraph SW1g["SW1"]
        A10["PC – VLAN 10"]
        A30["PC – VLAN 30"]
    end
    subgraph SW2g["SW2"]
        B10["PC – VLAN 10"]
        B20["PC – VLAN 20"]
    end
    SW1g == "Trunk<br/>VLAN 10, 20, 30" === SW2g
    SW2g == "Trunk<br/>VLAN 10, 20, 30" === R1(("R1"))
```

---

## 3. VLAN Tagging (ISL / 802.1Q) – VLAN-címkézés

| Protokoll | Jellemzők |
|---|---|
| **ISL** (Inter-Switch Link) | **Cisco-saját** protokoll, a teljes frame-et becsomagolja. **Elavult**, a modern Cisco switchek már nem is támogatják. |
| **IEEE 802.1Q** („dot1q”) | **Ipari szabvány**, a frame-be egy 4 bájtos **tag** kerül. Ma szinte kizárólag ezt használják. |

> **CCNA vizsgafókusz:** az ISL-t elég ismerni névről; a **802.1Q** felépítését és működését tudni kell.

---

## 4. 802.1Q Tag – A 802.1Q címke felépítése

A 802.1Q tag **4 bájt (32 bit)** hosszú, és az Ethernet-fejlécben a **Source MAC** és a **Type/Length** mező **közé** kerül.

```text
  Címkézetlen Ethernet frame:
  +----------+----------+---------+-------------+-----+
  | Dest MAC | Src MAC  | Type    | Payload     | FCS |
  +----------+----------+---------+-------------+-----+

  802.1Q-val címkézett frame:
  +----------+----------+-----------+---------+-------------+-----+
  | Dest MAC | Src MAC  | 802.1Q    | Type    | Payload     | FCS |
  |          |          | tag (4 B) |         |             |     |
  +----------+----------+-----------+---------+-------------+-----+

  A 802.1Q tag belseje (32 bit):
  +----------------+-------+-----+---------------+
  |      TPID      |  PCP  | DEI |      VID      |
  |    16 bit      | 3 bit |1 bit|    12 bit     |
  |    0x8100      |<------- TCI (16 bit) ------>|
  +----------------+-------+-----+---------------+
```

| Mező | Méret | Jelentés |
|---|---|---|
| **TPID** (Tag Protocol Identifier) | 16 bit | Mindig **`0x8100`**. A Type mező helyén áll, így jelzi, hogy a frame **címkézett** (802.1Q). |
| **TCI** (Tag Control Information) | 16 bit | A következő három mező összefoglaló neve |
| ↳ **PCP** (Priority Code Point) | 3 bit | Frame-prioritás **QoS**-hez (**CoS**, Class of Service), 0–7. Részletesen: Day 46–47. |
| ↳ **DEI** (Drop Eligible Indicator) | 1 bit | Torlódáskor **eldobható-e** a frame (régi neve: CFI) |
| ↳ **VID** (VLAN ID) | **12 bit** | A frame **VLAN-azonosítója** – a legfontosabb mező |

> **12 bit → 2¹² = 4096** érték (0–4095). A 0 és 4095 **fenntartott**, így a használható VLAN-ok: **1–4094**.

> **CCNA vizsgafókusz:** a tag mérete (4 bájt), helye (Src MAC után), a TPID értéke (0x8100) és a VID hossza (12 bit) gyakori kérdés.

---

## 5. VLAN Ranges – VLAN-tartományok

| Tartomány | Megnevezés | Megjegyzés |
|---|---|---|
| 0, 4095 | Fenntartott | Nem használható |
| **1 – 1005** | **Normal VLANs** | 1 és 1002–1005 alapértelmezett, nem törölhető |
| **1006 – 4094** | **Extended VLANs** | Régebbi switcheken (régi VTP verziók) korlátozottan használható |

---

## 6. Traffic over Trunk Ports & Native VLAN – Forgalom a trunkön és a native VLAN

### Forgalom a trunk porton

1. A PC (access porton) **címkézetlen** frame-et küld – a végeszközök általában nem is tudnak a VLAN-okról.
2. A switch tudja, hogy a port pl. VLAN 10-ben van.
3. Amikor a frame-et **trunk porton** küldi tovább, beleteszi a **802.1Q taget VID = 10**-zel.
4. A fogadó switch a tag alapján tudja, hogy a frame VLAN 10-es, és **csak VLAN 10-es** portokon (vagy trunkökön) továbbítja; access porton kiküldve **leveszi** a taget.

```mermaid
sequenceDiagram
    participant PC as PC (VLAN 10)
    participant SW1
    participant SW2
    participant PC2 as PC2 (VLAN 10)
    PC->>SW1: címkézetlen frame (access port)
    SW1->>SW2: 802.1Q tag, VID 10 (trunk)
    SW2->>PC2: címkézetlen frame (access port, tag levéve)
```

### Native VLAN

A **native VLAN** a trunk port egyetlen olyan VLAN-ja, amelynek frame-jeit a switch **címke nélkül** küldi.

| Szabály | Részlet |
|---|---|
| Alapértelmezett native VLAN | **VLAN 1** (minden trunk porton) |
| Küldés | A native VLAN-ba tartozó frame **nem kap taget** |
| Fogadás | Ha **címkézetlen** frame érkezik trunk portra, a switch a **native VLAN-hoz** rendeli |
| Egyezés | A két végen a native VLAN-nak **meg kell egyeznie** |

**Native VLAN mismatch (eltérés):** ha SW1-en a native VLAN 10, SW2-n pedig 20, akkor SW1 a VLAN 10-es frame-et címke nélkül küldi, SW2 viszont VLAN 20-asnak veszi → a forgalom **rossz VLAN-ba** kerül, a kapcsolat elromlik. A **CDP** figyelmeztető üzenettel jelzi az eltérést.

> **Biztonság:** jó gyakorlat a native VLAN-t egy **nem használt** VLAN-ra állítani (pl. VLAN 1001), így csökken a **VLAN hopping** (double tagging) támadás esélye (Day 48).

---

## 7. Trunk Configuration – Trunk konfigurálása

### Encapsulation beállítása

Azokon a switcheken, amelyek **ISL-t és 802.1Q-t is** támogatnak, a trunk encapsulation alapból **Auto**, és így a trunk mód elutasításra kerül:

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport mode trunk
Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
```

Ezért előbb meg kell adni a 802.1Q-t:

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
```

| Parancs | Mit csinál? |
|---|---|
| `switchport trunk encapsulation dot1q` | 802.1Q címkézést állít be (csak ISL-t is ismerő switcheken szükséges) |
| `switchport mode trunk` | A portot **kifejezetten** trunk módba teszi |

> A csak 802.1Q-t ismerő switcheken (pl. Catalyst 2960) a `switchport trunk encapsulation` parancs **nem is létezik** – ott elég a `switchport mode trunk`.

### Ellenőrzés: `show interfaces trunk`

```text
SW1# show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      1

Port        Vlans allowed on trunk
Gi0/0       1-4094

Port        Vlans allowed and active in management domain
Gi0/0       1,10,30

Port        Vlans in spanning tree forwarding state and not pruned
Gi0/0       1,10,30
```

| Rész | Jelentés |
|---|---|
| **Mode `on`** | Kézzel beállított trunk (`switchport mode trunk`) |
| **Encapsulation** | 802.1q (vagy isl / n-isl) |
| **Native vlan** | A trunk native VLAN-ja |
| **Vlans allowed on trunk** | Az engedélyezett VLAN-ok (alapból **1–4094**, azaz mind) |
| **…active in management domain** | Engedélyezett **és a switchen létező** VLAN-ok |
| **…spanning tree forwarding state** | Amelyeken az STP ténylegesen továbbít (Day 20) |

> **Fontos:** a `show vlan brief` a trunk portokat **nem** listázza! A trunkökhöz a `show interfaces trunk` kell.

---

## 8. Modifying allowed VLANs – Engedélyezett VLAN-ok módosítása

Alapból minden VLAN (1–4094) átmehet a trunkön. **Biztonsági és teljesítmény** okokból érdemes csak a szükséges VLAN-okat engedni (kevesebb felesleges broadcast és flooding).

| Parancs | Hatás |
|---|---|
| `switchport trunk allowed vlan 10,30` | **Lecseréli** a listát: csak 10 és 30 |
| `switchport trunk allowed vlan add 20` | **Hozzáadja** a 20-at a meglévőkhöz |
| `switchport trunk allowed vlan remove 20` | **Eltávolítja** a 20-at |
| `switchport trunk allowed vlan all` | Visszaállítja: **minden** VLAN (1–4094) |
| `switchport trunk allowed vlan except 1-5,10` | **Mindent** enged, **kivéve** a megadottakat |
| `switchport trunk allowed vlan none` | **Egy VLAN-t sem** enged |

```text
SW1(config-if)# switchport trunk allowed vlan 10,30
SW1(config-if)# do show interfaces trunk
...
Port        Vlans allowed on trunk
Gi0/0       10,30
```

> ⚠️ **Gyakori hiba:** ha egy meglévő listához a `switchport trunk allowed vlan 20` paranccsal (az `add` kulcsszó **nélkül**) próbálsz VLAN-t adni, a parancs **felülírja** a listát, és a 10, 30 kiesik → kimarad a forgalom. Bővítéshez mindig **`add`**!

> **Tipp:** ha egy VLAN csak az egyik switchen van végeszközökkel, és a másik oldalon nincs rá szükség (és routerhez sem kell), azt nem kell átengedni a trunkön.

---

## 9. Native VLAN Configuration – Native VLAN beállítása

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk native vlan 1001

SW2(config)# interface g0/0
SW2(config-if)# switchport trunk native vlan 1001
```

```text
SW1# show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi0/0       on               802.1q         trunking      1001
```

- A native VLAN-t **mindkét oldalon** azonosra kell állítani.
- Amíg csak az egyik oldal van átállítva, a **CDP** native VLAN mismatch hibát naplóz:

```text
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/0 (1001), with SW2 GigabitEthernet0/0 (1).
```

> A native VLAN-nak **nem kell** szerepelnie a switch VLAN-adatbázisában ahhoz, hogy beállítsd; jó gyakorlat egy **nem használt** VLAN-ra tenni.

---

## 10. Router on a Stick (ROAS) – Inter-VLAN routing egy interfészen

### Definíció

A **Router on a Stick (ROAS)** az inter-VLAN routing egyik módja: a router **egyetlen fizikai interfészen** keresztül csatlakozik a switch **trunk** portjához, és ezt az interfészt **alinterfészekre (subinterface)** bontja – VLAN-onként egyre.

```mermaid
flowchart TB
    R1["R1 G0/0<br/>G0/0.10 – 192.168.1.62<br/>G0/0.20 – 192.168.1.126<br/>G0/0.30 – 192.168.1.190"]
    SW2(("SW2"))
    R1 == "Trunk (802.1Q)<br/>VLAN 10, 20, 30" === SW2
    SW2 --- H["HR PC (VLAN 20)"]
    SW2 --- E["ENG PC (VLAN 10)"]
    SW2 == "Trunk" === SW1(("SW1"))
    SW1 --- S["SALES PC (VLAN 30)"]
```

| | Day 16 megoldás | ROAS |
|---|---|---|
| Router–switch kábelek | VLAN-onként egy | **Egy** |
| Switch port a router felé | Access (VLAN-onként) | **Trunk** |
| Router oldal | Fizikai interfészek | **Subinterface-ek** |
| Hátrány | Sok port kell | Az egy link sávszélessége közös (szűk keresztmetszet lehet) |

### Hogyan működik?

- A router **címkézett** frame-et fogad: a **VID** alapján dönti el, melyik subinterface „kapta”.
- Kifelé a router a subinterface VLAN-jával **felcímkézi** a frame-et.
- A subinterface-ek **logikailag** úgy viselkednek, mint külön fizikai interfészek: saját IP-cím, saját connected/local route.

---

## 11. ROAS Configuration & Review – ROAS konfigurálása és áttekintés

### Switch oldal

```text
SW2(config)# interface g0/1
SW2(config-if)# switchport trunk encapsulation dot1q
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
```

### Router oldal

```text
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.1.62 255.255.255.192
R1(config-subif)# interface g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.1.126 255.255.255.192
R1(config-subif)# interface g0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 192.168.1.190 255.255.255.192
```

| Parancs | Mit csinál? |
|---|---|
| `interface g0/0.10` | Létrehozza a **subinterface**-t (`.10`) és belép (`config-subif`) |
| `encapsulation dot1q 10` | A subinterface a **VLAN 10**-es címkézett frame-eket kezeli |
| `ip address …` | A VLAN **gateway** címe |
| `no shutdown` (fizikai interfészen) | A fizikai interfészt kell bekapcsolni; a subinterface-ek követik |

> A subinterface száma (`.10`) **nem kell**, hogy egyezzen a VLAN ID-vel, de **erősen ajánlott** az átláthatóság miatt. A tényleges VLAN-t az `encapsulation dot1q <vlan>` határozza meg!

### Ellenőrzés

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.1.62    YES manual up                    up
GigabitEthernet0/0.20  192.168.1.126   YES manual up                    up
GigabitEthernet0/0.30  192.168.1.190   YES manual up                    up

R1# show ip route
...
C   192.168.1.0/26 is directly connected, GigabitEthernet0/0.10
L   192.168.1.62/32 is directly connected, GigabitEthernet0/0.10
C   192.168.1.64/26 is directly connected, GigabitEthernet0/0.20
L   192.168.1.126/32 is directly connected, GigabitEthernet0/0.20
C   192.168.1.128/26 is directly connected, GigabitEthernet0/0.30
L   192.168.1.190/32 is directly connected, GigabitEthernet0/0.30
```

### ROAS Review – áttekintés

- A ROAS egyetlen fizikai routerinterfészen végzi az **inter-VLAN routingot**.
- A switch router felé néző portja **trunk**.
- A router minden VLAN-hoz egy **subinterface**-t kap: `encapsulation dot1q <vlan>` + IP-cím.
- A router a VID alapján rendeli a frame-et a megfelelő subinterface-hez, és kifelé a subinterface VLAN-jával címkéz.
- A native VLAN kezelése a routeren (és az L3 switch / SVI alternatíva) a **Day 18** témája.

> **CCNA vizsgafókusz:** tudd felírni a ROAS konfigurációt fejből, és tudj hibát találni benne (pl. rossz `encapsulation dot1q` szám, a switch port nem trunk, a VLAN nincs engedélyezve a trunkön, a fizikai interfész `shutdown`).

---

## 12. Network Engineer szempont – Trunk jó gyakorlatok

- Trunköket **mindig kézzel** állíts be (`switchport mode trunk`), ne hagyd a DTP-re (Day 19).
- Csak a **szükséges VLAN-okat** engedd a trunkön (`allowed vlan`), és bővítéshez **mindig `add`**-ot használj – éles hálózatban az `add` lehagyása kiesést okoz.
- A **native VLAN** legyen egy **nem használt** VLAN (pl. 1001) a trunk **mindkét** végén; a VLAN 1-et ne használd felhasználói forgalomra.
- Hibakereséskor a sorrend: `show interfaces trunk` (mód, native VLAN, allowed lista) → `show vlan brief` (létezik-e a VLAN) → routeren `show ip interface brief` és `show running-config interface g0/0.10`.
- Nagyobb hálózatban a ROAS helyett **L3 switch + SVI** a jellemző (Day 18) – a ROAS kis telephelyeken és laborban gyakori.

Hasznos ellenőrző parancsok:

```text
show interfaces trunk                    ← trunk portok, native VLAN, allowed VLAN-ok
show interfaces g0/0 switchport          ← adminisztratív / működési mód, encapsulation
show vlan brief                          ← VLAN-ok (trunk portokat NEM listázza!)
show ip interface brief                  ← routeren a subinterface-ek
show running-config | section interface  ← subinterface konfiguráció
```

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Access port | Egy VLAN, végeszköz felé, címkézetlen |
| Trunk port | Több VLAN egy linken, címkézett frame-ek |
| ISL | Cisco-saját, elavult |
| 802.1Q | Szabvány, 4 bájtos tag a Src MAC és a Type között |
| TPID | 16 bit, mindig 0x8100 |
| PCP / DEI | 3 bit prioritás (CoS) / 1 bit eldobhatóság |
| VID | 12 bit → VLAN 1–4094 (0 és 4095 fenntartott) |
| Normal / extended range | 1–1005 / 1006–4094 |
| Native VLAN | Címkézetlen VLAN a trunkön, alapból VLAN 1, két végen egyezzen |
| `switchport trunk encapsulation dot1q` | ISL-t is ismerő switchen a trunk előtt kötelező |
| `switchport mode trunk` | Trunk mód |
| `switchport trunk allowed vlan …` | Lista / `add` / `remove` / `all` / `except` / `none` |
| `switchport trunk native vlan X` | Native VLAN beállítása |
| `show interfaces trunk` | Trunkök ellenőrzése |
| ROAS | Egy fizikai interfész, subinterface-ek, switch oldalon trunk |
| `encapsulation dot1q X` | Subinterface → VLAN X |

### Legfontosabb megjegyzendő ismeretek

- A **trunk** egy linken több VLAN-t szállít; a frame-eket **802.1Q** taggel jelöli.
- A 802.1Q tag **4 bájt**: TPID (0x8100) + TCI (PCP 3 bit, DEI 1 bit, **VID 12 bit**).
- A **native VLAN** frame-jei **címkézetlenek**; a két végen egyeznie kell, és érdemes nem használt VLAN-ra állítani.
- Az `allowed vlan` lista bővítéséhez **`add`**, különben felülíródik.
- A `show vlan brief` a trunköket **nem** mutatja – erre a `show interfaces trunk` való.
- **ROAS:** `interface g0/0.X` → `encapsulation dot1q X` → `ip address`, a switch port pedig trunk.

> **Kapcsolódó későbbi tananyag:** Day 18 – VLANs Part 3 (native VLAN a routeren, L3 switch, SVI) · Day 19 – DTP/VTP · Day 20–22 – STP · Day 46–47 – QoS (PCP/CoS) · Day 48 – Security Fundamentals (VLAN hopping).

> 🧪 **Gyakorold:** [Day 17 Lab – VLANs Part 2 (Trunk és Router on a Stick)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mekkora a 802.1Q tag, és hova kerül?
- A) 2 bájt, a cél MAC elé
- B) 4 bájt, a forrás MAC és a Type mező közé
- C) 4 bájt, az FCS után
- D) 8 bájt, a payload elé

<details><summary>Megoldás</summary>

**B) 4 bájt, a forrás MAC és a Type mező közé** – **4 bájt**, a Src MAC és a Type/Length között.

</details>

**2.** Mi a TPID értéke 802.1Q tagben?
- A) 0x0800
- B) 0x8100
- C) 0x86DD
- D) 0x0806

<details><summary>Megoldás</summary>

**B) 0x8100** – **0x8100** – ez jelzi a címkézett frame-et.

</details>

**3.** Mi történik a native VLAN-ba tartozó frame-ekkel a trunkön?
- A) Dupla címkét kapnak
- B) Címke nélkül mennek át
- C) Eldobódnak
- D) ISL-lel címkéződnek

<details><summary>Megoldás</summary>

**B) Címke nélkül mennek át** – A **native VLAN** frame-jei címkézetlenek.

</details>

**4.** A trunkön a 10 és 20 engedélyezett. Melyik parancs adja hozzá a 30-at a többi megtartásával?
- A) `switchport trunk allowed vlan 30`
- B) `switchport trunk allowed vlan add 30`
- C) `switchport trunk allowed vlan all`
- D) `switchport trunk native vlan 30`

<details><summary>Megoldás</summary>

**B) `switchport trunk allowed vlan add 30`** – **`add`** nélkül a lista felülíródna csak a 30-ra.

</details>

**5.** ROAS-nál mit csinál az `encapsulation dot1q 20` parancs a G0/0.20 subinterface-en?
- A) Native VLAN-ra állítja
- B) A subinterface a VLAN 20-as címkézett frame-eket kezeli
- C) Létrehozza a VLAN 20-at a switchen
- D) Kikapcsolja a trunköt

<details><summary>Megoldás</summary>

**B) A subinterface a VLAN 20-as címkézett frame-eket kezeli** – A VLAN-t az **encapsulation** parancs adja meg, a subinterface száma csak megállapodás.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

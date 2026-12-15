# Day 18 – VLANs, Part 3 (VLAN-ok, 3. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 18 |
| **Témakör** | Network Access – VLANs, Trunking / IP Connectivity – Inter-VLAN routing |
| **Forrás** | [Day 18 – VLANs (Part 3)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, hogyan kezeli a router a native VLAN-t (ROAS mellett), mi a Layer 3 (multilayer) switch, hogyan működik az inter-VLAN routing SVI-okkal, mit jelent a routed port (`no switchport`), és milyen feltételekkel lesz egy SVI `up/up`. |

> **Videó fejezetei:** Introduction · Things we'll cover · Native VLAN on a Router · Configuring Native VLAN on a Router · Wireshark Analysis (SW2 → R1, R1 → SW2) · Intro to Layer 3 (Multilayer) Switches · Layer 3 Switch Characteristics · Inter-VLAN Routing via SVI · R1 Configuration · SW2 Layer 3 Connection Configuration · SVI Configuration · Requirements for an SVI to be 'up/up' · Inter-VLAN Routing via SVI Summary · Things we covered

> 🧪 **Lab:** [Day 18 Lab – Multilayer Switching (Inter-VLAN routing SVI-okkal)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Native VLAN on a Router – Native VLAN a routeren](#1-native-vlan-on-a-router--native-vlan-a-routeren)
2. [Configuring Native VLAN on a Router – Native VLAN beállítása a routeren](#2-configuring-native-vlan-on-a-router--native-vlan-beállítása-a-routeren)
3. [Wireshark Analysis – Mit látunk a linken?](#3-wireshark-analysis--mit-látunk-a-linken)
4. [Layer 3 (Multilayer) Switches – Többrétegű switchek](#4-layer-3-multilayer-switches--többrétegű-switchek)
5. [Inter-VLAN Routing via SVI – Inter-VLAN routing SVI-okkal](#5-inter-vlan-routing-via-svi--inter-vlan-routing-svi-okkal)
6. [R1 Configuration – A router átállítása](#6-r1-configuration--a-router-átállítása)
7. [SW2 Layer 3 Connection – Routed port és `ip routing`](#7-sw2-layer-3-connection--routed-port-és-ip-routing)
8. [SVI Configuration – SVI-ok konfigurálása](#8-svi-configuration--svi-ok-konfigurálása)
9. [Requirements for an SVI to be 'up/up' – Mikor működik az SVI?](#9-requirements-for-an-svi-to-be-upup--mikor-működik-az-svi)
10. [Inter-VLAN Routing via SVI Summary – Áttekintés](#10-inter-vlan-routing-via-svi-summary--áttekintés)
11. [Network Engineer szempont – ROAS vagy SVI?](#11-network-engineer-szempont--roas-vagy-svi)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Native VLAN on a Router – Native VLAN a routeren

A Day 17-ben láttuk: a trunk **native VLAN**-jába tartozó frame-ek **címke nélkül** mennek át a linken. ROAS esetén a router is a trunk egyik vége, ezért neki is tudnia kell, melyik VLAN a native.

Jeremy példájában a switcheken a native VLAN-t **VLAN 10**-re állítja (ez egy *használt* VLAN – csak a működés bemutatására; élesben a native VLAN legyen nem használt VLAN).

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk native vlan 10
SW2(config)# interface range g0/0 - 1
SW2(config-if-range)# switchport trunk native vlan 10
```

**Probléma:** SW2 a VLAN 10-es frame-eket most **címkézetlenül** küldi R1 felé. R1 G0/0.10 subinterface-e viszont **VID 10-es címkét** vár → a címkézetlen frame-et nem rendeli hozzá, a VLAN 10-es forgalom elromlik.

---

## 2. Configuring Native VLAN on a Router – Native VLAN beállítása a routeren

Két megoldás van:

### 1. módszer – `native` kulcsszó a subinterface-en

```text
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10 native
```

A subinterface ettől kezdve a **címkézetlen** frame-eket fogadja, és kifelé is **címke nélkül** küld.

### 2. módszer – IP-cím a fizikai interfészen

```text
R1(config)# no interface g0/0.10
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.62 255.255.255.192
```

A **fizikai** interfész kezeli a címkézetlen (native VLAN) forgalmat, a többi VLAN pedig marad a subinterface-eken.

| Módszer | Konfiguráció | Megjegyzés |
|---|---|---|
| Subinterface | `encapsulation dot1q <vlan> native` | Átlátható, minden VLAN subinterface-en |
| Fizikai interfész | `ip address` a `g0/0`-n | Működik, de kevésbé egyértelmű |

> **CCNA vizsgafókusz:** mindkét módszert ismerni kell; a router native VLAN-jának meg kell egyeznie a switch trunk native VLAN-jával.

---

## 3. Wireshark Analysis – Mit látunk a linken?

| Irány | VLAN 10 (native) frame | VLAN 20 / 30 frame |
|---|---|---|
| **SW2 → R1** | **Nincs** 802.1Q tag | 802.1Q tag, VID 20 / 30 |
| **R1 → SW2** (native beállítva) | **Nincs** 802.1Q tag | 802.1Q tag, VID 20 / 30 |

```text
  Címkézetlen (native VLAN 10):
  | Dest MAC | Src MAC | Type 0x0800 (IPv4) | ... |

  Címkézett (VLAN 20):
  | Dest MAC | Src MAC | 802.1Q: TPID 0x8100, VID 20 | Type 0x0800 | ... |
```

> **Tanulság:** a native VLAN frame-jei **mindkét irányban** címke nélkül utaznak, ha mindkét oldal helyesen van beállítva.

---

## 4. Layer 3 (Multilayer) Switches – Többrétegű switchek

### Definíció

A **Layer 3 switch** (multilayer switch) olyan switch, amely a **kapcsolás (L2)** mellett **routingra (L3)** is képes – „switch és router egyben”.

| Jellemző | Magyarázat |
|---|---|
| Kapcsolás | Mint egy normál switch: access/trunk portok, VLAN-ok, MAC-tábla |
| Routing | Saját routing tábla, IP-címek interfészeken |
| **SVI** (Switch Virtual Interface) | Virtuális interfész egy VLAN-hoz (`interface vlan10`) – ez a VLAN **gateway**-e |
| **Routed port** | Fizikai port, amely `no switchport`-tal **routerportként** működik (IP-cím rakható rá) |
| Teljesítmény | A routing hardverben történik, gyorsabb, mint a ROAS egy linkje |

> Egy **L2 switch** is kaphat SVI-t (pl. menedzsment IP-nek, Day 9), de **routolni** csak az L3 switch tud.

---

## 5. Inter-VLAN Routing via SVI – Inter-VLAN routing SVI-okkal

A ROAS-nál minden VLAN-közi forgalom az egyetlen trunk linken megy R1-ig és vissza → **szűk keresztmetszet**. L3 switchnél a VLAN-ok közötti routingot **maga a switch** végzi.

```mermaid
flowchart TB
    INT(("Internet")) --- R1["R1<br/>G0/0: 192.168.1.193/30"]
    R1 -- "Routed link<br/>192.168.1.192/30" --- SW2["SW2 (L3 switch)<br/>G0/1 routed port: .194<br/>SVI Vlan10: 192.168.1.62<br/>SVI Vlan20: 192.168.1.126<br/>SVI Vlan30: 192.168.1.190"]
    SW2 == "Trunk" === SW1(("SW1"))
    SW2 --- E["ENG PC (VLAN 10)"]
    SW2 --- H["HR PC (VLAN 20)"]
    SW1 --- S["SALES PC (VLAN 30)"]
```

| Elem | Szerep |
|---|---|
| **SVI-ok** (Vlan10, 20, 30) | A PC-k **default gateway**-ei az L3 switchen |
| SW2 G0/1 | **Routed port**, pont-pont L3 link R1 felé (/30) |
| R1 | Az internet felé vezető út; a VLAN-ok közötti routingban már **nem** vesz részt |

---

## 6. R1 Configuration – A router átállítása

A ROAS subinterface-eket törölni kell, és G0/0 egyszerű pont-pont routerinterfész lesz.

```text
R1(config)# default interface g0/0
R1(config)# no interface g0/0.10
R1(config)# no interface g0/0.20
R1(config)# no interface g0/0.30
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.193 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 192.168.1.0 255.255.255.0 192.168.1.194
```

| Parancs | Mit csinál? |
|---|---|
| `default interface g0/0` | Az interfész konfigurációját **alapértékre** állítja |
| `no interface g0/0.X` | Törli a subinterface-t |
| `ip route 192.168.1.0 255.255.255.0 192.168.1.194` | Visszaút a belső VLAN-ok felé (az L3 switchen keresztül) |

> A `default interface` a subinterface-eket nem törli; ezeket külön `no interface` paranccsal kell eltávolítani (amíg nincs újraindítás, `deleted` állapotban látszhatnak).

---

## 7. SW2 Layer 3 Connection – Routed port és `ip routing`

```text
SW2(config)# default interface g0/1
SW2(config)# ip routing
SW2(config)# interface g0/1
SW2(config-if)# no switchport
SW2(config-if)# ip address 192.168.1.194 255.255.255.252
SW2(config-if)# exit
SW2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.193
```

| Parancs | Mit csinál? |
|---|---|
| `ip routing` | **Bekapcsolja** az L3 routingot a switchen – enélkül nem routol! |
| `no switchport` | A portot **L2 switchportból routed porttá** alakítja |
| `ip address …` | IP-cím a routed porton |
| `ip route 0.0.0.0 0.0.0.0 192.168.1.193` | Default route R1 felé |

```text
SW2# show interfaces status
Port      Name   Status       Vlan       Duplex  Speed Type
Gi0/0            connected    trunk      a-full  auto  RJ45
Gi0/1            connected    routed     a-full  auto  RJ45
...
```

> A routed port a `show interfaces status` Vlan oszlopában **`routed`**-ként jelenik meg.

---

## 8. SVI Configuration – SVI-ok konfigurálása

```text
SW2(config)# interface vlan10
SW2(config-if)# ip address 192.168.1.62 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# interface vlan20
SW2(config-if)# ip address 192.168.1.126 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# interface vlan30
SW2(config-if)# ip address 192.168.1.190 255.255.255.192
SW2(config-if)# no shutdown
```

- Az SVI-ok **alapból `shutdown`** állapotban vannak → kell a `no shutdown`.
- Az SVI IP-címe a VLAN-ban lévő PC-k **default gateway**-e (ugyanazok a címek, mint korábban R1 subinterface-ein, így a PC-ken nem kell semmit átállítani).

```text
SW2# show ip route
Gateway of last resort is 192.168.1.193 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 192.168.1.193
      192.168.1.0/24 is variably subnetted, 8 subnets, 3 masks
C        192.168.1.0/26 is directly connected, Vlan10
L        192.168.1.62/32 is directly connected, Vlan10
C        192.168.1.64/26 is directly connected, Vlan20
L        192.168.1.126/32 is directly connected, Vlan20
C        192.168.1.128/26 is directly connected, Vlan30
L        192.168.1.190/32 is directly connected, Vlan30
C        192.168.1.192/30 is directly connected, GigabitEthernet0/1
L        192.168.1.194/32 is directly connected, GigabitEthernet0/1
```

---

## 9. Requirements for an SVI to be 'up/up' – Mikor működik az SVI?

| # | Feltétel |
|---|---|
| 1 | A **VLAN létezik** a switchen (az SVI létrehozása **nem** hozza létre automatikusan a VLAN-t!) |
| 2 | Van legalább egy **up/up access port** az adott VLAN-ban, **vagy** egy **up/up trunk port**, amely engedi a VLAN-t (és az STP forwarding állapotban van) |
| 3 | A **VLAN nincs leállítva** (`shutdown` VLAN-konfigurációs módban) |
| 4 | Az **SVI nincs leállítva** (`no shutdown` kell, mert alapból shutdown) |

```text
SW2# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Vlan10                 192.168.1.62    YES manual up                    up
Vlan20                 192.168.1.126   YES manual up                    up
Vlan30                 192.168.1.190   YES manual up                    up
GigabitEthernet0/1     192.168.1.194   YES manual up                    up
```

> **CCNA vizsgafókusz:** tipikus hibakeresős kérdés: „Miért `down/down` az SVI?” → nem létezik a VLAN, nincs aktív port a VLAN-ban, vagy az SVI/VLAN shutdown.

---

## 10. Inter-VLAN Routing via SVI Summary – Áttekintés

1. `ip routing` – routing bekapcsolása az L3 switchen.
2. Router felé: **routed port** (`no switchport` + `ip address`) vagy ROAS helyett pont-pont L3 link.
3. VLAN-onként egy **SVI** (`interface vlanX` + `ip address` + `no shutdown`).
4. Default route a router felé; a routeren visszaút a belső hálózatok felé.
5. A PC-k gateway-e az SVI címe.

```mermaid
flowchart LR
    A["ENG PC<br/>VLAN 10"] -- "1. gateway: Vlan10 SVI" --> B["SW2 L3 switch<br/>routing tábla"]
    B -- "2. Vlan20 SVI-n ki" --> C["HR PC<br/>VLAN 20"]
    B -. "Internet felé:<br/>default route → R1" .-> D["R1"]
```

> A VLAN-közi forgalom így **el sem jut R1-ig** – gyorsabb és nincs egyetlen trunk-link szűk keresztmetszet.

---

## 11. Network Engineer szempont – ROAS vagy SVI?

| | ROAS | L3 switch + SVI |
|---|---|---|
| Hardver | Router + L2 switch | L3 switch |
| Inter-VLAN forgalom | A router egy linkjén oda-vissza | A switch hardverében |
| Skálázhatóság | Kis hálózat, labor, kis telephely | **Vállalati campus** szabvány megoldás |
| Konfiguráció | Subinterface-ek | SVI-ok + `ip routing` |

- Valós hálózatban a **distribution/core** L3 switchek SVI-jai a gateway-ek (gyakran HSRP-vel redundánsan, Day 29).
- Ne felejtsd el az **`ip routing`**-ot – a leggyakoribb hiba, hogy az SVI-ok up/up, mégsem routol a switch.
- Ha az SVI `down`, először nézd: `show vlan brief` (létezik-e a VLAN, van-e benne port), `show interfaces trunk`.
- A native VLAN élesben legyen **nem használt** VLAN; a Day 18 példája (native = VLAN 10) csak demonstráció.

Hasznos ellenőrző parancsok:

```text
show ip interface brief       ← SVI-ok és routed portok állapota
show ip route                 ← connected route-ok a Vlan interfészekre
show interfaces status        ← routed portok ("routed")
show interfaces vlan10        ← egy SVI részletei
show running-config | include ip routing
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Native VLAN a routeren (1) | `encapsulation dot1q X native` a subinterface-en |
| Native VLAN a routeren (2) | IP-cím a fizikai interfészen |
| Native VLAN frame | Mindkét irányban címkézetlen |
| L3 (multilayer) switch | Kapcsol és routol is |
| SVI | `interface vlanX` – virtuális L3 interfész, a VLAN gateway-e |
| Routed port | `no switchport` + `ip address` |
| `ip routing` | Routing bekapcsolása L3 switchen |
| SVI alapállapot | `shutdown` → `no shutdown` kell |
| SVI up/up feltételek | VLAN létezik · aktív access/trunk port a VLAN-ban · VLAN nincs shutdown · SVI nincs shutdown |
| `default interface` | Interfész alapértékre állítása |

### Legfontosabb megjegyzendő ismeretek

- A router native VLAN-ja: **`encapsulation dot1q X native`** vagy IP a **fizikai** interfészen; egyezzen a switch native VLAN-jával.
- Az **L3 switch** az **SVI**-okon keresztül routol a VLAN-ok között – ez a vállalati gyakorlat.
- **`ip routing`** nélkül az L3 switch nem routol; **`no switchport`** = routed port.
- Az SVI alapból **shutdown**, és csak akkor **up/up**, ha a VLAN létezik és van benne aktív port.

> **Kapcsolódó későbbi tananyag:** Day 19 – DTP/VTP · Day 20–22 – STP (trunk forwarding állapot) · Day 29 – FHRP (HSRP az SVI-okon) · Day 52 – LAN Architectures (core/distribution L3 switchek).

> 🧪 **Gyakorold:** [Day 18 Lab – Multilayer Switching (Inter-VLAN routing SVI-okkal)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Hogyan állítható be ROAS-nál, hogy a router VLAN 10-et native VLAN-ként kezelje?
- A) `switchport trunk native vlan 10`
- B) `encapsulation dot1q 10 native` a subinterface-en
- C) `vlan 10 native`
- D) `ip routing`

<details><summary>Megoldás</summary>

**B) `encapsulation dot1q 10 native` a subinterface-en** – A **`native`** kulcsszó a subinterface-en (vagy IP-cím a fizikai interfészen).

</details>

**2.** Melyik paranccsal kapcsolod be a routingot egy L3 switchen?
- A) `router enable`
- B) `ip routing`
- C) `no switchport`
- D) `routing on`

<details><summary>Megoldás</summary>

**B) `ip routing`** – **`ip routing`** nélkül az L3 switch nem routol.

</details>

**3.** Mit csinál a `no switchport` parancs?
- A) Letiltja a portot
- B) A portot routed porttá alakítja (IP-cím adható neki)
- C) Trunkké teszi
- D) Törli a VLAN-t

<details><summary>Megoldás</summary>

**B) A portot routed porttá alakítja (IP-cím adható neki)** – A **routed port** úgy viselkedik, mint egy routerinterfész.

</details>

**4.** Egy SVI (`interface vlan30`) `down/down`. Mi lehet az oka?
- A) Az `ip routing` hiányzik
- B) A VLAN 30 nem létezik, vagy nincs benne aktív port
- C) A trunk native VLAN-ja 1
- D) Az SVI-nek nincs leírása

<details><summary>Megoldás</summary>

**B) A VLAN 30 nem létezik, vagy nincs benne aktív port** – SVI up/up feltételei: a **VLAN létezik**, van **aktív access/trunk port** a VLAN-ban, a VLAN és az SVI nincs shutdown.

</details>

**5.** Milyen állapotban jön létre egy új SVI?
- A) up/up
- B) Shutdown (administratively down)
- C) err-disabled
- D) Blocking

<details><summary>Megoldás</summary>

**B) Shutdown (administratively down)** – Az SVI-ok alapból **shutdown** állapotúak → `no shutdown` kell.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

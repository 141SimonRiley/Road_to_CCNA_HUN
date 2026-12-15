# Day 19 – DTP / VTP (DTP és VTP)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 19 |
| **Témakör** | Network Access – Trunking (DTP), VLAN-kezelés (VTP) |
| **Forrás** | [Day 19 – DTP/VTP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni, hogyan egyezteti a DTP a trunk/access módot és a trunk encapsulationt, ismerni a DTP módokat és a kombinációs táblázatot, a DTP letiltását, valamint a VTP működését (server, client, transparent, domain, revision number, verziók) és veszélyeit. |

> **Videó fejezetei:** Introduction · Things we'll cover · DTP Intro · DTP Configuration · DTP Modes · DTP Mode Chart · Disabling DTP · Trunk Encapsulation Negotiation via DTP · VTP Intro · VTP Servers/Clients · VTP Demonstration/Configuration · VTP Transparent · VTP Version Configuration · VTP Summary · Things we covered

> 🧪 **Lab:** [Day 19 Lab – DTP / VTP](lab/LAB.md) (Packet Tracer, feladat megoldással)

> **Megjegyzés:** a DTP és a VTP már **nem** szerepel kifejezetten a CCNA 200-301 vizsgatémák között, de a gyakorlatban (és a régi hálózatokban) gyakran találkozol velük, és segítenek megérteni, miért kell a portokat kézzel konfigurálni.

---

## Tartalom

1. [DTP Intro – Mi a DTP?](#1-dtp-intro--mi-a-dtp)
2. [DTP Configuration & Modes – DTP módok](#2-dtp-configuration--modes--dtp-módok)
3. [DTP Mode Chart – Kombinációs táblázat](#3-dtp-mode-chart--kombinációs-táblázat)
4. [Disabling DTP – A DTP letiltása](#4-disabling-dtp--a-dtp-letiltása)
5. [Trunk Encapsulation Negotiation via DTP – Encapsulation egyeztetése](#5-trunk-encapsulation-negotiation-via-dtp--encapsulation-egyeztetése)
6. [VTP Intro – Mi a VTP?](#6-vtp-intro--mi-a-vtp)
7. [VTP Servers / Clients – VTP szerepek](#7-vtp-servers--clients--vtp-szerepek)
8. [VTP Demonstration / Configuration – VTP konfigurálása](#8-vtp-demonstration--configuration--vtp-konfigurálása)
9. [VTP Transparent – Átlátszó mód](#9-vtp-transparent--átlátszó-mód)
10. [VTP Version Configuration – VTP verziók](#10-vtp-version-configuration--vtp-verziók)
11. [Network Engineer szempont – DTP és VTP a gyakorlatban](#11-network-engineer-szempont--dtp-és-vtp-a-gyakorlatban)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. DTP Intro – Mi a DTP?

### Definíció

A **DTP** (Dynamic Trunking Protocol) egy **Cisco-saját** protokoll, amellyel a switchek **automatikusan egyeztetik**, hogy két switch közötti link **trunk** vagy **access** legyen – kézi `switchport mode trunk` / `access` nélkül.

| Jellemző | Részlet |
|---|---|
| Gyártó | Cisco-saját |
| Alapállapot | A Cisco switchportokon **alapból be van kapcsolva** |
| Routerek | A routerek **nem** támogatják a DTP-t |
| Biztonság | Kockázat: egy támadó a gépével trunköt egyeztethet, és minden VLAN forgalmához hozzáférhet (**switch spoofing**) |

> **Jó gyakorlat:** a DTP-t **minden** porton tiltsd le, és a portokat **kézzel** állítsd access vagy trunk módba.

---

## 2. DTP Configuration & Modes – DTP módok

```text
SW1(config-if)# switchport mode ?
  access        Set trunking mode to ACCESS unconditionally
  dot1q-tunnel  set trunking mode to TUNNEL unconditionally
  dynamic       Set trunking mode to dynamically negotiate access or trunk mode
  private-vlan  Set private-vlan mode
  trunk         Set trunking mode to TRUNK unconditionally

SW1(config-if)# switchport mode dynamic ?
  auto       Set trunking mode dynamic negotiation parameter to AUTO
  desirable  Set trunking mode dynamic negotiation parameter to DESIRABLE
```

| Mód | Viselkedés |
|---|---|
| `switchport mode access` | **Mindenképp** access port (DTP-t sem küld) |
| `switchport mode trunk` | **Mindenképp** trunk port (de DTP-t még küld!) |
| `switchport mode dynamic desirable` | **Aktívan** próbál trunköt kialakítani; trunk lesz, ha a szomszéd trunk, desirable vagy auto |
| `switchport mode dynamic auto` | **Passzív**: nem kezdeményez, de trunk lesz, ha a szomszéd trunk vagy desirable |

| Switch | Alapértelmezett mód |
|---|---|
| Újabb switchek (pl. Catalyst 2960, 3650) | **dynamic auto** |
| Régebbi switchek (pl. 3550) | **dynamic desirable** |

### Ellenőrzés

```text
SW1# show interfaces g0/0 switchport
Name: Gi0/0
Switchport: Enabled
Administrative Mode: dynamic auto
Operational Mode: static access
Administrative Trunking Encapsulation: negotiate
Operational Trunking Encapsulation: native
Negotiation of Trunking: On
Access Mode VLAN: 1 (default)
Trunking Native Mode VLAN: 1 (default)
...
```

| Sor | Jelentés |
|---|---|
| **Administrative Mode** | Amit beállítottunk (pl. dynamic auto) |
| **Operational Mode** | Ami ténylegesen működik (pl. static access vagy trunk) |
| **Negotiation of Trunking** | Fut-e a DTP |

---

## 3. DTP Mode Chart – Kombinációs táblázat

| | **Trunk** | **Dynamic Desirable** | **Dynamic Auto** | **Access** |
|---|---|---|---|---|
| **Trunk** | Trunk | Trunk | Trunk | ❌ Hibás konfiguráció |
| **Dynamic Desirable** | Trunk | Trunk | Trunk | Access |
| **Dynamic Auto** | Trunk | Trunk | **Access** | Access |
| **Access** | ❌ Hibás konfiguráció | Access | Access | Access |

> **Kulcs:** két **dynamic auto** port **access** lesz (mindkettő passzív, senki nem kezdeményez). A **trunk + access** kombináció nem működik helyesen – kerülendő.

> **CCNA vizsgafókusz:** a táblázatot érdemes megjegyezni; tipikus kérdés: „Mi lesz a link működési módja, ha az egyik oldal dynamic auto, a másik dynamic desirable?” → **trunk**.

---

## 4. Disabling DTP – A DTP letiltása

| Módszer | Parancs |
|---|---|
| Access porton | `switchport mode access` – ez **kikapcsolja** a DTP-t |
| Trunk porton | `switchport nonegotiate` – a `switchport mode trunk` mellett le kell tiltani külön |

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate
SW1(config-if)# do show interfaces g0/0 switchport | include Negotiation
Negotiation of Trunking: Off
```

A DTP-keretek küldése: **ISL** esetén a **VLAN 1**-ben, **802.1Q** esetén a **native VLAN**-ban történik.

---

## 5. Trunk Encapsulation Negotiation via DTP – Encapsulation egyeztetése

Azokon a switcheken, amelyek ISL-t és 802.1Q-t is ismernek, a DTP az **encapsulationt** is egyezteti:

```text
SW1(config-if)# switchport trunk encapsulation negotiate     ← alapértelmezett
```

| Szabály | Részlet |
|---|---|
| Ha mindkét switch ismeri az **ISL**-t | Az **ISL**-t választják (előnyben van) |
| Ha valamelyik csak 802.1Q-t ismer | **802.1Q** |

> Ezért a trunk konfigurálásakor (Day 17) érdemes **kifejezetten** megadni: `switchport trunk encapsulation dot1q`.

---

## 6. VTP Intro – Mi a VTP?

### Definíció

A **VTP** (VLAN Trunking Protocol) egy **Cisco-saját** protokoll, amellyel a VLAN-okat **egy központi switchen (VTP server)** lehet létrehozni, módosítani és törölni, a többi switch (**VTP client**) pedig **automatikusan szinkronizálja** a VLAN-adatbázisát.

| Jellemző | Részlet |
|---|---|
| Cél | Ne kelljen minden switchen kézzel létrehozni ugyanazokat a VLAN-okat |
| Verziók | **1, 2, 3** |
| Mit szinkronizál? | A **VLAN-adatbázist** (ID, név) – a portok VLAN-hoz rendelését **nem** |
| Hogyan? | VTP hirdetések (advertisement) **trunk** linkeken |
| Gyakorlat | Sok hálózatban **nem használják** a kockázatai miatt (transparent mód vagy kikapcsolva) |

---

## 7. VTP Servers / Clients – VTP szerepek

| Mód | VLAN-t módosíthat? | Szinkronizál? | Hirdetést továbbít? | VLAN-adatbázis NVRAM-ban |
|---|---|---|---|---|
| **Server** (alapértelmezett) | ✅ Igen | ✅ Igen | ✅ Igen | ✅ Igen |
| **Client** | ❌ Nem | ✅ Igen | ✅ Igen | ❌ v1/v2-ben nem, v3-ban igen |
| **Transparent** | ✅ Igen (csak helyben) | ❌ Nem | ✅ Igen (lásd 9. fejezet) | ✅ Igen |

### A revision number (revíziószám)

- Minden VLAN-módosításkor a VTP server **növeli** a **revision number**-t (konfigurációs revíziószám), és hirdetést küld.
- A switchek a **magasabb revíziószámú** hirdetéshez szinkronizálnak – **még a serverek is**!

```mermaid
flowchart LR
    S["SW1 – VTP server<br/>revision 5<br/>VLAN 10, 20, 30"] -- "VTP advertisement<br/>(trunk)" --> C1["SW2 – client<br/>rev 4 → 5<br/>szinkronizál"]
    S -- "VTP advertisement" --> C2["SW3 – client<br/>rev 4 → 5<br/>szinkronizál"]
```

### VTP domain

- A switchek csak **azonos VTP domainben** szinkronizálnak.
- Alapból a domain neve **üres (NULL)**. Az üres domainű switch **felveszi** az első kapott VTP hirdetés domainnevét.

### A VTP veszélye

> ⚠️ Ha egy **régi, magasabb revíziószámú** switch kerül a hálózatba (ugyanazzal a domainnel), **felülírhatja** az összes switch VLAN-adatbázisát – akár VLAN-ok törlésével, ami **teljes kiesést** okozhat.

**Revíziószám nullázása** egy új switch bekötése előtt:
- domain átállítása egy nem használt névre, majd vissza, **vagy**
- **transparent** módba váltás, majd vissza.

---

## 8. VTP Demonstration / Configuration – VTP konfigurálása

```text
SW1# show vtp status
VTP Version capable             : 1 to 3
VTP version running             : 1
VTP Domain Name                 :
VTP Pruning Mode                : Disabled
VTP Traps Generation            : Disabled
Device ID                       : 0c71.0ccd.8000
Configuration last modified by 0.0.0.0 at 0-0-00 00:00:00
Local updater ID is 0.0.0.0 (no valid interface found)

Feature VLAN:
--------------
VTP Operating Mode                : Server
Maximum VLANs supported locally   : 1005
Number of existing VLANs          : 8
Configuration Revision            : 0
```

```text
SW1(config)# vtp domain cisco
Changing VTP domain name from NULL to cisco
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
...

SW2(config)# vtp mode client
Setting device to VTP Client mode for VLANS.
```

| Parancs | Mit csinál? |
|---|---|
| `vtp domain <név>` | VTP domain beállítása |
| `vtp mode server \| client \| transparent` | VTP mód |
| `vtp version <1\|2\|3>` | VTP verzió |
| `show vtp status` | Domain, mód, verzió, **Configuration Revision** |

Egy VTP clienten VLAN létrehozása **nem engedélyezett**:

```text
SW2(config)# vlan 40
VTP VLAN configuration not allowed when device is in CLIENT mode.
```

---

## 9. VTP Transparent – Átlátszó mód

- **Nem** vesz részt a VTP szinkronizációban, a saját VLAN-adatbázisát **helyben** kezeli (és a running-configban is megjelennek a VLAN-ok).
- A revíziószáma mindig **0**.
- A kapott VTP hirdetéseket **továbbítja**:
  - **VTPv1:** csak akkor, ha a **domain egyezik**,
  - **VTPv2:** domaintől **függetlenül**.

```mermaid
flowchart LR
    S["SW1 – server<br/>domain: cisco"] -- "hirdetés" --> T["SW2 – transparent<br/>nem szinkronizál,<br/>de továbbít"]
    T -- "hirdetés" --> C["SW3 – client<br/>domain: cisco"]
```

---

## 10. VTP Version Configuration – VTP verziók

| Verzió | Újdonság |
|---|---|
| **VTPv1** | Alapfunkciók (normal range VLAN-ok) |
| **VTPv2** | Token Ring támogatás; a transparent switch domaintől függetlenül továbbít |
| **VTPv3** | **Extended range** VLAN-ok (1006–4094) támogatása, private VLAN-ok, VTP **kikapcsolható** (`vtp mode off`), clienten is NVRAM-ban tárolt adatbázis, „primary server” védelem |

```text
SW1(config)# vtp version 2
```

> A verzióváltás a serveren a **revíziószámot is növeli** → a clientek is átveszik.

---

## 11. Network Engineer szempont – DTP és VTP a gyakorlatban

- **DTP:** minden portot **kézzel** állíts be: végeszközök felé `switchport mode access`, switchek felé `switchport mode trunk` + `switchport nonegotiate`. Így elkerülöd a switch spoofing támadást (Day 48).
- **VTP:** sok cég **transparent** módot (vagy VTPv3 `off`) használ, és a VLAN-okat automatizálással (Ansible, Day 63) vagy kézzel kezeli – így egy rossz switch nem tudja törölni a VLAN-okat.
- Új switch bekötése előtt **mindig** nézd meg a `show vtp status` kimenetét (domain, mód, revíziószám).

Hasznos ellenőrző parancsok:

```text
show interfaces <if> switchport     ← administrative / operational mode, DTP
show interfaces trunk               ← trunk portok és módjuk (desirable/auto/on)
show vtp status                     ← VTP domain, mód, verzió, revision
show vlan brief                     ← szinkronizált VLAN-ok
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| DTP | Cisco-saját, trunk/access egyeztetés, alapból bekapcsolva |
| dynamic desirable | Aktívan kezdeményez trunköt |
| dynamic auto | Passzív; auto + auto = **access** |
| Újabb switchek alapja | dynamic auto |
| DTP letiltása | `switchport mode access` vagy `switchport nonegotiate` |
| Encapsulation egyeztetés | `negotiate`, ISL előnyben |
| VTP | Cisco-saját, VLAN-adatbázis szinkronizálás, v1/v2/v3 |
| Server | Alapértelmezett, módosít, szinkronizál, hirdet |
| Client | Nem módosíthat, szinkronizál, továbbít |
| Transparent | Nem szinkronizál, helyben módosít, továbbít (v1: azonos domain esetén) |
| Revision number | A magasabb nyer – veszélyes lehet |
| VTPv3 | Extended VLAN-ok, `vtp mode off` |

### Legfontosabb megjegyzendő ismeretek

- A **DTP** biztonsági kockázat: kapcsold ki (`switchport mode access` / `switchport nonegotiate`).
- **auto + auto = access**, minden más dynamic kombináció trunk (kivéve access-szel).
- A **VTP** a magasabb **revíziószámú** adatbázist veszi át – egy régi switch tönkreteheti a VLAN-okat.
- A **transparent** mód nem szinkronizál, de továbbítja a hirdetéseket.

> **Kapcsolódó későbbi tananyag:** Day 20–22 – STP · Day 23 – EtherChannel · Day 48 – Security Fundamentals (switch spoofing, VLAN hopping) · Day 63 – Ansible.

> 🧪 **Gyakorold:** [Day 19 Lab – DTP / VTP](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Két Catalyst 2960 switchet összekötsz, mindkét port alapértelmezett DTP-módban van. Mi lesz a link működési módja?
- A) Trunk
- B) Access
- C) Hibás konfiguráció, nem jön létre link
- D) Az ISL trunk

<details><summary>Megoldás</summary>

**B) Access** – az újabb switcheken az alapmód **dynamic auto**; két passzív port nem kezdeményez trunköt, így access lesz.

</details>

**2.** Melyik paranccsal tiltható le a DTP egy kézzel beállított trunk porton?
- A) `no switchport dtp`
- B) `switchport mode dynamic auto`
- C) `switchport nonegotiate`
- D) `switchport trunk encapsulation dot1q`

<details><summary>Megoldás</summary>

**C)** – a `switchport nonegotiate` kikapcsolja a DTP-üzenetek küldését. Access porton a `switchport mode access` már magában letiltja.

</details>

**3.** Egy porton `switchport mode dynamic desirable`, a szomszéd porton `switchport mode access` van. Mi lesz a link módja?
- A) Trunk
- B) Access
- C) Hibás konfiguráció
- D) Dynamic

<details><summary>Megoldás</summary>

**B) Access** – a desirable kezdeményezne, de az access port nem megy bele a trunkbe.

</details>

**4.** Melyik VTP módban **nem** lehet VLAN-t létrehozni (VTPv1/v2)?
- A) Server
- B) Client
- C) Transparent
- D) Mindegyikben lehet

<details><summary>Megoldás</summary>

**B) Client** – a client csak szinkronizál; a transparent helyben módosíthat, a server pedig az egész domainre.

</details>

**5.** Egy új switchet kötsz be (VTP server, domain: `cisco`, revision 50). A hálózat serverén revision 12 van. Mi történik?
- A) Az új switch átveszi a meglévő VLAN-okat
- B) Semmi, mert két server nem szinkronizál
- C) A hálózat összes switche az **új** switch VLAN-adatbázisát veszi át
- D) A VTP hibát jelez és letiltja a trunköt

<details><summary>Megoldás</summary>

**C)** – mindig a **magasabb revíziószámú** adatbázis nyer, a serverek is szinkronizálnak hozzá. Ezért kell bekötés előtt a revíziót nullázni.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

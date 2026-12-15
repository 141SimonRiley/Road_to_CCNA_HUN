# Day 62 – Software-Defined Networking (Szoftveresen definiált hálózatok)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 62 |
| **Témakör** | Automation and Programmability – SDN, SD-Access, Catalyst Center (DNAC) |
| **Forrás** | [Day 62 – Software-Defined Networking](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az SDN architektúra átismétlése, a Cisco SD-Access felépítésének (underlay, overlay, fabric, edge/border/control plane node, LISP, VXLAN, CTS) megértése, valamint a Cisco DNA Center (Catalyst Center) szerepének és a hagyományos hálózatkezeléssel való összehasonlításának ismerete. |

> **Videó fejezetei:** Introduction · Things we'll cover · SDN review · SDN architecture · SD-Access · SD-Access Underlay · SD-Access Overlay · Cisco DNAC · DNAC vs Traditional network management · Things we covered · Quiz 1–5

---

## Tartalom

1. [SDN Review & Architecture – Ismétlés és architektúra](#1-sdn-review--architecture--ismétlés-és-architektúra)
2. [SD-Access – A Cisco SDN megoldása a LAN-ra](#2-sd-access--a-cisco-sdn-megoldása-a-lan-ra)
3. [SD-Access Underlay – Az alap hálózat](#3-sd-access-underlay--az-alap-hálózat)
4. [SD-Access Overlay – A virtuális hálózat](#4-sd-access-overlay--a-virtuális-hálózat)
5. [Cisco DNA Center – Catalyst Center](#5-cisco-dna-center--catalyst-center)
6. [DNAC vs Traditional – Hagyományos vs DNAC alapú kezelés](#6-dnac-vs-traditional--hagyományos-vs-dnac-alapú-kezelés)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – SDN a gyakorlatban](#8-network-engineer-szempont--sdn-a-gyakorlatban)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. SDN Review & Architecture – Ismétlés és architektúra

- **SDN:** a control plane (részben) **központosítása** egy controllerbe, a hálózat **programozhatóvá** tétele.
- **Rétegek:** application layer ↔ (**NBI**, REST) ↔ control layer (**controller**) ↔ (**SBI**: OpenFlow, OpFlex, NETCONF, RESTCONF) ↔ infrastructure layer.
- **Intent-Based Networking (IBN):** megadjuk a **szándékot** (pl. „a vendégek ne érjék el a szervereket”), a controller lefordítja konfigurációra és ellenőrzi, hogy teljesül-e.

| Cisco SDN megoldás | Terület |
|---|---|
| **SD-Access** | Campus **LAN** (vezetékes + vezeték nélküli) – Catalyst Center vezérli |
| **SD-WAN** | **WAN** (vManage / SD-WAN Manager) |
| **ACI** (Application Centric Infrastructure) | **Data center** (APIC controller) |

---

## 2. SD-Access – A Cisco SDN megoldása a LAN-ra

Az SD-Access a vállalati LAN SDN megoldása, a controller a **Cisco DNA Center** (ma: **Catalyst Center**). Két réteg:

| Réteg | Mi ez? |
|---|---|
| **Underlay** | A **fizikai** hálózat (eszközök, kábelek, IP routing), amely biztosítja az IP elérhetőséget a fabric eszközök között |
| **Overlay** | **Virtuális** hálózat az underlay fölött (**tunnelek**) – ebben utazik a felhasználói forgalom |
| **Fabric** | Az underlay + overlay együtt |

```mermaid
flowchart TB
    subgraph OV["Overlay (VXLAN tunnelek, LISP, CTS)"]
        E1["Edge node"] <-. "VXLAN" .-> B1["Border node"]
        E2["Edge node"] <-. "VXLAN" .-> E1
    end
    subgraph UL["Underlay (L3 routed access, IS-IS)"]
        U1["Edge"] --- C1["Intermediate / control plane node"] --- U2["Border"]
    end
    OV --- UL
```

---

## 3. SD-Access Underlay – Az alap hálózat

- Fő feladata: **IP elérhetőség** (reachability) a fabric node-ok között (a tunnelek végpontjai).
- Ajánlott: **L3 routed access** – a switchek között **routed** linkek, **nincs STP**, nincs L2 trunk a disztribúció felé; minden link aktív (ECMP).
- Routing protokoll: Catalyst Center **LAN Automation**-nel automatikusan **IS-IS**-t konfigurál (de lehet OSPF is kézzel).

| Fabric node szerep | Feladat |
|---|---|
| **Edge node** | Végpontok (PC, AP, telefon) csatlakoznak – hasonlít az access switchhez |
| **Border node** | Kapcsolat a fabricon **kívüli** hálózatokkal (WAN, internet, DC) |
| **Control plane node** | **LISP map server** – nyilvántartja, melyik végpont melyik edge node mögött van |
| **Intermediate node** | Csak IP-t továbbít az underlayben (nem fabric tag) |

---

## 4. SD-Access Overlay – A virtuális hálózat

| Technológia | Sík | Szerep |
|---|---|---|
| **LISP** (Locator ID Separation Protocol) | **Control plane** | Leképezi a végpont azonosítóját (EID – IP/MAC) a helyére (RLOC – az edge node címe); a control plane node a **map server/resolver** |
| **VXLAN** (Virtual Extensible LAN) | **Data plane** | Tunnel – a forgalmat (akár L2 frame-et is) UDP-be csomagolja az edge node-ok között |
| **Cisco TrustSec (CTS)** | **Policy plane** | **SGT** (Scalable/Security Group Tag) alapú szegmentáció – a csoportok közti forgalmat szabályozza, IP-címtől függetlenül |

> Az overlay lehetővé teszi, hogy a felhasználó **bárhol** csatlakozik, ugyanazt az IP-t/házirendet kapja (mobilitás), és a szegmentáció ne VLAN/ACL-alapú legyen.

---

## 5. Cisco DNA Center – Catalyst Center

- **Catalyst Center** (korábban **DNA Center**, DNAC): Cisco **enterprise** SDN controller **és** hálózatkezelő platform.
- Hardver appliance-ként (vagy VM-ként) telepítik.
- Funkciók:
  - **SD-Access controller** (fabric kiépítése, házirendek)
  - **Hagyományos hálózatok** kezelése is (nem kötelező az SD-Access) – konfigurációs sablonok, szoftverképek kezelése (SWIM), inventory
  - **Assurance** – állapotfigyelés, hibaelhárítás, AI/ML elemzés (Day 59)
  - **REST API** (NBI) – Day 61
- Az eszközökkel (SBI) **SSH**, **NETCONF**, **SNMP**, **RESTCONF** stb. segítségével kommunikál.

---

## 6. DNAC vs Traditional – Hagyományos vs DNAC alapú kezelés

| | Hagyományos | Catalyst Center (DNAC) |
|---|---|---|
| Konfiguráció | **Eszközönként** (box-by-box), CLI | **Központilag**, GUI vagy API, sablonokkal |
| Házirend | Kézzel minden eszközön (ACL, VLAN) | **Intent-alapú**, egyszer kell definiálni |
| Változtatás | Lassú, hibalehetőség | Gyors, konzisztens, auditálható |
| Rálátás | Eszközönkénti show parancsok, SNMP | Hálózatszintű nézet, Assurance, analitika |
| Hibaelhárítás | Reaktív | Proaktív (AI/ML, javaslatok) |
| Költség | Nincs controller | Licenc és hardver, képzés kell |

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik protokoll az SD-Access **control plane**-je, és melyik a **data plane**-je?

<details><summary>Megoldás</summary>

Control plane: **LISP**; data plane: **VXLAN**.

</details>

### Quiz 2

Mi biztosítja az SD-Access **policy plane**-jét?

<details><summary>Megoldás</summary>

**Cisco TrustSec (CTS)** – SGT-k.

</details>

### Quiz 3

Melyik fabric node köti össze a fabricet a külső hálózatokkal?

<details><summary>Megoldás</summary>

A **border node**.

</details>

### Quiz 4

Milyen underlay kialakítás ajánlott SD-Access-hez, és miért?

<details><summary>Megoldás</summary>

**L3 routed access** – nincs STP, minden link aktív, gyors konvergencia (IS-IS).

</details>

### Quiz 5

Melyik Cisco SDN megoldás való a data centerbe?

<details><summary>Megoldás</summary>

**ACI** (APIC controllerrel).

</details>

---

## 8. Network Engineer szempont – SDN a gyakorlatban

- Az SD-Access komplex: LISP, VXLAN, IS-IS, ISE (SGT-khez) – nagyvállalatoknál gyakori, kisebb cégeknél a Catalyst Center gyakran „csak” hálózatkezelésre (sablonok, SWIM, Assurance) fut.
- A hagyományos tudás (routing, switching) **nem vész el** – az underlay ugyanúgy IP routing, és a hibakereséshez érteni kell, mit konfigurált a controller.
- A felhő-menedzselt **Meraki** szintén központi kezelést ad, másképpen (dashboard).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| SD-Access | Cisco LAN SDN, controller: Catalyst Center (DNAC) |
| Underlay | Fizikai IP hálózat, L3 routed access, IS-IS (LAN Automation) |
| Overlay | Virtuális hálózat tunnelekkel |
| Fabric | Underlay + overlay |
| LISP / VXLAN / CTS | Control / data / policy plane |
| Node szerepek | Edge (végpontok), border (külső hálózat), control plane (LISP map server) |
| DNAC | SDN controller + hálózatkezelő; REST NBI; Assurance |
| Hagyományos vs DNAC | Box-by-box vs központi, intent-alapú |

### Legfontosabb megjegyzendő ismeretek

- **LISP = control, VXLAN = data, CTS = policy** plane.
- **Underlay vs overlay vs fabric.**
- Edge / border / control plane node szerepe.

> **Kapcsolódó későbbi tananyag:** Day 63 – Ansible, Puppet, Chef · Day 61 – REST APIs.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik protokoll az SD-Access data plane-je?
- A) LISP
- B) VXLAN
- C) CTS
- D) IS-IS

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Mit nevezünk underlay-nek?
- A) A tunnelekből álló virtuális hálózatot
- B) A fizikai hálózatot, amely IP elérhetőséget biztosít a fabric node-ok között
- C) A controller REST API-ját
- D) A vezeték nélküli hálózatot

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik fabric node a LISP map server?
- A) Edge node
- B) Border node
- C) Control plane node
- D) Intermediate node

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Melyik igaz a Catalyst Centerre (DNAC)?
- A) Csak SD-Access hálózatot tud kezelni
- B) SDN controller és hagyományos hálózatok kezelésére is alkalmas
- C) Kizárólag CLI-n érhető el
- D) Csak data centerben használható

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik routing protokollt konfigurálja a Catalyst Center LAN Automation az underlay-ben?
- A) OSPF
- B) EIGRP
- C) IS-IS
- D) BGP

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

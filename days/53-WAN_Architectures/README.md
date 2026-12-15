# Day 53 – WAN Architectures (WAN-architektúrák)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 53 |
| **Témakör** | Network Fundamentals / Security – WAN technológiák, VPN-ek |
| **Forrás** | [Day 53 – WAN Architectures](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A WAN kapcsolatok típusainak ismerete (bérelt vonal, MPLS, internet: DSL, kábel, optika), a redundáns internetkapcsolatok (single/dual homed, multihomed), valamint a VPN-ek: site-to-site IPsec, GRE over IPsec, DMVPN és remote-access VPN. |

> **Videó fejezetei:** Introduction · Things we'll cover · WAN Architectures intro · Leased Lines intro · Fiber connections intro · Internet VPNs intro · Leased Lines · MPLS · Internet connections · Internet: DSL · Internet: Cable · Redundant Internet connections · Internet VPNs · Site-to-Site VPNs (IPsec) · GRE over IPsec · DMVPN · Remote-Access VPNs · Site-to-Site vs Remote-Access · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 53 Lab – GRE Tunnels (GRE alagút)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [WAN Architectures Intro – Mi a WAN?](#1-wan-architectures-intro--mi-a-wan)
2. [Leased Lines – Bérelt vonalak](#2-leased-lines--bérelt-vonalak)
3. [MPLS – Multiprotocol Label Switching](#3-mpls--multiprotocol-label-switching)
4. [Internet Connections – DSL, kábel, optika](#4-internet-connections--dsl-kábel-optika)
5. [Redundant Internet Connections – Redundáns kapcsolatok](#5-redundant-internet-connections--redundáns-kapcsolatok)
6. [Site-to-Site VPNs (IPsec) – Telephelyek közötti VPN](#6-site-to-site-vpns-ipsec--telephelyek-közötti-vpn)
7. [GRE over IPsec & DMVPN](#7-gre-over-ipsec--dmvpn)
8. [Remote-Access VPNs – Távoli hozzáférés](#8-remote-access-vpns--távoli-hozzáférés)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – WAN a gyakorlatban](#10-network-engineer-szempont--wan-a-gyakorlatban)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. WAN Architectures Intro – Mi a WAN?

- A **WAN** (Wide Area Network) nagy földrajzi távolságon köti össze a hálózatokat (pl. egy cég telephelyeit).
- Az **internet** maga is egy WAN, de a „WAN” itt a telephelyeket összekötő **magán** kapcsolatokat is jelenti.
- Fő típusok: dedikált kapcsolatok (**leased line**), szolgáltatói hálózat (**MPLS**), és **internet + VPN**.

---

## 2. Leased Lines – Bérelt vonalak

- **Dedikált**, pont-pont fizikai kapcsolat két telephely között, a szolgáltatótól bérelve.
- Hagyományosan **serial** kapcsolat (**PPP** vagy **HDLC** beágyazással); sávszélesség pl. T1 (1,544 Mbps), E1 (2,048 Mbps).
- Drága, hosszú kiépítési idő, korlátozott sávszélesség → ma helyette **optikai Ethernet WAN**, MPLS, internet VPN.

| Topológia | Leírás |
|---|---|
| Hub-and-spoke | Telephelyek egy központhoz kapcsolódnak |
| Full / partial mesh | Telephelyek egymással is |

---

## 3. MPLS – Multiprotocol Label Switching

- A szolgáltató hálózatában a csomagok **címke (label)** alapján továbbítódnak, nem IP alapján → több ügyfél forgalma elválasztható.
- Ügyfelek forgalma egy közös szolgáltatói hálózaton megy, de **elkülönítve** (VPN-szerű) – az **MPLS VPN** neve ellenére **nem titkosít**.

| Fogalom | Szerep |
|---|---|
| **CE** (Customer Edge) | Az ügyfél routere |
| **PE** (Provider Edge) | A szolgáltató peremroutere – címkét tesz rá/vesz le |
| **P** (Provider core) | A szolgáltató belső routere – címke alapján továbbít |

| MPLS VPN típus | Működés |
|---|---|
| **Layer 3 MPLS VPN** | A CE és PE **routing szomszédok** (pl. OSPF/BGP) – a szolgáltató részt vesz a routingban |
| **Layer 2 MPLS VPN** (VPLS) | A szolgáltató hálózata egy **nagy switch**-ként működik – a CE routerek egymással szomszédok |

```mermaid
flowchart LR
    CE1["CE1<br/>(Budapest)"] --- PE1["PE1"]
    PE1 --- P1(("P"))
    P1 --- PE2["PE2"]
    PE2 --- CE2["CE2<br/>(Debrecen)"]
```

---

## 4. Internet Connections – DSL, kábel, optika

| Típus | Közeg | Jellemző |
|---|---|---|
| **DSL** (Digital Subscriber Line) | **Telefonvezeték** | **DSL modem** (vagy modemmel egybeépített router); a telefon és az adat egyszerre megy |
| **Cable** (kábeles internet) | **Kábeltévé** (koax) hálózat | **Cable modem** |
| **Fiber** (optika, FTTH) | Optikai kábel | Nagy sebesség; ONT/ONU eszköz |
| Mobil (4G/5G) | Rádió | Tartalék vagy elsődleges |
| **Ethernet WAN** | Optika, Ethernet | Szolgáltatói Ethernet (Metro Ethernet) |

---

## 5. Redundant Internet Connections – Redundáns kapcsolatok

| Kifejezés | Leírás |
|---|---|
| **Single homed** | 1 kapcsolat, 1 szolgáltató |
| **Dual homed** | 2 kapcsolat **ugyanahhoz** a szolgáltatóhoz |
| **Multihomed** | 1-1 kapcsolat **2 különböző** szolgáltatóhoz |
| **Dual multihomed** | 2-2 kapcsolat 2 szolgáltatóhoz |

---

## 6. Site-to-Site VPNs (IPsec) – Telephelyek közötti VPN

- Az **internet** felett hoz létre **titkosított** „alagutat” (tunnel) két telephely között – a magán WAN olcsóbb alternatívája.
- **IPsec:** a teljes eredeti csomagot **titkosítja** és új IP fejlécbe **csomagolja** (encapsulation), a két VPN eszköz (router/tűzfal) között.

```mermaid
sequenceDiagram
    participant A as Telephely A (R1)
    participant I as Internet
    participant B as Telephely B (R2)
    A->>A: Eredeti csomag titkosítása + új IP fejléc (R1 → R2)
    A->>I: Titkosított csomag
    I->>B: Titkosított csomag
    B->>B: Visszafejtés → eredeti csomag a belső hálózatba
```

**Korlátai:**
- Az alap IPsec **nem támogat broadcast/multicast** forgalmat (pl. OSPF, EIGRP hello-k) – csak unicast.
- Sok telephelynél sok kézi tunnel-konfiguráció kell.

---

## 7. GRE over IPsec & DMVPN

**GRE** (Generic Routing Encapsulation):
- **Tunnel** protokoll, amely **bármilyen** csomagot (broadcast, multicast is) beágyaz egy új IP fejlécbe – így routing protokollok is működnek rajta.
- **Nem titkosít** → ezért: **GRE over IPsec** – a GRE rugalmassága + az IPsec biztonsága.

**DMVPN** (Dynamic Multipoint VPN) – Cisco megoldás:
- Hub-and-spoke konfiguráció (csak a hub felé kell beállítani a spoke-okon), de a spoke-ok **dinamikusan** közvetlen tunnelt építhetnek egymás között.
- Így full mesh előnyei kis konfigurációs teherrel.

---

## 8. Remote-Access VPNs – Távoli hozzáférés

- Egyéni **végeszközök** (laptop, telefon) csatlakoznak biztonságosan a céges hálózathoz az interneten át (pl. home office).
- Gyakran **TLS**-alapú; a végeszközön **VPN kliens** szoftver fut (pl. Cisco AnyConnect / Secure Client), a cégnél tűzfal (pl. Cisco ASA, Firepower) a VPN végpont.

| | **Site-to-Site** | **Remote-Access** |
|---|---|---|
| Ki között | Két **hálózat** (telephely) | Egy **eszköz** és egy hálózat |
| Technológia | Jellemzően **IPsec** | Jellemzően **TLS** (vagy IPsec) |
| Végfelhasználó | Nem kell semmit tennie | VPN kliens kell |
| Kapcsolat | Állandó | Igény szerinti |

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi a PE és a CE router szerepe az MPLS hálózatban?

<details><summary>Megoldás</summary>

**CE**: ügyféloldali router. **PE**: a szolgáltató peremroutere, amely címkét tesz a csomagra / leveszi.

</details>

### Quiz 2

Titkosítja-e a forgalmat az MPLS VPN?

<details><summary>Megoldás</summary>

**Nem** – elkülöníti az ügyfeleket, de nem titkosít.

</details>

### Quiz 3

Egy cég két különböző szolgáltatótól vesz egy-egy internetkapcsolatot. Mi a neve?

<details><summary>Megoldás</summary>

**Multihomed.**

</details>

### Quiz 4

Miért használunk GRE over IPsec-et sima IPsec helyett?

<details><summary>Megoldás</summary>

Az IPsec nem viszi a **broadcast/multicast** forgalmat (pl. routing protokollokat); a GRE igen, az IPsec pedig titkosítja.

</details>

### Quiz 5

Melyik VPN típushoz kell kliensszoftver a felhasználó gépén?

<details><summary>Megoldás</summary>

**Remote-access VPN.**

</details>

---

## 10. Network Engineer szempont – WAN a gyakorlatban

- Ma egyre több cég vált **SD-WAN**-ra: több olcsó internetkapcsolat + MPLS, központi menedzsmenttel, alkalmazás-alapú útválasztással.
- Az MPLS előnye a **garantált QoS/SLA**, az internet VPN-é az **ár** és a rugalmasság.
- Távmunka miatt a remote-access VPN (és újabban a ZTNA) kapacitása kritikus lett.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Leased line | Dedikált pont-pont, serial (PPP/HDLC), drága |
| MPLS | Címke alapú továbbítás; CE, PE, P; L3 és L2 (VPLS) MPLS VPN; **nem titkosít** |
| Internet | DSL (telefonvonal), cable (koax), fiber, Ethernet WAN, mobil |
| Redundancia | Single homed, dual homed, multihomed, dual multihomed |
| IPsec site-to-site | Titkosított tunnel; nincs broadcast/multicast |
| GRE | Tunnel, multicast is; nem titkosít → GRE over IPsec |
| DMVPN | Cisco; dinamikus spoke-spoke tunnelek |
| Remote-access | Eszköz ↔ hálózat; TLS; VPN kliens |

### Legfontosabb megjegyzendő ismeretek

- **MPLS** szerepkörei (CE/PE/P) és hogy **L3 VPN-nél** a CE–PE routing szomszéd.
- **IPsec** titkosít, de nem viszi a multicastot → **GRE over IPsec**.
- **Site-to-site vs remote-access** különbségei.

> **Kapcsolódó későbbi tananyag:** Day 54 – Virtualization & Cloud · Day 62 – SDN · Day 44–45 – NAT.

> 🧪 **Gyakorold:** [Day 53 Lab – GRE Tunnels (GRE alagút)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik MPLS VPN típusban lesznek a CE és PE routerek routing szomszédok?
- A) Layer 2 MPLS VPN
- B) Layer 3 MPLS VPN
- C) VPLS
- D) DMVPN

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Milyen közegen működik a DSL?
- A) Koaxiális kábeltévé hálózat
- B) Telefonvezeték
- C) Optikai szál
- D) Mobilhálózat

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Mi az alap IPsec site-to-site VPN egyik korlátja?
- A) Nem titkosít
- B) Nem támogatja a broadcast és multicast forgalmat
- C) Csak IPv6-on működik
- D) Kliensszoftver kell hozzá

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik Cisco megoldás teszi lehetővé, hogy a spoke-ok dinamikusan közvetlen tunnelt építsenek egymással?
- A) GRE
- B) DMVPN
- C) MPLS
- D) PPP

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mi a „dual homed” kapcsolat?
- A) 1 kapcsolat 1 szolgáltatóhoz
- B) 2 kapcsolat ugyanahhoz a szolgáltatóhoz
- C) 1-1 kapcsolat 2 szolgáltatóhoz
- D) 2-2 kapcsolat 2 szolgáltatóhoz

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

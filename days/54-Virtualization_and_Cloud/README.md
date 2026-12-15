# Day 54 – Virtualization & Cloud + Containers + VRF (Virtualizáció, felhő, konténerek, VRF)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 54 (Part 1–3) |
| **Témakör** | Network Fundamentals – Virtualizáció, felhő, konténerek, VRF |
| **Forrás** | [Day 54 – Virtualization & Cloud](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) · Day 54 Part 2 – *Containers* · Day 54 Part 3 – *VRF* (a kiegészítő videók Jeremy [CCNA playlistjében](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) a Day 54 után) |
| **Tanulási cél** | A szerver-virtualizáció (Type 1/Type 2 hypervisor, vSwitch) és a felhő (NIST: 5 jellemző, 3 szolgáltatási és 4 telepítési modell) megértése; a konténerek és a VM-ek összehasonlítása; valamint a VRF (Virtual Routing and Forwarding) működése, beállítása és ellenőrzése. |

> **Part 1 fejezetei:** Server Hardware · Servers before virtualization · Virtualization (Type 1 Hypervisor) · Virtualization (Type 2 Hypervisor) · Why virtualization? · Connecting VMs to the network · Cloud Services intro · Five essential characteristics of Cloud · Three service models of Cloud (SaaS, PaaS, IaaS) · Four deployment models of Cloud · Cloud Services summary · Benefits of Cloud Computing · Connecting to Cloud resources · Quiz 1–5
>
> **Part 2 fejezetei:** Virtual Machines review · Containers · VMs vs Containers · Quiz 1–3
>
> **Part 3 fejezetei:** Intro to VRF · Overlapping IP Addresses · VRF Configuration · VRF Routing Tables · Pinging in a VRF · Quiz 1–3

---

## Tartalom

**1. rész – Virtualization & Cloud**

1. [Server Hardware & Servers before Virtualization – Szerverek virtualizáció előtt](#1-server-hardware--servers-before-virtualization--szerverek-virtualizáció-előtt)
2. [Virtualization – Type 1 és Type 2 hypervisor](#2-virtualization--type-1-és-type-2-hypervisor)
3. [Why Virtualization? – Miért virtualizálunk?](#3-why-virtualization--miért-virtualizálunk)
4. [Connecting VMs to the Network – VM-ek a hálózaton](#4-connecting-vms-to-the-network--vm-ek-a-hálózaton)
5. [Cloud Services Intro & Five Essential Characteristics – Az 5 jellemző](#5-cloud-services-intro--five-essential-characteristics--az-5-jellemző)
6. [Three Service Models – SaaS, PaaS, IaaS](#6-three-service-models--saas-paas-iaas)
7. [Four Deployment Models – Telepítési modellek](#7-four-deployment-models--telepítési-modellek)
8. [Benefits & Connecting to Cloud Resources – Előnyök és csatlakozás](#8-benefits--connecting-to-cloud-resources--előnyök-és-csatlakozás)
9. [Part 1 Quiz 1–5 – Gyakorló feladatok](#9-part-1-quiz-15--gyakorló-feladatok)

**2. rész – Containers**

10. [Virtual Machines Review – VM ismétlés](#10-virtual-machines-review--vm-ismétlés)
11. [Containers – Konténerek](#11-containers--konténerek)
12. [VMs vs Containers – Összehasonlítás](#12-vms-vs-containers--összehasonlítás)
13. [Part 2 Quiz 1–3 – Gyakorló feladatok](#13-part-2-quiz-13--gyakorló-feladatok)

**3. rész – VRF**

14. [Intro to VRF & Overlapping IP Addresses – VRF és átfedő címek](#14-intro-to-vrf--overlapping-ip-addresses--vrf-és-átfedő-címek)
15. [VRF Configuration – Beállítás](#15-vrf-configuration--beállítás)
16. [VRF Routing Tables & Pinging in a VRF – Ellenőrzés](#16-vrf-routing-tables--pinging-in-a-vrf--ellenőrzés)
17. [Part 3 Quiz 1–3 – Gyakorló feladatok](#17-part-3-quiz-13--gyakorló-feladatok)

**Lezárás**

18. [Network Engineer szempont – Felhő és virtualizáció a gyakorlatban](#18-network-engineer-szempont--felhő-és-virtualizáció-a-gyakorlatban)
19. [Összefoglalás – CCNA vizsgafókusz](#19-összefoglalás--ccna-vizsgafókusz)
20. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

# 1. rész – Virtualization & Cloud

## 1. Server Hardware & Servers before Virtualization – Szerverek virtualizáció előtt

- A szerverek (pl. Cisco UCS, rack vagy blade kivitel) ugyanazokból az elemekből állnak, mint egy PC: CPU, RAM, tároló, NIC – csak erősebbek, redundánsak.
- **Virtualizáció előtt:** **egy fizikai szerver = egy OS = (általában) egy alkalmazás**. Az erőforrások nagy része **kihasználatlan** maradt, sok fizikai szerver kellett → sok hely, áram, hűtés, költség.

---

## 2. Virtualization – Type 1 és Type 2 hypervisor

A **virtualizáció** lehetővé teszi, hogy egy fizikai gépen **több, egymástól elszigetelt operációs rendszer** (VM – Virtual Machine) fusson. A **hypervisor** (VMM – Virtual Machine Monitor) osztja ki a hardver erőforrásait a VM-eknek.

| | **Type 1 hypervisor** | **Type 2 hypervisor** |
|---|---|---|
| Más néven | **Bare-metal**, native | **Hosted** |
| Hol fut | **Közvetlenül a hardveren** | Egy **host OS** (pl. Windows) **alkalmazásaként** |
| Felhasználás | **Adatközpontok**, szerverek | Személyes gépek (labor, teszt) |
| Példák | VMware **ESXi**, Microsoft **Hyper-V**, KVM | VMware **Workstation**, Oracle **VirtualBox** |

```text
  Type 1                         Type 2
  +-----+-----+-----+            +-----+-----+
  | VM1 | VM2 | VM3 |            | VM1 | VM2 |
  +-----+-----+-----+            +-----------+  ← hypervisor (alkalmazás)
  |   Hypervisor    |            |  Host OS  |
  +-----------------+            +-----------+
  |    Hardver      |            |  Hardver  |
  +-----------------+            +-----------+
```

---

## 3. Why Virtualization? – Miért virtualizálunk?

| Előny | Részlet |
|---|---|
| **Partícionálás** | Több OS/alkalmazás egy fizikai gépen |
| **Izoláció** | A VM-ek egymástól elszigeteltek – egy hiba nem érinti a többit |
| **Beágyazás (encapsulation)** | A VM fájlokként menthető, másolható, mozgatható |
| **Hardverfüggetlenség** | A VM másik fizikai szerverre költöztethető (akár futás közben – vMotion) |
| **Költség** | Kevesebb szerver, áram, hely, hűtés; gyorsabb üzembe helyezés |

---

## 4. Connecting VMs to the Network – VM-ek a hálózaton

- Minden VM-nek van **virtuális NIC**-je (vNIC), saját MAC- és IP-címmel.
- A hypervisorban egy **virtuális switch** (**vSwitch**) köti össze a VM-eket egymással és a szerver fizikai NIC-jein át a külső hálózattal.
- A vSwitch támogatja a **VLAN**-okat (access/trunk portok), így a fizikai switch felé a link általában **trunk**.

```mermaid
flowchart TB
    subgraph Szerver["Fizikai szerver"]
        VM1["VM1 (VLAN 10)"] --- VS["vSwitch"]
        VM2["VM2 (VLAN 20)"] --- VS
        VM3["VM3 (VLAN 10)"] --- VS
    end
    VS -- "trunk (fizikai NIC)" --- SW["Fizikai switch"]
```

---

## 5. Cloud Services Intro & Five Essential Characteristics – Az 5 jellemző

- Hagyományosan a cégek **on-premises** (saját telephelyen) vagy **colocation** (bérelt adatközponti helyen, saját eszközökkel) futtatták a rendszereiket.
- A **felhő** (cloud) a **NIST SP 800-145** definíciója szerint egy olyan modell, amely igény szerinti hálózati hozzáférést ad megosztott, konfigurálható erőforrásokhoz.

**Az 5 alapvető jellemző:**

| Jellemző | Jelentés |
|---|---|
| **On-demand self-service** | Az ügyfél **maga** igényel erőforrást (portálon), emberi közreműködés nélkül |
| **Broad network access** | Szabványos módon (internet, WAN) **bármilyen eszközről** elérhető |
| **Resource pooling** | A szolgáltató erőforrásai **közös készletben**, több ügyfél (multi-tenant) között osztva; az ügyfél nem tudja pontosan, hol fut |
| **Rapid elasticity** | Az erőforrások **gyorsan** bővíthetők és csökkenthetők, igény szerint – akár automatikusan |
| **Measured service** | A használat **mért**, és az alapján fizet az ügyfél (pay-as-you-go) |

---

## 6. Three Service Models – SaaS, PaaS, IaaS

| Modell | Mit kap az ügyfél | Ki kezeli az OS-t? | Példa |
|---|---|---|---|
| **SaaS** (Software as a Service) | Kész **alkalmazás** | Szolgáltató | Microsoft 365, Gmail, Webex |
| **PaaS** (Platform as a Service) | **Platform** alkalmazásfejlesztéshez/futtatáshoz | Szolgáltató | AWS Lambda, Google App Engine, Azure App Service |
| **IaaS** (Infrastructure as a Service) | **Infrastruktúra**: VM-ek, tároló, hálózat | **Ügyfél** | AWS EC2, Azure VM, Google Compute Engine |

```text
  Ügyfél kezeli ↓      On-prem   IaaS   PaaS   SaaS
  Alkalmazás             ✓        ✓      ✓
  Adat / runtime         ✓        ✓
  OS                     ✓        ✓
  Virtualizáció, HW      ✓
```

---

## 7. Four Deployment Models – Telepítési modellek

| Modell | Kinek | Példa |
|---|---|---|
| **Private cloud** | **Egyetlen** szervezet kizárólagos használatára (lehet saját vagy szolgáltatói) | Nagy bank/kormány saját felhője |
| **Community cloud** | Egy **közösség** (hasonló igényű szervezetek) | Ritka (pl. AWS GovCloud) |
| **Public cloud** | **Bárki** számára | AWS, Azure, GCP |
| **Hybrid cloud** | Kettő vagy több fenti modell **kombinációja** | Private + public (pl. burst a publikusba) |

---

## 8. Benefits & Connecting to Cloud Resources – Előnyök és csatlakozás

**Előnyök:** alacsonyabb kezdő költség (**CapEx → OpEx**), globális skála, gyorsaság, termelékenység (nincs hardverüzemeltetés), megbízhatóság (backup, DR).

**Csatlakozás a felhőhöz:**

| Mód | Előny | Hátrány |
|---|---|---|
| **Privát WAN** (MPLS, Ethernet WAN) | Megbízható, QoS | Drága, nehezebb szolgáltatót váltani |
| **IPsec VPN** (internet felett) | Olcsóbb, rugalmas | Nincs garantált QoS |
| **Internet** (közvetlen) | Legegyszerűbb | Biztonság, QoS nincs garantálva |
| **Dedikált kapcsolat** (AWS Direct Connect, Azure ExpressRoute) | Megbízható, magas sebesség | Költség |

---

## 9. Part 1 Quiz 1–5 – Gyakorló feladatok

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik hypervisor típus fut közvetlenül a hardveren? Mondj rá példát!

<details><summary>Megoldás</summary>

**Type 1 (bare-metal)** – pl. VMware ESXi, Hyper-V.

</details>

### Quiz 2

Melyik felhő jellemző: „a szolgáltató erőforrásait több ügyfél használja közösen, az ügyfél nem tudja, pontosan melyik szerveren fut”?

<details><summary>Megoldás</summary>

**Resource pooling.**

</details>

### Quiz 3

Egy cég VM-eket bérel az AWS-ben, és maga telepíti rájuk az OS-t és az alkalmazást. Melyik szolgáltatási modell?

<details><summary>Megoldás</summary>

**IaaS.**

</details>

### Quiz 4

Egy szervezet saját adatközponti felhőt használ, és csúcsidőben a publikus felhőbe terjeszkedik. Melyik telepítési modell?

<details><summary>Megoldás</summary>

**Hybrid cloud.**

</details>

### Quiz 5

Mi köti össze a VM-eket a hypervisoron belül egymással és a külső hálózattal?

<details><summary>Megoldás</summary>

A **virtuális switch (vSwitch)**.

</details>

---

# 2. rész – Containers

## 10. Virtual Machines Review – VM ismétlés

- Minden VM-ben **saját, teljes OS** (guest OS) fut – ez sok erőforrást igényel (GB-os méret, percekig tartó indulás).
- A VM-ek közötti izoláció erős, mert külön kernelük van.

---

## 11. Containers – Konténerek

- A **konténer** egy szoftvercsomag, amely az **alkalmazást** és annak **függőségeit** (library-k, binárisok) tartalmazza – de **nem** tartalmaz saját OS kernelt.
- A konténerek egy **container engine**-en (pl. **Docker** Engine, containerd, Podman) futnak, amely egy **host OS**-en (általában **Linux**) fut, és **közösen használják a host kernelét**.
- **Container orchestrator** (pl. **Kubernetes**, Docker Swarm): sok konténer automatikus telepítése, skálázása, felügyelete (pl. kiesett konténer újraindítása).
- Tipikus felhasználás: **mikroszolgáltatás** (microservices) architektúra – egy alkalmazás sok kis, külön konténerben futó részből áll.

```text
  VM-ek                               Konténerek
  +-------+-------+                   +------+------+------+
  | App A | App B |                   |App A |App B |App C |
  | Libs  | Libs  |                   | Libs | Libs | Libs |
  |Guest OS|Guest OS|                 +------+------+------+
  +-------+-------+                   |  Container engine  |
  |   Hypervisor  |                   |      Host OS       |
  |    Hardver    |                   |      Hardver       |
  +---------------+                   +--------------------+
```

---

## 12. VMs vs Containers – Összehasonlítás

| | **Virtuális gép (VM)** | **Konténer** |
|---|---|---|
| OS | Minden VM-ben **saját** OS | **Közös** host kernel |
| Méret | Nagy (**GB**) | Kicsi (**MB**) |
| Indulási idő | **Perc**ek | **Milliszekundumok / másodpercek** |
| Erőforrásigény | Nagyobb | Kisebb – több fér el egy gépen |
| **Izoláció** | **Erősebb** (külön kernel) | Gyengébb (közös kernel → egy kernel-hiba mindet érinti) |
| Hordozhatóság | Jó | Nagyon jó (bárhol fut, ahol van engine) |

---

## 13. Part 2 Quiz 1–3 – Gyakorló feladatok

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi az a szoftver, amely sok konténer telepítését, skálázását és felügyeletét automatizálja? Példa?

<details><summary>Megoldás</summary>

**Container orchestrator** – pl. **Kubernetes**.

</details>

### Quiz 2

Miért indul gyorsabban egy konténer, mint egy VM?

<details><summary>Megoldás</summary>

Mert **nem kell saját OS-t** bootolnia – a host kernelét használja.

</details>

### Quiz 3

Melyik ad erősebb izolációt: VM vagy konténer? Miért?

<details><summary>Megoldás</summary>

**VM** – minden VM-nek saját kernele van; a konténerek közös kernelen osztoznak.

</details>

---

# 3. rész – VRF

## 14. Intro to VRF & Overlapping IP Addresses – VRF és átfedő címek

- A **VRF** (Virtual Routing and Forwarding) egy routert (vagy L3 switchet) **több, egymástól elszigetelt virtuális routerre** oszt – mindegyiknek **saját routing táblája** van.
- Egy interfész (vagy subinterfész) **csak egy** VRF-be tartozhat.
- A VRF-ek közötti forgalom alapból **nincs** továbbítva (route leaking-gel lehetséges, nem CCNA-anyag).
- Mivel a routing táblák külön vannak, a különböző VRF-ekben **ugyanazok (átfedő) IP-címek** is használhatók!
- Tipikus felhasználás: **szolgáltatók** (több ügyfél egy routeren, pl. MPLS VPN PE routerek), vállalatoknál forgalom szétválasztása (pl. vendég, IoT).
- **VRF-lite**: VRF MPLS nélkül.

```mermaid
flowchart LR
    C1A["Ügyfél 1 – A telephely<br/>192.168.1.0/24"] -- "G0/0 (VRF CUST1)" --- R1["R1"]
    C2A["Ügyfél 2 – A telephely<br/>192.168.1.0/24"] -- "G0/1 (VRF CUST2)" --- R1
    R1 -- "G0/2 (VRF CUST1)" --- C1B["Ügyfél 1 – B telephely"]
    R1 -- "G0/3 (VRF CUST2)" --- C2B["Ügyfél 2 – B telephely"]
```

---

## 15. VRF Configuration – Beállítás

```text
R1(config)# ip vrf CUSTOMER1
R1(config-vrf)# exit
R1(config)# ip vrf CUSTOMER2
R1(config-vrf)# exit

R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding CUSTOMER1
% Interface GigabitEthernet0/0 IPv4 disabled and address(es) removed due to enabling VRF CUSTOMER1
R1(config-if)# ip address 192.168.1.1 255.255.255.0

R1(config)# interface g0/1
R1(config-if)# ip vrf forwarding CUSTOMER2
R1(config-if)# ip address 192.168.1.1 255.255.255.0      ! ugyanaz a cím – másik VRF, nincs ütközés
```

> ⚠️ Az `ip vrf forwarding` **törli** az interfész IP-címét – ezért előbb a VRF-et, **utána** az IP-címet állítsd be.
> Újabb szintaxis: `vrf definition NÉV` + `address-family ipv4`, interfészen `vrf forwarding NÉV`.

---

## 16. VRF Routing Tables & Pinging in a VRF – Ellenőrzés

```text
R1# show ip vrf
  Name           Default RD     Interfaces
  CUSTOMER1      <not set>      Gi0/0
                                Gi0/2
  CUSTOMER2      <not set>      Gi0/1
                                Gi0/3

R1# show ip route                    ! a globális tábla – a VRF interfészek NEM jelennek meg itt
R1# show ip route vrf CUSTOMER1      ! a VRF saját routing táblája

R1# ping 192.168.1.10                ! a GLOBÁLIS táblát használja → nem talál route-ot
R1# ping vrf CUSTOMER1 192.168.1.10  ! a VRF tábláját használja ✅
```

> Statikus route egy VRF-ben: `ip route vrf CUSTOMER1 10.0.0.0 255.0.0.0 192.168.1.254`.

---

## 17. Part 3 Quiz 1–3 – Gyakorló feladatok

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Két ügyfél ugyanazt a 10.0.0.0/24 hálózatot használja, és ugyanahhoz a routerhez csatlakoznak. Hogyan oldható meg ütközés nélkül?

<details><summary>Megoldás</summary>

**VRF**-ekkel – minden ügyfél külön VRF-be kerül, saját routing táblával.

</details>

### Quiz 2

Kiadtad: `ip address 10.1.1.1 255.255.255.0`, majd `ip vrf forwarding RED` az interfészen. Mi történik?

<details><summary>Megoldás</summary>

Az **IP-cím törlődik** – újra be kell állítani a VRF hozzárendelés után.

</details>

### Quiz 3

Melyik paranccsal pingelsz a `RED` VRF-ből a 10.1.1.10-re?

<details><summary>Megoldás</summary>

`ping vrf RED 10.1.1.10`

</details>

---

# Lezárás

## 18. Network Engineer szempont – Felhő és virtualizáció a gyakorlatban

- Ma szinte minden szerver **virtualizált**; hálózatosként a vSwitch/trunk konfigurációval és a VM-mozgatás (vMotion) hálózati követelményeivel (L2 kiterjesztés) találkozol.
- Felhőben a hálózatot is szoftveresen kezeled (**VPC**, security group, route table) – a CCNA alapok (subnetting, routing, NAT) ott is ugyanazok.
- **Kubernetes** hálózat (CNI, service, ingress) egyre gyakoribb terület a network engineerek számára.
- **VRF** nagyvállalati és szolgáltatói hálózatokban mindennapos – menedzsment forgalom elválasztására (Mgmt-VRF) is használják.

---

## 19. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Hypervisor | **Type 1** bare-metal (ESXi, Hyper-V) · **Type 2** hosted (Workstation, VirtualBox) |
| vSwitch | VM-ek hálózati összekötése, VLAN-ok, trunk a fizikai switch felé |
| 5 felhőjellemző | On-demand self-service, broad network access, resource pooling, rapid elasticity, measured service |
| 3 modell | **SaaS** (alkalmazás), **PaaS** (platform), **IaaS** (infrastruktúra) |
| 4 telepítés | Private, community, public, hybrid |
| Konténer | App + függőségek, közös host kernel; Docker; Kubernetes (orchestrator) |
| VM vs konténer | VM: saját OS, GB, perc, erős izoláció · konténer: MB, ms, gyengébb izoláció |
| VRF | Egy router több routing táblával; átfedő címek; interfész csak 1 VRF-ben |
| VRF parancsok | `ip vrf NÉV`, `ip vrf forwarding NÉV` (törli az IP-t!), `show ip vrf`, `show ip route vrf`, `ping vrf` |

### Legfontosabb megjegyzendő ismeretek

- **Type 1 vs Type 2** hypervisor.
- A NIST **5 jellemző, 3 szolgáltatási és 4 telepítési modell**.
- **Konténer** = közös kernel, kicsi, gyors; **VM** = saját OS, erős izoláció.
- **VRF** = külön routing táblák, átfedő IP-k.

> **Kapcsolódó későbbi tananyag:** Day 55–58 – Wireless · Day 59–63 – Automatizálás, SDN · Day 53 – WAN (MPLS, VPN).

---

## Quiz – Ellenőrző kérdések

**1.** Melyik Type 2 (hosted) hypervisor?
- A) VMware ESXi
- B) Microsoft Hyper-V
- C) Oracle VirtualBox
- D) KVM

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik felhőszolgáltatási modellben kezeli az ügyfél az operációs rendszert?
- A) SaaS
- B) PaaS
- C) IaaS
- D) Egyikben sem

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** Melyik **nem** a NIST által definiált öt alapvető felhőjellemző egyike?
- A) Rapid elasticity
- B) Measured service
- C) Resource pooling
- D) Dedicated hardware

<details><summary>Megoldás</summary>

**D)**

</details>

**4.** Melyik állítás igaz a konténerekre?
- A) Minden konténer saját OS kernelt futtat
- B) A konténerek a host OS kerneljét használják közösen
- C) Erősebb izolációt adnak, mint a VM-ek
- D) Hypervisor nélkül nem futhatnak

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mit tesz lehetővé a VRF?
- A) Több VLAN-t egy porton
- B) Több, egymástól elszigetelt routing táblát egy routeren, átfedő IP-címekkel
- C) Routing protokollok titkosítását
- D) A VM-ek közötti forgalom switchelését

<details><summary>Megoldás</summary>

**B)**

</details>

**6.** Melyik paranccsal nézed meg a `CUST1` VRF routing tábláját?
- A) `show ip route CUST1`
- B) `show vrf CUST1 route`
- C) `show ip route vrf CUST1`
- D) `show ip vrf route`

<details><summary>Megoldás</summary>

**C)**

</details>

**7.** Mi történik, ha egy már címmel rendelkező interfészen kiadod az `ip vrf forwarding` parancsot?
- A) A cím megmarad, és átkerül a VRF-be
- B) Az interfész IP-címe törlődik
- C) Az interfész leáll
- D) A parancsot elutasítja

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

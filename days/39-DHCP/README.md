# Day 39 – DHCP (Dinamikus címkiosztás)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 39 |
| **Témakör** | IP Services – Dynamic Host Configuration Protocol |
| **Forrás** | [Day 39 – DHCP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a DHCP célját és alapfunkcióit (lease, release, renew), a DORA folyamat négy üzenetét (Discover, Offer, Request, Ack), a DHCP relay szerepét, valamint Cisco routert DHCP szerverként, relay agentként és DHCP kliensként beállítani. |

> **Videó fejezetei:** Introduction · Things we'll cover · Purpose of DHCP · Basic Functions of DHCP · 'ipconfig /release' (Windows) · 'ipconfig /renew' (Windows) · DHCP Discover message · DHCP Offer message · DHCP Request message · DHCP Ack message · DORA · DHCP Relay · DHCP Server configuration · DHCP Relay configuration · DHCP Client configuration · Command Summary · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 39 Lab – DHCP (dinamikus címkiosztás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Purpose of DHCP – Mire való a DHCP?](#1-purpose-of-dhcp--mire-való-a-dhcp)
2. [Basic Functions – Lease, release, renew](#2-basic-functions--lease-release-renew)
3. [DORA – Discover, Offer, Request, Ack](#3-dora--discover-offer-request-ack)
4. [DHCP Relay – DHCP továbbítás](#4-dhcp-relay--dhcp-továbbítás)
5. [DHCP Server Configuration – Szerver beállítása](#5-dhcp-server-configuration--szerver-beállítása)
6. [DHCP Relay Configuration – Relay beállítása](#6-dhcp-relay-configuration--relay-beállítása)
7. [DHCP Client Configuration – Kliens beállítása](#7-dhcp-client-configuration--kliens-beállítása)
8. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#8-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
9. [Network Engineer szempont – DHCP hibakeresés](#9-network-engineer-szempont--dhcp-hibakeresés)
10. [Összefoglalás – CCNA vizsgafókusz](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Purpose of DHCP – Mire való a DHCP?

A **DHCP** (Dynamic Host Configuration Protocol) **automatikusan** kiosztja a hosztoknak a hálózati beállításokat, így nem kell minden eszközt kézzel konfigurálni.

| Amit a kliens kap | Példa |
|---|---|
| IP-cím + maszk | 192.168.1.10 /24 |
| **Default gateway** | 192.168.1.1 |
| **DNS szerver(ek)** | 8.8.8.8 |
| Domain név, lease idő, egyéb opciók | |

| Kinek | Címzés |
|---|---|
| Végfelhasználói eszközök (PC, telefon) | **DHCP** |
| Routerek, switchek, szerverek, nyomtatók | Általában **statikus** (vagy DHCP **reservation**) |

- **Portok:** szerver **UDP 67**, kliens **UDP 68**.
- Kis hálózatban (otthon) a router a DHCP szerver; céges hálózatban jellemzően egy **Windows/Linux szerver**.

---

## 2. Basic Functions – Lease, release, renew

- A cím **bérlet** (**lease**): meghatározott ideig érvényes, utána meg kell újítani.
- A szerver jegyzi, melyik címet kinek adta → ha a kliens elhagyja a hálózatot, a cím visszakerül a **pool**-ba.

```text
C:\> ipconfig /release     ! a kliens DHCP Release üzenettel visszaadja a címet (unicast a szervernek)
C:\> ipconfig /renew       ! új cím kérése (DORA)
C:\> ipconfig /all         ! DHCP szerver, Lease Obtained / Lease Expires
```

> A **DHCP Release** üzenetre a szerver **nem válaszol** – a kliens egyszerűen lemond a címről.

---

## 3. DORA – Discover, Offer, Request, Ack

```mermaid
sequenceDiagram
    participant C as Kliens (0.0.0.0)
    participant S as DHCP szerver
    C->>S: 1. DHCP Discover (broadcast)
    S->>C: 2. DHCP Offer (broadcast vagy unicast)
    C->>S: 3. DHCP Request (broadcast)
    S->>C: 4. DHCP Ack (broadcast vagy unicast)
```

| Üzenet | Irány | Forrás IP → Cél IP | Tartalom / cél |
|---|---|---|---|
| **Discover** | kliens → szerver | 0.0.0.0 → **255.255.255.255** (broadcast) | „Van itt DHCP szerver?” |
| **Offer** | szerver → kliens | szerver → bcast / unicast | Felajánlott cím + beállítások |
| **Request** | kliens → szerver | 0.0.0.0 → **255.255.255.255** | „Ezt a címet kérem” (melyik szerver ajánlatát fogadja el) |
| **Ack** | szerver → kliens | szerver → bcast / unicast | Megerősítés – a kliens használhatja a címet |

- Az Offer és Ack **unicast vagy broadcast** – attól függ, hogy a kliens a Discoverben beállította-e a **broadcast flag**-et (ha nem tud unicastot fogadni, amíg nincs címe).
- A Request azért **broadcast**, hogy **minden** szerver tudja, kinek az ajánlatát fogadta el a kliens (a többiek visszavehetik a felajánlott címet).
- A kliens a forrás MAC-címéből (és a **CHADDR** mezőből) azonosítható; a Discoverben a forrásport UDP 68, a célport UDP 67.

> **CCNA vizsgafókusz:** a **DORA sorrend**, a **broadcast/unicast** jelleg és a **67/68** portok gyakori kérdések.

---

## 4. DHCP Relay – DHCP továbbítás

A Discover **broadcast**, a router pedig **nem továbbítja** a broadcastot más hálózatba. Ha a DHCP szerver **másik alhálózatban** van, a kliens felőli router interfészét **relay agent**-ként kell beállítani:

- A relay agent a broadcast Discovert **unicastként** továbbküldi a szervernek (forrás: a saját interfész IP-je → a szerver ebből tudja, **melyik pool**-ból adjon).
- A választ visszaküldi a kliensnek.

```mermaid
flowchart LR
    PC["PC<br/>192.168.10.0/24"] -- "Discover (broadcast)" --> R1
    R1["R1 G0/1 192.168.10.1<br/>ip helper-address 10.0.0.100"] -- "unicast → 10.0.0.100" --> SRV["DHCP szerver<br/>10.0.0.100"]
```

---

## 5. DHCP Server Configuration – Szerver beállítása

```text
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10    ! ezeket ne ossza ki
R1(config)# ip dhcp pool LAB_POOL
R1(dhcp-config)# network 192.168.1.0 /24                         ! vagy 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
R1(dhcp-config)# dns-server 8.8.8.8 8.8.4.4
R1(dhcp-config)# domain-name jeremysitlab.com
R1(dhcp-config)# lease 0 5 30                                    ! nap óra perc (alap: 1 nap)
R1(dhcp-config)# ! lease infinite – lejárat nélkül
```

```text
R1# show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.1.11     0100.5079.6668.02       Dec 15 2026 08:05 PM    Automatic
192.168.1.12     0100.0c29.3a1b.44       Dec 15 2026 08:06 PM    Automatic

R1# show ip dhcp pool
R1# show ip dhcp conflict
```

> Az `excluded-address` **globális** parancs (nem a poolban!), és érdemes a gateway, szerverek, nyomtatók címeit kizárni.

---

## 6. DHCP Relay Configuration – Relay beállítása

A relay agentet a **kliens felőli** interfészen állítjuk be:

```text
R1(config)# interface g0/1
R1(config-if)# ip helper-address 10.0.0.100
R1# show ip interface g0/1
  ...
  Helper address is 10.0.0.100
```

> Az `ip helper-address` nem csak DHCP-t továbbít (pl. TFTP, DNS, NetBIOS is) – de CCNA szinten a DHCP relay a lényeg.

---

## 7. DHCP Client Configuration – Kliens beállítása

Egy Cisco router interfésze is kaphat címet DHCP-vel (pl. az otthoni/kisvállalati ISP felé):

```text
R2(config)# interface g0/0
R2(config-if)# ip address dhcp
R2(config-if)# no shutdown
R2# show ip interface brief
GigabitEthernet0/0   203.0.113.5   YES DHCP   up   up
```

> A DHCP-vel kapott default gateway-ből a router **statikus default route**-ot telepít (AD **254**).

**Parancsösszefoglaló:**

| Szerep | Parancsok |
|---|---|
| Szerver | `ip dhcp excluded-address`, `ip dhcp pool`, `network`, `default-router`, `dns-server`, `domain-name`, `lease` |
| Relay | `ip helper-address <szerver IP>` (kliens felőli interfészen) |
| Kliens | `ip address dhcp` |
| Ellenőrzés | `show ip dhcp binding`, `show ip dhcp pool`, `show ip interface` |

---

## 8. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi a DORA négy üzenete sorrendben, és melyik a kliens által küldött kettő?

<details><summary>Megoldás</summary>

**Discover, Offer, Request, Ack**. A kliens a **Discovert** és a **Requestet** küldi.

</details>

### Quiz 2

Mi a forrás- és cél IP-cím egy DHCP Discover üzenetben?

<details><summary>Megoldás</summary>

Forrás **0.0.0.0**, cél **255.255.255.255**.

</details>

### Quiz 3

A DHCP szerver a 10.0.0.100 címen van, a kliensek a 192.168.20.0/24 hálózatban (R1 G0/2). Mit kell beállítani R1-en?

<details><summary>Megoldás</summary>

```text
interface g0/2
 ip helper-address 10.0.0.100
```

</details>

### Quiz 4

Állíts be egy poolt a 172.16.0.0/24-re: gateway .1, DNS 1.1.1.1, lease 3 nap, és zárd ki a .1–.20 címeket!

<details><summary>Megoldás</summary>

```text
ip dhcp excluded-address 172.16.0.1 172.16.0.20
ip dhcp pool VLAN_X
 network 172.16.0.0 255.255.255.0
 default-router 172.16.0.1
 dns-server 1.1.1.1
 lease 3
```

</details>

### Quiz 5

Melyik UDP portot használja a DHCP szerver és melyiket a kliens?

<details><summary>Megoldás</summary>

Szerver **UDP 67**, kliens **UDP 68**.

</details>

---

## 9. Network Engineer szempont – DHCP hibakeresés

- **169.254.x.x** (APIPA) cím a Windows kliensen → **nem kapott** DHCP választ (nincs szerver, hiányzik az `ip helper-address`, rossz VLAN, a port err-disabled…).
- VLAN-onként (SVI-onként) kell `ip helper-address` – minden új VLAN-nál könnyű elfelejteni.
- `show ip dhcp conflict`: ha a szerver ütközést talál (valaki statikusan beállította a címet), azt kiveszi a poolból.
- A **DHCP Snooping** (Day 50) véd a „rogue” (kalóz) DHCP szerverek ellen.

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| DHCP | IP, maszk, gateway, DNS automatikus kiosztása |
| Portok | Szerver **UDP 67**, kliens **UDP 68** |
| DORA | **Discover** (bcast) → **Offer** → **Request** (bcast) → **Ack** |
| Release / Renew | `ipconfig /release`, `ipconfig /renew` |
| Relay | `ip helper-address` a **kliens felőli** interfészen |
| Szerver | `ip dhcp excluded-address` (globális), `ip dhcp pool`, `network`, `default-router`, `dns-server`, `lease` |
| Kliens | `ip address dhcp` |
| Ellenőrzés | `show ip dhcp binding`, `show ip dhcp pool` |

### Legfontosabb megjegyzendő ismeretek

- **DORA** sorrend; a Discover és Request **broadcast**.
- Más alhálózatban lévő szerverhez **`ip helper-address`** kell.
- Az `excluded-address` **globális** konfigurációs parancs.

> **Kapcsolódó későbbi tananyag:** Day 38 – DNS · Day 44–45 – NAT · Day 50 – DHCP Snooping · Day 51 – Dynamic ARP Inspection.

> 🧪 **Gyakorold:** [Day 39 Lab – DHCP (dinamikus címkiosztás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mi a DHCP üzenetek helyes sorrendje?
- A) Discover, Request, Offer, Ack
- B) Discover, Offer, Request, Ack
- C) Request, Offer, Discover, Ack
- D) Offer, Discover, Ack, Request

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik parancs állítja be a routert DHCP relay agentként?
- A) `ip dhcp relay 10.0.0.1`
- B) `ip helper-address 10.0.0.1`
- C) `ip dhcp server 10.0.0.1`
- D) `ip forward-protocol dhcp`

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik portokat használja a DHCP?
- A) TCP 67/68
- B) UDP 53
- C) UDP 67 (szerver), UDP 68 (kliens)
- D) UDP 68 (szerver), UDP 67 (kliens)

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Hol kell kiadni az `ip dhcp excluded-address` parancsot?
- A) A DHCP pool konfigurációs módjában
- B) Interfész konfigurációs módban
- C) Global configuration módban
- D) Privileged EXEC módban

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik paranccsal kap egy router interfész IP-címet DHCP-vel?
- A) `ip address auto`
- B) `ip dhcp client`
- C) `ip address dhcp`
- D) `dhcp enable`

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

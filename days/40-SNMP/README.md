# Day 40 – SNMP (Hálózatfelügyelet)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 40 |
| **Témakör** | IP Services – Simple Network Management Protocol |
| **Forrás** | [Day 40 – SNMP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni az SNMP célját, műveleteit és komponenseit (NMS, agent, MIB, OID), ismerni az SNMP verziókat (v1, v2c, v3) és üzenettípusokat (Get, Set, Trap, Inform, Response), valamint SNMPv2c-t beállítani egy Cisco eszközön. |

> **Videó fejezetei:** Introduction · Things we'll cover · SNMP intro · SNMP operations · SNMP components · SNMP OIDs · SNMP versions · SNMP messages (Read, Write, Notification, Response) · SNMPv2c configuration · Wireshark capture (trap) · SNMP summary · Quiz 1–5

> 🧪 **Lab:** [Day 40 Lab – SNMP (hálózatfelügyelet)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [SNMP Intro & Operations – Az SNMP alapjai](#1-snmp-intro--operations--az-snmp-alapjai)
2. [SNMP Components – Komponensek](#2-snmp-components--komponensek)
3. [SNMP OIDs – Objektumazonosítók](#3-snmp-oids--objektumazonosítók)
4. [SNMP Versions – Verziók](#4-snmp-versions--verziók)
5. [SNMP Messages – Üzenettípusok](#5-snmp-messages--üzenettípusok)
6. [SNMPv2c Configuration – Beállítás](#6-snmpv2c-configuration--beállítás)
7. [Wireshark Capture (Trap) – Csomagelemzés](#7-wireshark-capture-trap--csomagelemzés)
8. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#8-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
9. [Network Engineer szempont – Monitorozás a gyakorlatban](#9-network-engineer-szempont--monitorozás-a-gyakorlatban)
10. [Összefoglalás – CCNA vizsgafókusz](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. SNMP Intro & Operations – Az SNMP alapjai

Az **SNMP** (Simple Network Management Protocol) egy ipari szabvány a hálózati eszközök **felügyeletére és kezelésére** – 1988 óta létezik, ma is széles körben használják.

**Három fő művelet:**

| Művelet | Ki kezdeményez | Példa |
|---|---|---|
| **Lekérdezés** (read) | Az NMS az eszköztől | Interfész állapota, CPU-terhelés, forgalom |
| **Beállítás** (write) | Az NMS az eszközön | Interfész IP-címének módosítása |
| **Értesítés** (notification) | Az **eszköz** az NMS-nek | „Az interfész leállt!” (trap/inform) |

```mermaid
flowchart LR
    NMS["NMS<br/>(SNMP manager)"] -- "Get / Set (UDP 161)" --> R1["R1<br/>SNMP agent"]
    NMS -- "Get / Set" --> SW1["SW1<br/>SNMP agent"]
    R1 -- "Trap / Inform (UDP 162)" --> NMS
    SW1 -- "Trap / Inform" --> NMS
```

---

## 2. SNMP Components – Komponensek

| Komponens | Hol fut | Feladat |
|---|---|---|
| **NMS** (Network Management Station) | Monitorozó szerver | Az **SNMP manager** szoftver: lekérdez, beállít, fogadja az értesítéseket, megjeleníti (grafikonok, riasztások) |
| **SNMP manager** | NMS-en | A kommunikációért felelős szoftverrész |
| **SNMP application** | NMS-en | Felület a rendszergazdának |
| **Managed device** | Router, switch, szerver… | A felügyelt eszköz |
| **SNMP agent** | A managed device-on | Kommunikál az NMS-sel |
| **MIB** (Management Information Base) | A managed device-on | Az eszköz **változóinak** (objektumainak) struktúrája és értékei |

---

## 3. SNMP OIDs – Objektumazonosítók

A MIB minden változóját egy **OID** (Object Identifier) azonosítja. Az OID-ok **hierarchikus fában** vannak, pontokkal elválasztott számokkal.

```text
  iso(1).org(3).dod(6).internet(1).mgmt(2).mib-2(1).system(1).sysName(5)
  → 1.3.6.1.2.1.1.5        (az eszköz hostname-je)

  1.3.6.1.2.1.1.1   sysDescr     (eszközleírás, IOS verzió)
  1.3.6.1.2.1.1.3   sysUpTime    (bekapcsolva töltött idő)
  1.3.6.1.2.1.2.2   ifTable      (interfész tábla)
```

> A szabványos OID-ok mellett a gyártók **saját** (enterprise) OID-okat is definiálnak (Cisco: 1.3.6.1.4.1.9). A vizsgán nem kell OID-okat fejből tudni, csak a fogalmat.

---

## 4. SNMP Versions – Verziók

| Verzió | Jellemző | Biztonság |
|---|---|---|
| **SNMPv1** | Az eredeti | **Community string** (jelszó) **titkosítatlanul** |
| **SNMPv2c** | GetBulk és Inform üzenetek; a „c” = **community** | **Community string**, titkosítatlan |
| **SNMPv3** | Biztonságos verzió | **Hitelesítés**, **titkosítás**, integritás (felhasználó alapú) |

> **CCNA vizsgafókusz:** **csak az SNMPv3** nyújt **titkosítást és hitelesítést** – éles környezetben ezt használd.

---

## 5. SNMP Messages – Üzenettípusok

| Kategória | Üzenet | Leírás |
|---|---|---|
| **Read** | **Get** | Egy (vagy több) változó értékének lekérése |
| | **GetNext** | A következő változó lekérése (a MIB bejárására) |
| | **GetBulk** (v2c+) | Sok változó egy kérésben |
| **Write** | **Set** | Változó értékének módosítása |
| **Notification** | **Trap** | Az agent értesíti az NMS-t – **nincs nyugta** (nem megbízható) |
| | **Inform** (v2c+) | Értesítés **nyugtázással** (Response jön rá) – megbízható |
| **Response** | **Response** | Válasz Get/Set/Inform üzenetre |

**Portok:**

| Kinek | Port |
|---|---|
| Agent (fogadja a Get/Set-et) | **UDP 161** |
| Manager / NMS (fogadja a Trap/Informot) | **UDP 162** |

---

## 6. SNMPv2c Configuration – Beállítás

```text
R1(config)# snmp-server contact admin@jeremysitlab.com      ! opcionális infó
R1(config)# snmp-server location Budapest_DC1_Rack3
R1(config)# snmp-server community Jeremy1 ro                 ! read-only community
R1(config)# snmp-server community Jeremy2 rw                 ! read-write community
R1(config)# snmp-server host 192.168.2.1 version 2c Jeremy1  ! NMS címe, ahova trapet küld
R1(config)# snmp-server enable traps snmp linkdown linkup    ! milyen trapeket küldjön
R1(config)# snmp-server enable traps config                  ! konfigváltozás trap
```

| Parancs | Feladat |
|---|---|
| `snmp-server community <str> ro/rw` | Community string – **RO**: csak Get, **RW**: Get + Set |
| `snmp-server host <IP> version 2c <str>` | Trap/Inform célpont (NMS) |
| `snmp-server enable traps …` | Trapek engedélyezése |
| `snmp-server contact / location` | Leíró adatok (sysContact, sysLocation) |

> A community string olyan, mint egy **jelszó**, de v1/v2c-ben **titkosítatlanul** megy a hálózaton. Ne használd az alapértelmezett „public”/„private” értékeket!

---

## 7. Wireshark Capture (Trap) – Csomagelemzés

Egy interfész leállításakor (`shutdown`) R1 trapet küld:

```text
Source        Destination   Protocol  Info
192.168.1.1   192.168.2.1   SNMP      snmpV2-trap 1.3.6.1.2.1.1.3.0 1.3.6.1.6.3.1.1.4.1.0 ...
  User Datagram Protocol, Src Port: 54321, Dst Port: 162
  Simple Network Management Protocol
    version: v2c (1)
    community: Jeremy1          ← olvasható! (titkosítatlan)
    data: snmpV2-trap
      variable-bindings: ... linkDown ...
```

> A capture megmutatja, hogy a **community string cleartext** – ezért kell SNMPv3.

---

## 8. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik SNMP üzenetet használja az NMS egy változó értékének **módosítására**?

<details><summary>Megoldás</summary>

**Set.**

</details>

### Quiz 2

Mi a különbség a Trap és az Inform között?

<details><summary>Megoldás</summary>

Mindkettő értesítés az agenttől; a **Trap nem nyugtázott**, az **Inform nyugtázott** (Response jön rá) – megbízható. Az Inform v2c-től elérhető.

</details>

### Quiz 3

Melyik porton fogadja az agent a lekérdezéseket, és melyiken az NMS a trapeket?

<details><summary>Megoldás</summary>

Agent: **UDP 161**; NMS: **UDP 162**.

</details>

### Quiz 4

Melyik SNMP verzió nyújt titkosítást?

<details><summary>Megoldás</summary>

Csak az **SNMPv3**.

</details>

### Quiz 5

Mi a MIB és mi az OID?

<details><summary>Megoldás</summary>

A **MIB** az eszköz által kezelt változók (objektumok) gyűjteménye/struktúrája; az **OID** egy-egy változó hierarchikus azonosítója (pl. 1.3.6.1.2.1.1.5).

</details>

---

## 9. Network Engineer szempont – Monitorozás a gyakorlatban

- Tipikus NMS szoftverek: **Zabbix**, **PRTG**, **LibreNMS**, SolarWinds, Cisco Prime / Catalyst Center. Ezek SNMP-vel rajzolják a forgalmi grafikonokat és riasztanak.
- Az SNMP-t **ACL**-lel korlátozd, hogy csak az NMS érje el: `snmp-server community Titok ro 10` (ACL 10 csak az NMS címét engedi).
- **RW** community-t csak indokolt esetben adj meg – vele távolról módosítható a konfiguráció.
- Modern alternatíva: **streaming telemetry** (NETCONF/gRPC) – push alapú, sűrűbb adatgyűjtés; de az SNMP még mindig mindenhol jelen van.

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| SNMP | Eszközök felügyelete: lekérdezés, beállítás, értesítés |
| Komponensek | **NMS** (manager + application), **managed device** (agent + **MIB**) |
| OID | Hierarchikus változóazonosító (1.3.6.1…) |
| Verziók | v1, **v2c** (community, GetBulk, Inform), **v3** (hitelesítés + **titkosítás**) |
| Read | Get, GetNext, GetBulk |
| Write | Set |
| Notification | **Trap** (nyugta nélkül), **Inform** (nyugtázott) |
| Portok | Agent **UDP 161**, manager **UDP 162** |
| v2c konfig | `snmp-server community <str> ro/rw`, `snmp-server host`, `snmp-server enable traps` |

### Legfontosabb megjegyzendő ismeretek

- **UDP 161** (agent) és **UDP 162** (trap/inform az NMS felé).
- **Trap = nincs nyugta**, **Inform = nyugtázott**.
- Csak az **SNMPv3** biztonságos (titkosítás, hitelesítés).

> **Kapcsolódó későbbi tananyag:** Day 41 – Syslog · Day 42 – SSH · Day 59–62 – Network Automation, REST API, SDN.

> 🧪 **Gyakorold:** [Day 40 Lab – SNMP (hálózatfelügyelet)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik SNMP üzenetet küldi az agent nyugtázás nélkül az NMS-nek egy esemény után?
- A) Get
- B) Set
- C) Trap
- D) Inform

<details><summary>Megoldás</summary>

**C) Trap.**

</details>

**2.** Melyik porton fogadja az NMS a trap üzeneteket?
- A) UDP 161
- B) UDP 162
- C) TCP 161
- D) UDP 514

<details><summary>Megoldás</summary>

**B) UDP 162.**

</details>

**3.** Melyik SNMP verzió támogat titkosítást?
- A) SNMPv1
- B) SNMPv2c
- C) SNMPv3
- D) Mindegyik

<details><summary>Megoldás</summary>

**C) SNMPv3.**

</details>

**4.** Hol található a MIB?
- A) Az NMS-en
- B) A managed device-on (az agentnél)
- C) A DNS szerveren
- D) A syslog szerveren

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mit tesz lehetővé a `snmp-server community ABC ro` parancs?
- A) Az NMS olvashatja és írhatja az eszköz változóit
- B) Az NMS csak olvashatja az eszköz változóit
- C) Az eszköz trapet küld az ABC hosztnak
- D) SNMPv3 felhasználót hoz létre

<details><summary>Megoldás</summary>

**B)** – RO = read-only.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

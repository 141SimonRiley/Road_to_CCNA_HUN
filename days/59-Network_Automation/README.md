# Day 59 – Intro to Network Automation + AI & Machine Learning (Hálózatautomatizálás, AI/ML)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 59 (2 videó) |
| **Témakör** | Automation and Programmability – hálózati síkok, SDN alapok, AI/ML |
| **Forrás** | [Day 59 – Intro to Network Automation / AI & ML](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az automatizálás előnyeinek, a hálózati funkciók logikai síkjainak (data, control, management plane), az ASIC/TCAM szerepének, az SDN architektúrának (SBI, NBI, controller), valamint a mesterséges intelligencia és a gépi tanulás alapfogalmainak (supervised, unsupervised, reinforcement, deep learning; predictive és generative AI) és hálózati felhasználásuknak megértése. |

> **Part 1 fejezetei:** Introduction · Things we'll cover · Network Automation intro · Logical planes of network functions · Data Plane · Control Plane · Management Plane · Data Plane (ASICs) · Software-Defined Networking (SDN) · Southbound Interface (SBI) · Northbound Interface (NBI) · Traditional automation vs SDN · Things we covered · Quiz 1–5
>
> **Part 2 fejezetei:** Introduction · Acing the CCNA Exam · What is AI? · What is ML? · Types of ML · Supervised learning · Unsupervised learning · Reinforcement learning · Deep learning · Types of ML (summary) · Predictive & Generative AI · Predictive AI · Generative AI · Predictive & Generative AI in networks · AI in Cisco Catalyst Center · Summary · Quiz 1–3 · Outro

---

## Tartalom

**1. rész – Intro to Network Automation**

1. [Network Automation Intro – Miért automatizáljunk?](#1-network-automation-intro--miért-automatizáljunk)
2. [Logical Planes – A hálózati funkciók logikai síkjai](#2-logical-planes--a-hálózati-funkciók-logikai-síkjai)
3. [Data Plane (ASICs) – Hardveres továbbítás](#3-data-plane-asics--hardveres-továbbítás)
4. [Software-Defined Networking – SDN](#4-software-defined-networking--sdn)
5. [SBI & NBI – Southbound és Northbound interfész](#5-sbi--nbi--southbound-és-northbound-interfész)
6. [Traditional Automation vs SDN – Hagyományos automatizálás vs SDN](#6-traditional-automation-vs-sdn--hagyományos-automatizálás-vs-sdn)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)

**2. rész – AI & Machine Learning**

8. [What is AI? What is ML? – Alapfogalmak](#8-what-is-ai-what-is-ml--alapfogalmak)
9. [Types of ML – A gépi tanulás típusai](#9-types-of-ml--a-gépi-tanulás-típusai)
10. [Predictive & Generative AI – Prediktív és generatív AI](#10-predictive--generative-ai--prediktív-és-generatív-ai)
11. [AI in Networks & Catalyst Center – AI a hálózatokban](#11-ai-in-networks--catalyst-center--ai-a-hálózatokban)
12. [Quiz 1–3 – Gyakorló feladatok (a 2. videó kvízei alapján)](#12-quiz-13--gyakorló-feladatok-a-2-videó-kvízei-alapján)

**Lezárás**

13. [Network Engineer szempont – Automatizálás a gyakorlatban](#13-network-engineer-szempont--automatizálás-a-gyakorlatban)
14. [Összefoglalás – CCNA vizsgafókusz](#14-összefoglalás--ccna-vizsgafókusz)
15. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

# 1. rész – Intro to Network Automation

## 1. Network Automation Intro – Miért automatizáljunk?

A hagyományos hálózatkezelés: eszközönként, **kézzel**, CLI-n. Ez lassú, és **emberi hibákra** hajlamos (a kiesések jelentős részét konfigurációs hiba okozza).

| Az automatizálás előnye | Magyarázat |
|---|---|
| **Kevesebb emberi hiba** | Ugyanaz a sablon mindenhol |
| **Gyorsabb, skálázható** | Száz eszköz egyszerre |
| **Konzisztens konfiguráció** | Szabványos, ellenőrizhető állapot; **compliance** |
| **Olcsóbb üzemeltetés** | Kevesebb kézi munkaóra (OPEX) |
| **Jobb rálátás** | Adatgyűjtés, elemzés (telemetria) |

Eszközök: **Python** szkriptek, **Ansible/Puppet/Chef** (Day 63), **REST API-k** (Day 61), **SDN controllerek** (Day 62).

---

## 2. Logical Planes – A hálózati funkciók logikai síkjai

| Sík | Feladat | Példák |
|---|---|---|
| **Data plane** (forwarding plane) | A **felhasználói forgalom továbbítása** – minden, ami a frame/csomag fogadásával, döntésével és kiküldésével jár | L2 forwarding (MAC tábla), L3 routing döntés, ACL szűrés, NAT, encapsulation, TTL csökkentés, port security |
| **Control plane** | **Vezérli**, hogyan döntsön a data plane – táblák felépítése | Routing protokollok (OSPF, EIGRP, BGP), STP, ARP, MAC learning |
| **Management plane** | Az eszköz **kezelése** – nem befolyásolja közvetlenül a továbbítást | SSH/Telnet, SNMP, Syslog, NTP |

> A control plane üzenetei (pl. OSPF hello) és a management forgalom az eszköz **CPU**-jának szólnak – ezeket **overhead** forgalomnak is nevezik.

---

## 3. Data Plane (ASICs) – Hardveres továbbítás

- A switchek/routerek data plane-je nem a CPU-n fut (lassú lenne), hanem speciális hardveren: **ASIC** (Application-Specific Integrated Circuit).
- A control plane (CPU) által épített táblákat (MAC tábla, routing tábla) speciális memóriába tölti: **TCAM** (Ternary Content-Addressable Memory) – egyetlen lépésben, rendkívül gyorsan keres.

```mermaid
flowchart TB
    CPU["CPU – control plane<br/>(OSPF, STP, MAC learning)"] -- "táblák letöltése" --> TCAM["TCAM / ASIC – data plane"]
    IN["Bejövő frame/csomag"] --> TCAM
    TCAM --> OUT["Kimenő port"]
```

---

## 4. Software-Defined Networking – SDN

Hagyományosan **minden eszköznek saját (elosztott) control plane-je** van. Az **SDN** (Software-Defined Networking) a control plane-t – részben vagy egészben – egy központi **SDN controller**-be **centralizálja**, a hálózatot **programozhatóvá** teszi.

```mermaid
flowchart TB
    APP["Alkalmazások / szkriptek<br/>(application layer)"] -- "NBI – REST API" --> CTRL["SDN Controller<br/>(control layer)"]
    CTRL -- "SBI – OpenFlow, NETCONF, RESTCONF, OpFlex…" --> D1["Router"]
    CTRL -- "SBI" --> D2["Switch"]
    CTRL -- "SBI" --> D3["Switch"]
```

| SDN réteg | Tartalom |
|---|---|
| **Application layer** | Alkalmazások, szkriptek – megmondják, mit akarunk |
| **Control layer** | SDN **controller** – a hálózat központi „agya” |
| **Infrastructure layer** | A hálózati eszközök (data plane) |

---

## 5. SBI & NBI – Southbound és Northbound interfész

| Interfész | Irány | Protokollok/példák |
|---|---|---|
| **SBI** (Southbound Interface) | Controller ↔ **eszközök** | **OpenFlow**, Cisco **OpFlex**, **NETCONF**, **RESTCONF**, (SSH, SNMP) |
| **NBI** (Northbound Interface) | Controller ↔ **alkalmazások/admin** | Tipikusan **REST API** (JSON adat) |

- Az **API** (Application Programming Interface) lehetővé teszi, hogy programok egymással kommunikáljanak.
- Az NBI-n keresztül a controller **teljes hálózatról** gyűjtött adatai lekérdezhetők, és egy helyről módosítható a konfiguráció.

---

## 6. Traditional Automation vs SDN – Hagyományos automatizálás vs SDN

| | Hagyományos automatizálás | SDN |
|---|---|---|
| Hogyan | Python szkriptek, Ansible stb. **közvetlenül** az eszközöknek (pl. SSH-n) | Központi controller, NBI-n kapjuk az adatot/küldjük a szándékot |
| Control plane | Elosztott (minden eszközön) | Központosított (részben vagy teljesen) |
| Előny | Nem kell új infrastruktúra | Hálózat-szintű nézet, intent-based működés |

> Az SDN nem feltétlenül jelenti, hogy *mindent* a controller dönt – pl. a Cisco SD-Access-ben az eszközök control plane-je is fut (Day 62).

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik síkhoz tartozik: a) OSPF szomszédság, b) NAT fordítás, c) SSH bejelentkezés, d) STP BPDU, e) ACL alapú szűrés?

<details><summary>Megoldás</summary>

a) **control**, b) **data**, c) **management**, d) **control**, e) **data**.

</details>

### Quiz 2

Mi a TCAM szerepe?

<details><summary>Megoldás</summary>

Speciális memória, amelybe a CPU által épített táblák kerülnek, így az ASIC hardveresen, nagyon gyorsan tud keresni/továbbítani.

</details>

### Quiz 3

Melyik interfész köti össze az SDN controllert a hálózati eszközökkel?

<details><summary>Megoldás</summary>

A **southbound interface (SBI)**.

</details>

### Quiz 4

Mondj két SBI protokollt!

<details><summary>Megoldás</summary>

Pl. **OpenFlow**, **OpFlex**, **NETCONF**, **RESTCONF**.

</details>

### Quiz 5

Milyen API-t használ tipikusan az NBI, és milyen adatformátummal?

<details><summary>Megoldás</summary>

**REST API**, **JSON** adatformátummal.

</details>

---

# 2. rész – AI & Machine Learning

> Jeremy tanácsa (**Acing the CCNA Exam**): a CCNA v1.1 témakörei között megjelent az AI/ML alapjai – fogalmi szinten kell érteni, nem matematikailag.

## 8. What is AI? What is ML? – Alapfogalmak

| Fogalom | Definíció |
|---|---|
| **AI** (Artificial Intelligence) | Olyan rendszerek, amelyek emberi intelligenciát igénylő feladatokat oldanak meg (tanulás, következtetés, nyelv, felismerés) |
| **ML** (Machine Learning) | Az AI egy **részterülete**: a rendszer **adatokból tanul** szabályokat/mintázatokat ahelyett, hogy explicit módon beprogramoznák |
| **Deep learning** | Az ML részterülete: sok rétegű **neurális hálózatok** |

```text
┌──────────────────────── AI ─────────────────────────┐
│        ┌────────────── ML ───────────────┐          │
│        │     ┌──── Deep learning ────┐   │          │
│        │     └───────────────────────┘   │          │
│        └─────────────────────────────────┘          │
└─────────────────────────────────────────────────────┘
```

---

## 9. Types of ML – A gépi tanulás típusai

| Típus | Tanító adat | Működés | Példa |
|---|---|---|---|
| **Supervised learning** (felügyelt) | **Címkézett** adatok (bemenet + helyes kimenet) | Megtanulja a bemenet → kimenet leképezést; **classification** (kategória) vagy **regression** (szám) | Spam / nem spam; forgalomnövekedés becslése |
| **Unsupervised learning** (felügyelet nélküli) | **Címkézetlen** adatok | Rejtett struktúrát, csoportokat (**clustering**), **anomáliákat** keres | Hasonló viselkedésű eszközök csoportosítása, szokatlan forgalom |
| **Reinforcement learning** (megerősítéses) | Nincs kész adat – **környezet** | Egy **agent** cselekszik, **jutalmat/büntetést** kap, próbálkozással tanul | Játékok, robotika, optimális útvonal-/erőforrás-választás |
| **Deep learning** | Nagy mennyiségű adat (felügyelt vagy nem) | Sok rejtett rétegű neurális háló, automatikus jellemzőkinyerés | Kép- és beszédfelismerés, LLM-ek |

---

## 10. Predictive & Generative AI – Prediktív és generatív AI

| | **Predictive AI** | **Generative AI** |
|---|---|---|
| Cél | **Előrejelzés** a múltbeli adatok alapján | **Új tartalom létrehozása** (szöveg, kód, kép) |
| Működés | Mintázatfelismerés → következtetés a jövőre | A tanult mintázatok alapján új kimenetet generál (pl. **LLM** – Large Language Model) |
| Hálózati példa | Kapacitás kifogyásának, eszközhibának előrejelzése; anomália-detektálás | Konfiguráció/szkript generálása természetes nyelvű kérésből, hibaelhárítási asszisztens (chatbot) |

> A generatív AI kimenetét **mindig ellenőrizni kell** – „hallucinálhat”, azaz magabiztosan helytelen választ adhat.

---

## 11. AI in Networks & Catalyst Center – AI a hálózatokban

**Cisco Catalyst Center** (korábban **DNA Center**) AI/ML funkciói:
- **AI Network Analytics** – a hálózat „normális” viselkedésének (baseline) megtanulása, és az ettől való **eltérések** (anomáliák) jelzése – a statikus küszöbök helyett dinamikus küszöbök.
- **Prediktív** elemzés: problémák előrejelzése, mielőtt a felhasználók észlelnék.
- **Endpoint Analytics** – ML-alapú eszköz-felismerés és csoportosítás (profiling).
- **AI-alapú hibaelhárítás**, gyökérok-elemzés és javaslatok; generatív **AI assistant** természetes nyelvű kérdésekhez.

---

## 12. Quiz 1–3 – Gyakorló feladatok (a 2. videó kvízei alapján)

### Quiz 1

Milyen ML típus tanul címkézett adatokból?

<details><summary>Megoldás</summary>

**Supervised learning.**

</details>

### Quiz 2

Egy rendszer a forgalmi adatok alapján – előzetes címkék nélkül – csoportosítja a hálózati eszközöket viselkedésük szerint. Milyen ML típus?

<details><summary>Megoldás</summary>

**Unsupervised learning** (clustering).

</details>

### Quiz 3

Egy eszköz azt jelzi, hogy egy WAN link kapacitása a trend alapján 3 hét múlva betelik. Predictive vagy generative AI?

<details><summary>Megoldás</summary>

**Predictive AI.**

</details>

---

# Lezárás

## 13. Network Engineer szempont – Automatizálás a gyakorlatban

- Kezdd kicsiben: **show** parancsok kimenetének automatikus gyűjtése (Python + Netmiko), konfigurációs mentések, majd sablonos konfigurációk (Jinja2 + Ansible).
- Ismerd a síkokat hibaelhárításkor is: ha a CPU 100%-on van (control/management plane), a data plane (ASIC) általában még továbbít – de a routing protokollok szomszédságai leeshetnek.
- AI eszközök (ChatGPT, Copilot, Catalyst Center AI) gyorsítanak, de a kimenetet **labban teszteld**, mielőtt élesbe kerül.

---

## 14. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Data plane | Felhasználói forgalom továbbítása (forwarding, ACL, NAT, encapsulation) – ASIC/TCAM |
| Control plane | Táblák építése (OSPF, STP, ARP, MAC learning) |
| Management plane | Eszközkezelés (SSH, SNMP, Syslog, NTP) |
| SDN | Központosított control plane, controller, programozható hálózat |
| SBI | Controller ↔ eszközök (OpenFlow, OpFlex, NETCONF, RESTCONF) |
| NBI | Controller ↔ alkalmazások (REST API, JSON) |
| Supervised / unsupervised / reinforcement | Címkézett adat / címkézetlen (clustering, anomália) / jutalom-büntetés |
| Predictive / generative AI | Előrejelzés / új tartalom (LLM) |

### Legfontosabb megjegyzendő ismeretek

- **Három sík**: data, control, management – tudd besorolni a funkciókat!
- **SBI lefelé, NBI felfelé** (REST).
- Az ML típusai és egy-egy hálózati példa.

> **Kapcsolódó későbbi tananyag:** Day 60 – JSON, XML, YAML · Day 61 – REST APIs · Day 62 – SDN · Day 63 – Ansible, Puppet, Chef.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik a **control plane** funkciója?
- A) ACL-alapú csomagszűrés
- B) OSPF szomszédság kiépítése
- C) SSH hozzáférés
- D) NAT fordítás

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik interfészen kommunikál az SDN controller az alkalmazásokkal?
- A) SBI
- B) NBI
- C) EBI
- D) WBI

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik **nem** SBI protokoll?
- A) OpenFlow
- B) NETCONF
- C) OpFlex
- D) OSPF

<details><summary>Megoldás</summary>

**D)**

</details>

**4.** Melyik ML típusnál tanul egy agent jutalmak és büntetések alapján?
- A) Supervised
- B) Unsupervised
- C) Reinforcement
- D) Generative

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik hardver felel a gyors, hardveres továbbításért egy switchben?
- A) CPU
- B) ASIC (TCAM-mal)
- C) NVRAM
- D) Flash

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

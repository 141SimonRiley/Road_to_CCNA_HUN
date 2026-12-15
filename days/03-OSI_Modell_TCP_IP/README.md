# Day 3 – OSI Model & TCP/IP Suite (OSI- és TCP/IP-modell)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 3 |
| **Témakör** | Network Fundamentals |
| **Forrás** | [Day 3 – How the TCP/IP Model Actually Works](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A hálózati kommunikáció rétegelt működésének, a TCP/IP- és az OSI-modell felépítésének, az adatbeágyazás (encapsulation) folyamatának és a PDU-k elnevezésének megértése. |

> **Videó fejezetei:** Protocols and Standards · A bit of history · Who defines the standards? · Layered models · Analogies (letter, model, separation) · The TCP/IP model · Layer 1–5 · Encapsulation & decapsulation · Protocol data units · Adjacent-layer / Same-layer interaction · Separation of layers · The OSI model · Other versions · Review

> 🧪 **Lab:** [Day 3 Lab – OSI Model](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Protocols and Standards – Protokollok és szabványok](#1-protocols-and-standards--protokollok-és-szabványok)
2. [A bit of history – Egy kis történelem](#2-a-bit-of-history--egy-kis-történelem)
3. [Who defines the standards? – Ki határozza meg a szabványokat?](#3-who-defines-the-standards--ki-határozza-meg-a-szabványokat)
4. [Layered Models – Rétegelt modellek](#4-layered-models--rétegelt-modellek)
5. [The TCP/IP Model – A TCP/IP-modell](#5-the-tcpip-model--a-tcpip-modell)
6. [Layer 1–5 – A rétegek részletesen](#6-layer-15--a-rétegek-részletesen)
7. [Encapsulation & Decapsulation – Adatbeágyazás és kibontás](#7-encapsulation--decapsulation--adatbeágyazás-és-kibontás)
8. [Protocol Data Units (PDU) – Protokoll-adategységek](#8-protocol-data-units-pdu--protokoll-adategységek)
9. [Adjacent-layer & Same-layer Interaction – Rétegek közötti kapcsolatok](#9-adjacent-layer--same-layer-interaction--rétegek-közötti-kapcsolatok)
10. [Separation of Layers – A rétegek elkülönítése](#10-separation-of-layers--a-rétegek-elkülönítése)
11. [The OSI Model – Az OSI-modell](#11-the-osi-model--az-osi-modell)
12. [Other Versions – Modellváltozatok összehasonlítása](#12-other-versions--modellváltozatok-összehasonlítása)
13. [Network Engineer szempont – Rétegalapú hibakeresés](#13-network-engineer-szempont--rétegalapú-hibakeresés)
14. [Összefoglalás – CCNA vizsgafókusz](#14-összefoglalás--ccna-vizsgafókusz)
15. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Protocols and Standards – Protokollok és szabványok

### Definíció

A **protokoll (Protocol)** olyan szabályrendszer, amely meghatározza, hogyan kommunikálnak egymással a hálózati eszközök és alkalmazások: milyen formátumú üzeneteket küldenek, hogyan címzik egymást, és hogyan kezelik a hibákat.

A **szabvány (Standard)** egy elfogadott, dokumentált műszaki előírás. Egy protokollból akkor lesz szabvány, ha egy szabványügyi szervezet hivatalosan elfogadja és közzéteszi.

A szabványok legfontosabb célja az **Interoperability** (együttműködési képesség): különböző gyártók eszközei is tudjanak egymással kommunikálni.

| Fogalom | Jelentés | Példa |
|---|---|---|
| **Open Standard** | Nyilvános, bármely gyártó implementálhatja | Ethernet, IP, TCP, OSPF |
| **Proprietary Protocol** | Egy gyártó saját, általa kontrollált protokollja | CDP, VTP, EIGRP (eredetileg)* |

\* Az EIGRP-t a Cisco 2013-ban részben nyilvánossá tette (RFC 7868), de a gyakorlatban továbbra is főleg Cisco-eszközökön használják.

> **Network Engineer szempont:** egy multi-vendor környezetben (pl. Cisco switch + Fortinet tűzfal + Juniper router) csak nyílt szabványokra lehet építeni. Ha egy Cisco-specifikus protokollt választasz, az később gyártóváltásnál gondot okozhat.

---

## 2. A bit of history – Egy kis történelem

A hálózatok korai időszakában (1960–70-es évek) minden gyártó saját, zárt hálózati architektúrát fejlesztett (pl. IBM SNA, DEC DECnet). Ezek nem tudtak egymással kommunikálni, így egy cég gyakorlatilag egy gyártóhoz kötődött (**vendor lock-in**).

| Időszak | Esemény |
|---|---|
| 1960-as évek | Az amerikai védelmi minisztérium (US DoD) finanszírozza az **ARPANET**-et |
| 1974 | **Vint Cerf** és **Bob Kahn** publikálja a TCP alapjait |
| 1970–80-as évek | Az ISO kidolgozza az **OSI-modellt** és protokollcsaládját |
| 1983 | Az ARPANET átáll a TCP/IP-re – ez az internet „születésnapja” |
| 1990-es évek | A TCP/IP egyeduralkodóvá válik, az OSI-protokollok nem terjednek el |

### Miért a TCP/IP nyert?

| TCP/IP | OSI |
|---|---|
| Nyílt, ingyenesen elérhető szabványok | Lassú, bürokratikus szabványosítás |
| **Bottom-up** fejlesztés: előbb működő protokoll, aztán szabvány | **Top-down** fejlesztés: előbb a modell, aztán a protokollok |
| Már működött az ARPANET-en | Mire elkészült, a TCP/IP már elterjedt |

> **CCNA vizsgafókusz:** az OSI-**protokollcsalád** gyakorlatilag nem használt, az OSI-**modell** viszont ma is a hálózati terminológia alapja („Layer 2 switch”, „Layer 3 probléma”).

---

## 3. Who defines the standards? – Ki határozza meg a szabványokat?

| Szervezet | Teljes név | Mit szabványosít? |
|---|---|---|
| **IEEE** | Institute of Electrical and Electronics Engineers | LAN-technológiák: Ethernet (802.3), Wi-Fi (802.11), VLAN (802.1Q) |
| **IETF** | Internet Engineering Task Force | Internetes protokollok: IP, TCP, UDP, HTTP, DNS – **RFC**-k formájában |
| **ISO** | International Organization for Standardization | Az OSI-modell |
| **TIA** | Telecommunications Industry Association | Kábelezési szabványok (pl. T568A/B – lásd Day 2) |

### RFC – Request for Comments

Az **RFC** az IETF által kiadott, sorszámozott műszaki dokumentum. Az internetes protokollok hivatalos leírásai RFC-kben találhatók.

| RFC | Témakör |
|---|---|
| RFC 791 | IPv4 |
| RFC 768 | UDP |
| RFC 9293 | TCP (a régi RFC 793 utódja) |
| RFC 1918 | Privát IPv4-címtartományok |
| RFC 8200 | IPv6 |

Nem minden RFC szabvány: vannak tájékoztató (Informational), kísérleti (Experimental) és tréfás (április 1-jei) RFC-k is.

> **Network Engineer szempont:** ha egy protokoll pontos működése a kérdés (pl. egy fejléc mezője), az RFC az elsődleges forrás. Elérhetőség: [rfc-editor.org](https://www.rfc-editor.org/).

---

## 4. Layered Models – Rétegelt modellek

### Definíció

A **rétegelt hálózati modell (Layered Model)** a hálózati kommunikációt kisebb, jól elkülönített feladatokra, **rétegekre (Layers)** bontja. Minden réteg:

- szolgáltatást nyújt a **felette** lévő rétegnek,
- igénybe veszi az **alatta** lévő réteg szolgáltatásait,
- csak a saját feladatával foglalkozik.

| Előny | Jelentés |
|---|---|
| **Modularity** | A feladatok külön-külön fejleszthetők |
| **Interoperability** | Különböző gyártók rétegenként tudnak együttműködni |
| **Flexibility** | Egy réteg technológiája cserélhető a többi módosítása nélkül |
| **Troubleshooting** | A hibák rétegenként behatárolhatók |

### Analogy 1 – Sending a letter (Levélküldés)

Jeremy a TCP/IP-modell öt rétegét egy postai levél útjával szemlélteti:

```mermaid
flowchart LR
    A["Content – a levél tartalma"] --- L5["L5 Application"]
    B["Recipient – kinek szól a levél (név)"] --- L4["L4 Transport"]
    C["Address – a címzett postai címe"] --- L3["L3 Internet"]
    D["Local Delivery – a helyi postás kézbesít"] --- L2["L2 Local Network"]
    E["Infrastructure – utak, járművek"] --- L1["L1 Physical"]
```

| Levél | TCP/IP-réteg | Hálózati megfelelő |
|---|---|---|
| A levél tartalma | Application | Az alkalmazás adatai (pl. HTTP) |
| A címzett neve (a házon belül kinek szól) | Transport | **Portszám** – melyik alkalmazásnak szól |
| A postai cím | Internet | **IP-cím** – melyik eszköznek szól |
| Helyi kézbesítés | Local Network | **MAC-cím**, Ethernet – helyi továbbítás |
| Utak, járművek | Physical | Kábelek, jelek |

### Analogy 2 – Building a model (Modellépítés)

Egy bonyolult modell (pl. LEGO) kisebb, egymásra épülő részegységekből áll. Amíg a részek **csatlakozási felülete** változatlan, bármelyik részegység lecserélhető anélkül, hogy az egészet újra kellene tervezni. Ez a rétegek **modularitásának** lényege.

### Analogy 3 – Separation of layers (Rétegek szétválasztása)

A levélküldésnél a levél írójának nem kell tudnia, hogy a posta teherautóval vagy vonattal szállít. Ugyanígy a böngészőnek sem kell tudnia, hogy a gép kábelen vagy Wi-Fi-n csatlakozik. Részletesen: [10. fejezet](#10-separation-of-layers--a-rétegek-elkülönítése).

---

## 5. The TCP/IP Model – A TCP/IP-modell

### Definíció

A **TCP/IP-modell** (más néven **TCP/IP Suite** vagy **Internet Protocol Suite**) a modern hálózatok és az internet ténylegesen használt protokollcsaládja és modellje. Nevét két legfontosabb protokolljáról kapta: **TCP** (Transmission Control Protocol) és **IP** (Internet Protocol).

Jeremy az új tananyagban az **ötrétegű TCP/IP-modellt** használja, a 2. réteget **Local Network** néven:

```mermaid
flowchart TB
    L5["<b>L5 – Application</b><br/>HTTP, HTTPS, DNS, DHCP, SSH"]
    L4["<b>L4 – Transport</b><br/>TCP, UDP – portszámok"]
    L3["<b>L3 – Internet</b><br/>IPv4, IPv6, ICMP – IP-címek"]
    L2["<b>L2 – Local Network</b><br/>Ethernet, Wi-Fi – MAC-címek"]
    L1["<b>L1 – Physical</b><br/>Réz, optika, rádió – bitek"]
    L5 --> L4 --> L3 --> L2 --> L1
```

| Réteg | Név | Fő feladat | Kulcsszó |
|---|---|---|---|
| 5 | Application | Alkalmazások közötti kommunikáció | Protokollok (HTTP, DNS) |
| 4 | Transport | Alkalmazások / folyamatok közötti adatátvitel | **Port** |
| 3 | Internet | Hálózatok közötti továbbítás (end-to-end) | **IP-cím**, routing |
| 2 | Local Network | Továbbítás a helyi hálózaton (hop-to-hop) | **MAC-cím**, switching |
| 1 | Physical | Bitek továbbítása jelek formájában | Kábel, jel |

> **CCNA vizsgafókusz:** a vizsgán és a szakmában a rétegszámok (L1–L4) az OSI-modellből ismerősek. L1–L4 ugyanazt jelenti mindkét modellben, eltérés csak a felső rétegeknél van.

---

## 6. Layer 1–5 – A rétegek részletesen

### Layer 1 – Physical (Fizikai réteg)

A **bitek (0 és 1)** fizikai továbbítása az átviteli közegen.

| Közeg | Jel típusa | Példa szabvány |
|---|---|---|
| Copper (réz, UTP) | Elektromos jel | 1000BASE-T |
| Fiber (optika) | Fényimpulzus | 10GBASE-SR, 1000BASE-LX |
| Wireless | Rádióhullám | 802.11 PHY |

- **PDU:** Bits
- **Címzés:** nincs
- **Eszközök:** kábelek, csatlakozók, transceiverek, hub, repeater

> **Kapcsolódó korábbi tananyag:** Day 2 – Interfaces and Cables.

### Layer 2 – Local Network (Helyi hálózati réteg)

Az OSI-ban ennek megfelelője a **Data Link Layer**. Feladata a **helyi hálózaton belüli** továbbítás, egyik eszköztől a következőig (**hop-to-hop**).

- **PDU:** Frame (keret)
- **Címzés:** MAC Address (Ethernet esetén, 48 bites)
- **Eszközök:** Layer 2 switch, bridge, NIC
- **Hibafelismerés:** a keret végén lévő **FCS (Frame Check Sequence)** – a sérült keretet a fogadó **eldobja**, de nem javítja és nem küldi újra.

### Layer 3 – Internet (Internet réteg)

Az OSI-ban ennek megfelelője a **Network Layer**. Feladata a **különböző hálózatok közötti**, forrástól célig tartó (**end-to-end**) továbbítás.

- **PDU:** Packet (csomag)
- **Címzés:** IP Address (logikai cím)
- **Eszközök:** router, Layer 3 switch
- **Protokollok:** IPv4, IPv6, ICMP

Az IP **best-effort** szolgáltatás: nem garantálja a kézbesítést, a sorrendet és az újraküldést. Ezt szükség esetén a TCP biztosítja.

### Layer 4 – Transport (Szállítási réteg)

Feladata, hogy az adat a célgépen a **megfelelő alkalmazáshoz (folyamathoz)** jusson. Ehhez **portszámokat** használ.

| Tulajdonság | TCP | UDP |
|---|---|---|
| Kapcsolat | Connection-oriented | Connectionless |
| Megbízhatóság | Igen (nyugtázás, újraküldés) | Nem |
| Sorrendhelyesség | Igen | Nem |
| Overhead | Nagyobb | Kisebb |
| PDU | **Segment** | **Datagram** |
| Példa | SSH, HTTPS (HTTP/1.1, HTTP/2) | DNS lekérdezés, DHCP, VoIP, TFTP |

> **Kapcsolódó későbbi tananyag:** TCP & UDP (Day 30 körül).

### Layer 5 – Application (Alkalmazási réteg)

Az alkalmazások által használt **hálózati protokollok** rétege.

| Protokoll | Feladat |
|---|---|
| HTTP / HTTPS | Webes kommunikáció |
| DNS | Névfeloldás |
| DHCP | Automatikus IP-konfiguráció |
| SSH / Telnet | Távoli eszközkezelés |
| FTP / TFTP | Fájlátvitel |
| SNMP, Syslog, NTP | Hálózatüzemeltetés |

**Fontos különbség:** az **alkalmazás** (pl. Chrome, PuTTY) nem azonos az **alkalmazási réteg protokolljával** (HTTP, SSH). A Chrome egy program, amely a HTTP(S) protokollt használja.

---

## 7. Encapsulation & Decapsulation – Adatbeágyazás és kibontás

Ez a Day 3 legfontosabb témája, a későbbi switching és routing megértésének alapja.

### Definíció

- **Encapsulation (adatbeágyazás):** a küldő oldalon az adat **felülről lefelé** halad a rétegeken, és minden réteg hozzáadja a saját **fejlécét (Header)**. A Layer 2 ezen felül egy **zárómezőt (Trailer)** is hozzáad.
- **Decapsulation (kibontás):** a fogadó oldalon az adat **alulról felfelé** halad, és minden réteg feldolgozza, majd eltávolítja a saját fejlécét.

```mermaid
flowchart LR
    subgraph S["Küldő – Encapsulation ⬇"]
        direction TB
        A1["L5: Data"]
        A2["L4: TCP Header + Data = Segment"]
        A3["L3: IP Header + Segment = Packet"]
        A4["L2: Eth Header + Packet + FCS = Frame"]
        A5["L1: Bits"]
        A1 --> A2 --> A3 --> A4 --> A5
    end
    subgraph R["Fogadó – Decapsulation ⬆"]
        direction BT
        B5["L1: Bits"]
        B4["L2: Frame – Eth Header + FCS eltávolítva"]
        B3["L3: Packet – IP Header eltávolítva"]
        B2["L4: Segment – TCP Header eltávolítva"]
        B1["L5: Data"]
        B5 --> B4 --> B3 --> B2 --> B1
    end
    S ~~~ R
```

### Egy Ethernet-keret felépítése (TCP/IP-n keresztül)

```text
+-----------------+-----------+------------+------------------+-----+
| Ethernet Header | IP Header | TCP Header | Application Data | FCS |
+-----------------+-----------+------------+------------------+-----+
|<------------------------- Frame (L2) ---------------------------->|
                  |<-------------- Packet (L3) ------------>|
                              |<------- Segment (L4) ------>|
```

| Fogalom | Jelentés |
|---|---|
| **Header** | A réteg által az adat **elé** illesztett vezérlőinformáció |
| **Trailer** | Az adat **után** illesztett információ (Ethernetnél az FCS) |
| **Payload** | A PDU minden része a saját fejlécén és zárómezőjén kívül, vagyis a felsőbb réteg teljes PDU-ja |

**Példa:** az IP-csomag payloadja a teljes TCP-szegmens (TCP fejléc + adat). Az IP-réteg nem „néz bele” a payloadba, csak továbbítja.

---

## 8. Protocol Data Units (PDU) – Protokoll-adategységek

### Definíció

A **PDU (Protocol Data Unit)** az adott réteg által kezelt adategység: az adott réteg fejléce (és zárómezője) + a payload. A neve attól függ, melyik rétegről beszélünk.

| Réteg | PDU | Címzés / azonosító |
|---|---|---|
| L5 – Application | Data (message) | Protokollfüggő (pl. URL) |
| L4 – Transport | **Segment** (TCP) / **Datagram** (UDP) | Port |
| L3 – Internet | **Packet** | IP-cím |
| L2 – Local Network | **Frame** | MAC-cím |
| L1 – Physical | **Bits** | – |

> **CCNA vizsgafókusz:** a PDU-nevek gyakori vizsgakérdések. Megjegyzés: *„**S**ome **P**eople **F**ear **B**irthdays”* → **S**egment, **P**acket, **F**rame, **B**its (L4 → L1).

> **Network Engineer szempont:** a precíz szóhasználat a szakmában elvárás. Aki „switch továbbítja a csomagot” helyett „switch továbbítja a keretet” mond, az pontosan jelzi, hogy L2-ről beszél.

---

## 9. Adjacent-layer & Same-layer Interaction – Rétegek közötti kapcsolatok

### Adjacent-layer Interaction (szomszédos rétegek kapcsolata)

**Ugyanazon az eszközön** belül a szomszédos rétegek együttműködése (**vertikális**): a felső réteg igénybe veszi az alsó szolgáltatását.

Példa: a böngésző HTTP-adatot ad át a TCP-nek, a TCP szegmenst ad át az IP-nek.

### Same-layer Interaction (azonos rétegek kapcsolata)

**Különböző eszközök** azonos rétegei közötti **logikai** kommunikáció (**horizontális**). A küldő TCP-rétege által készített fejlécet a fogadó TCP-rétege értelmezi. Más néven **peer-to-peer (peer-layer) communication**.

```text
        Host A                                   Host B
 +------------------+                     +------------------+
 | L5 Application   | <- - same-layer - > | L5 Application   |
 +--------|---------+                     +--------^---------+
 | L4 Transport     | <- - same-layer - > | L4 Transport     |
 +--------|---------+                     +--------^---------+
 | L3 Internet      | <- - same-layer - > | L3 Internet      |
 +--------|---------+                     +--------^---------+
 | L2 Local Network | <- - same-layer - > | L2 Local Network |
 +--------|---------+                     +--------^---------+
 | L1 Physical      | === kábel / jel ==> | L1 Physical      |
 +------------------+                     +------------------+
     (adjacent-layer:                         (adjacent-layer:
      lefelé átadás)                           felfelé átadás)
```

A függőleges nyilak az **adjacent-layer**, a vízszintes szaggatott nyilak a **same-layer** kapcsolatot jelölik. A tényleges adat csak az L1-en halad át az eszközök között.

| Tulajdonság | Adjacent-layer | Same-layer |
|---|---|---|
| Irány | Vertikális | Horizontális (logikai) |
| Hol? | Egy eszközön belül | Két eszköz között |
| Példa | TCP → IP átadás | Host A TCP ↔ Host B TCP |

---

## 10. Separation of Layers – A rétegek elkülönítése

### Definíció

A **Separation of Layers** elve szerint minden réteg a saját feladatát végzi, és nem kell ismernie a többi réteg belső működését. Így egy réteg technológiája **cserélhető** anélkül, hogy a többit módosítani kellene.

### Gyakorlati példa – Ethernet vs. Wi-Fi

```mermaid
flowchart LR
    subgraph W["Vezetékes"]
        direction TB
        W5["HTTP"] --> W4["TCP"] --> W3["IP"] --> W2["Ethernet"] --> W1["UTP / Fiber"]
    end
    subgraph WL["Vezeték nélküli"]
        direction TB
        R5["HTTP"] --> R4["TCP"] --> R3["IP"] --> R2["Wi-Fi 802.11"] --> R1["Rádió"]
    end
    W ~~~ WL
```

L3–L5 ugyanaz marad, csak az L1–L2 technológia változik. A böngészőnek nem kell tudnia, milyen kapcsolaton megy ki az adat.

> **Network Engineer szempont:** ezért lehet egy hálózat gerincét 1G-ről 10G optikára cserélni úgy, hogy az alkalmazásokhoz senkinek nem kell hozzányúlnia.

---

## 11. The OSI Model – Az OSI-modell

### Definíció

Az **OSI (Open Systems Interconnection) Model** az **ISO** által kidolgozott, **hétrétegű referencia-modell**. Saját protokolljai nem terjedtek el, de **elméleti keretként** és **terminológiaként** ma is általánosan használt.

| # | Réteg | Magyar név | Feladat | Példa |
|---|---|---|---|---|
| 7 | **Application** | Alkalmazási | Hálózati szolgáltatás az alkalmazásoknak | HTTP, DNS, SSH |
| 6 | **Presentation** | Megjelenítési | Adatformátum, kódolás, titkosítás, tömörítés | TLS*, JPEG, ASCII |
| 5 | **Session** | Viszony | Munkamenetek felépítése, fenntartása, bontása | NetBIOS, RPC |
| 4 | **Transport** | Szállítási | Alkalmazások közötti adatátvitel | TCP, UDP |
| 3 | **Network** | Hálózati | Logikai címzés, routing | IPv4, IPv6 |
| 2 | **Data Link** | Adatkapcsolati | Helyi továbbítás, MAC-címzés | Ethernet, 802.11 |
| 1 | **Physical** | Fizikai | Bitek továbbítása | Kábelek, jelek |

\* A TLS besorolása vitatott (L5–L7 között), a CCNA-n nem kérdés.

### Megjegyzési segédek

| Irány | Mondat |
|---|---|
| Felülről (L7 → L1) | **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing |
| Alulról (L1 → L7) | **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way |

> **CCNA vizsgafókusz:** a rétegek **sorrendjét, számát és nevét** biztosan tudni kell, valamint azt, hogy melyik eszköz melyik rétegben működik (hub – L1, switch – L2, router – L3).

---

## 12. Other Versions – Modellváltozatok összehasonlítása

A TCP/IP-modellnek többféle változata létezik a szakirodalomban. A különbség főleg az alsó rétegek elnevezésében és összevonásában van.

```text
      OSI (7)              TCP/IP (5)             TCP/IP (4)
 +----------------+   +-------------------+   +-------------------+
 | 7 Application  |   |                   |   |                   |
 | 6 Presentation |   | 5 Application     |   | 4 Application     |
 | 5 Session      |   |                   |   |                   |
 +----------------+   +-------------------+   +-------------------+
 | 4 Transport    |   | 4 Transport       |   | 3 Transport       |
 +----------------+   +-------------------+   +-------------------+
 | 3 Network      |   | 3 Internet        |   | 2 Internet        |
 +----------------+   +-------------------+   +-------------------+
 | 2 Data Link    |   | 2 Local Network   |   |                   |
 +----------------+   +-------------------+   | 1 Link /          |
 | 1 Physical     |   | 1 Physical        |   |   Network Access  |
 +----------------+   +-------------------+   +-------------------+
```

| OSI | TCP/IP (5 réteg) | TCP/IP (4 réteg, RFC 1122) |
|---|---|---|
| Application | Application | Application |
| Presentation | Application | Application |
| Session | Application | Application |
| Transport | Transport | Transport |
| Network | Internet | Internet |
| Data Link | Local Network / Data Link | Link (Network Access) |
| Physical | Physical | Link (Network Access) |

> **CCNA vizsgafókusz:** a vizsga és a szakma a rétegeket **OSI-számozással** emlegeti. Ha azt hallod, „ez egy Layer 7 tűzfal”, az az OSI-modell 7. rétegére utal.

---

## 13. Network Engineer szempont – Rétegalapú hibakeresés

A rétegmodell legfontosabb gyakorlati haszna a **strukturált hibakeresés**: a problémát rétegenként szűkítjük le.

| Módszer | Működés | Mikor? |
|---|---|---|
| **Bottom-Up** | L1-től felfelé | Fizikai hiba gyanújánál, új bekötésnél |
| **Top-Down** | L7-től lefelé | Ha csak egy alkalmazás nem működik |
| **Divide and Conquer** | L3-on kezdünk (pl. `ping`), majd fel vagy le | Gyors, gyakorlatban a leggyakoribb |

### Gyakorlati példa – „Nem érem el a belső weboldalt”

```mermaid
flowchart TB
    Q1{"L1: Ég a link LED? Up a port?"} -- Nem --> F1["Kábel / port / transceiver"]
    Q1 -- Igen --> Q2{"L2: Jó VLAN-ban van? Látszik a MAC?"}
    Q2 -- Nem --> F2["VLAN / switchport konfig"]
    Q2 -- Igen --> Q3{"L3: Van IP? Pingelhető a gateway és a szerver?"}
    Q3 -- Nem --> F3["IP-cím / gateway / routing"]
    Q3 -- Igen --> Q4{"L4: Nyitva van a 443-as port?"}
    Q4 -- Nem --> F4["Tűzfal / ACL / szolgáltatás leállt"]
    Q4 -- Igen --> F5["L7: DNS, tanúsítvány, maga az alkalmazás"]
```

Hasznos ellenőrző parancsok rétegenként (Windows PC és Cisco IOS):

```text
! L1 / L2 – Cisco switch
show interfaces status
show mac address-table

! L3 – Windows PC
ipconfig /all
ping 192.168.1.1
tracert 10.0.0.10

! L4 – Windows PowerShell
Test-NetConnection intranet.ceg.local -Port 443

! L7 – névfeloldás
nslookup intranet.ceg.local
```

A Cisco parancsokat a későbbi napokon részletesen tanuljuk, itt csak a rétegekhez kötésük a lényeg.

### Wireshark – az encapsulation a gyakorlatban

A **Wireshark** csomagelemzőben egy elkapott keret rétegenként jelenik meg, pontosan az encapsulation sorrendjében:

| Wireshark sor | Réteg |
|---|---|
| Frame | L1 (a rögzített bitek összesítése) |
| Ethernet II | L2 – MAC-címek |
| Internet Protocol Version 4 | L3 – IP-címek |
| Transmission Control Protocol | L4 – portok |
| Hypertext Transfer Protocol | L7 – alkalmazás |

> **Gyakorlati felhasználás:** érdemes most telepíteni a Wiresharkot, és megnézni egy weboldal betöltését. Az Ethernet → IP → TCP → HTTP réteges szerkezet saját szemmel látva sokkal jobban rögzül.

---

## 14. Összefoglalás – CCNA vizsgafókusz

| OSI-réteg | TCP/IP (5) | PDU | Címzés | Eszköz / példa |
|---|---|---|---|---|
| L7 Application | Application | Data | – | HTTP, DNS, SSH |
| L6 Presentation | Application | Data | – | Titkosítás, kódolás |
| L5 Session | Application | Data | – | Munkamenet |
| L4 Transport | Transport | Segment / Datagram | **Port** | TCP, UDP |
| L3 Network | Internet | Packet | **IP-cím** | Router |
| L2 Data Link | Local Network | Frame | **MAC-cím** | Switch |
| L1 Physical | Physical | Bits | – | Kábel, hub |

| Fogalom | Jelentés |
|---|---|
| Protocol | A kommunikáció szabályrendszere |
| Standard | Szabványügyi szervezet által elfogadott előírás |
| IEEE / IETF / ISO | Ethernet és Wi-Fi / internetes protokollok (RFC) / OSI-modell |
| Encapsulation | Fejlécek hozzáadása, felülről lefelé |
| Decapsulation | Fejlécek eltávolítása, alulról felfelé |
| Payload | A PDU tartalma a saját fejlécén és zárómezőjén kívül |
| Adjacent-layer | Szomszédos rétegek, egy eszközön belül |
| Same-layer | Azonos rétegek, két eszköz között (logikai) |

### Legfontosabb megjegyzendő ismeretek

- A **TCP/IP** a ténylegesen használt protokollcsalád, az **OSI** a referencia-modell és terminológia.
- Az **IEEE** a LAN-technológiákat (Ethernet 802.3, Wi-Fi 802.11), az **IETF** az internetes protokollokat (RFC-k), az **ISO** az OSI-modellt szabványosította.
- Az OSI hét rétege: **Application, Presentation, Session, Transport, Network, Data Link, Physical** („All People Seem To Need Data Processing”).
- A PDU-k L4-től lefelé: **Segment / Datagram → Packet → Frame → Bits**.
- **L4 = port**, **L3 = IP-cím**, **L2 = MAC-cím**.
- Az **L2 hop-to-hop**, az **L3 end-to-end** továbbítást végez.
- Encapsulationnél minden réteg **fejlécet** ad hozzá, az L2 **trailert (FCS)** is.
- A Separation of Layers miatt az L1–L2 technológia (pl. Ethernet → Wi-Fi) cserélhető a felső rétegek módosítása nélkül.
- A szakmában és a vizsgán a „Layer X” kifejezés az **OSI-számozást** jelenti.

> **Kapcsolódó későbbi tananyag:** Day 4 – Intro to the CLI · Ethernet LAN Switching (Day 5–6) · IPv4 Addressing (Day 7–) · TCP & UDP.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik OSI-réteg felelős a **logikai címzésért és a routingért**?
- A) Layer 2 – Data Link
- B) Layer 3 – Network
- C) Layer 4 – Transport
- D) Layer 7 – Application

<details><summary>Megoldás</summary>

**B) Layer 3 – Network** – A **Network** réteg (L3) az IP-címzés és a routing helye.

</details>

**2.** Mi a PDU neve a **Transport** rétegben (TCP esetén)?
- A) Frame
- B) Packet
- C) Segment
- D) Bit

<details><summary>Megoldás</summary>

**C) Segment** – L4: **segment** (UDP-nél datagram), L3: packet, L2: frame, L1: bit.

</details>

**3.** Mit jelent az **encapsulation**?
- A) Az adatok titkosítása
- B) Fejlécek (és trailer) hozzáadása az adathoz, rétegről rétegre lefelé haladva
- C) Az adatok tömörítése
- D) A fejlécek eltávolítása

<details><summary>Megoldás</summary>

**B) Fejlécek (és trailer) hozzáadása az adathoz, rétegről rétegre lefelé haladva** – Küldéskor minden réteg hozzáteszi a saját fejlécét (**encapsulation**); fogadáskor eltávolítja (**de-encapsulation**).

</details>

**4.** Melyik az OSI-modell helyes sorrendje L7-től L1-ig?
- A) Application, Presentation, Session, Transport, Network, Data Link, Physical
- B) Application, Session, Presentation, Transport, Network, Data Link, Physical
- C) Application, Transport, Session, Presentation, Network, Physical, Data Link
- D) Application, Presentation, Transport, Session, Network, Data Link, Physical

<details><summary>Megoldás</summary>

**A) Application, Presentation, Session, Transport, Network, Data Link, Physical** – Mnemonik: **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

</details>

**5.** Melyik a **same-layer interaction**?
- A) Egy réteg szolgáltatást nyújt a felette lévőnek ugyanazon a gépen
- B) Két gépen ugyanaz a réteg a fejlécen keresztül „kommunikál” egymással
- C) A fizikai kábelen áramló bitek
- D) A router és a switch kapcsolata

<details><summary>Megoldás</summary>

**B) Két gépen ugyanaz a réteg a fejlécen keresztül „kommunikál” egymással** – **Same-layer:** ugyanaz a réteg két eszközön (pl. TCP–TCP). **Adjacent-layer:** szomszédos rétegek egy eszközön belül.

</details>

> 🧪 **Gyakorold:** [Day 3 Lab – OSI Model](lab/LAB.md)

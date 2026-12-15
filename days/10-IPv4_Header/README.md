# Day 10 – The IPv4 Header (Az IPv4-fejléc)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 10 |
| **Témakör** | Network Fundamentals – IPv4 / OSI Layer 3 |
| **Forrás** | [Day 10 – IPv4 Header](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az IPv4-fejléc mezőinek (méret, jelentés, tipikus értékek) ismerete, a fragmentáció és a TTL szerepének megértése, valamint egy IPv4-csomag fejlécének értelmezése Wiresharkban. |

> **Videó fejezetei:** OSI Model – PDUs review · IPv4 Header · Version · IHL · DSCP · ECN · Total Length · Identification · Flags · Fragment Offset · Time To Live · Protocol · Header Checksum · Source/Destination IP Address · Options · Wireshark Packet Capture · Things we covered

---

## Tartalom

1. [OSI Model – PDUs review – PDU-k ismétlés](#1-osi-model--pdus-review--pdu-k-ismétlés)
2. [IPv4 Header – Az IPv4-fejléc felépítése](#2-ipv4-header--az-ipv4-fejléc-felépítése)
3. [Version, IHL – Verzió és fejléchossz](#3-version-ihl--verzió-és-fejléchossz)
4. [DSCP, ECN – QoS mezők](#4-dscp-ecn--qos-mezők)
5. [Total Length – Teljes hossz](#5-total-length--teljes-hossz)
6. [Identification, Flags, Fragment Offset – Fragmentáció](#6-identification-flags-fragment-offset--fragmentáció)
7. [Time To Live – Élettartam](#7-time-to-live--élettartam)
8. [Protocol – Protokoll mező](#8-protocol--protokoll-mező)
9. [Header Checksum, Source/Destination, Options](#9-header-checksum-sourcedestination-options)
10. [Wireshark Packet Capture – Csomagelemzés](#10-wireshark-packet-capture--csomagelemzés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. OSI Model – PDUs review – PDU-k ismétlés

| Réteg | PDU (Protocol Data Unit) |
|---|---|
| L4 Transport | **Segment** (TCP) / Datagram (UDP) |
| L3 Network | **Packet** |
| L2 Data Link | **Frame** |
| L1 Physical | Bits |

```text
  ┌──────────────┬───────────────┬──────────────┬──────────────────┬─────────┐
  │ Ethernet hdr │  IPv4 header  │  L4 header   │      Data        │ Eth FCS │
  └──────────────┴───────────────┴──────────────┴──────────────────┴─────────┘
                 │◄──────────────── IPv4 packet ────────────────────►│
  │◄───────────────────────────── Ethernet frame ───────────────────────────►│
```

Az IPv4-fejléc a **Layer 3** fejléc: ezt használják a routerek a továbbításhoz. Day 5-ben az Ethernet-fejlécet néztük, most az IP-fejlécen a sor.

---

## 2. IPv4 Header – Az IPv4-fejléc felépítése

Minden sor **32 bit (4 bájt)** széles. Az alap fejléc **5 sor = 20 bájt**, opciókkal legfeljebb **60 bájt**.

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------+-------+-----------+---+-------------------------------+
|Version|  IHL  |   DSCP    |ECN|          Total Length         |
+-------+-------+-----------+---+-----+-------------------------+
|        Identification         |Flags|     Fragment Offset     |
+---------------+---------------+-----+-------------------------+
|  Time To Live |   Protocol    |        Header Checksum        |
+---------------+---------------+-------------------------------+
|                    Source IP Address                          |
+---------------------------------------------------------------+
|                  Destination IP Address                       |
+---------------------------------------------------------------+
|                    Options (0–320 bit)                        |
+---------------------------------------------------------------+
```

| Mező | Méret | Röviden |
|---|---|---|
| Version | 4 bit | IP-verzió (4) |
| IHL | 4 bit | Fejléc hossza 4 bájtos egységekben |
| DSCP | 6 bit | QoS-jelölés (prioritás) |
| ECN | 2 bit | Torlódásjelzés eldobás nélkül |
| Total Length | 16 bit | Teljes csomag (fejléc + adat) hossza bájtban |
| Identification | 16 bit | Fragmentek összetartozásának azonosítója |
| Flags | 3 bit | DF, MF bitek |
| Fragment Offset | 13 bit | A fragment helye az eredeti csomagban |
| Time To Live | 8 bit | Hurok elleni védelem (hop-számláló) |
| Protocol | 8 bit | Az encapsulált protokoll (pl. TCP = 6) |
| Header Checksum | 16 bit | A fejléc hibaellenőrzése |
| Source / Destination IP | 32 + 32 bit | Forrás- és célcím |
| Options | 0–320 bit | Ritkán használt opciók |

---

## 3. Version, IHL – Verzió és fejléchossz

### Version (4 bit)

Az IP verzióját jelzi: IPv4 esetén **`0100` = 4**, IPv6 esetén **`0110` = 6**.

### IHL – Internet Header Length (4 bit)

A **fejléc** (nem az egész csomag!) hosszát adja meg **4 bájtos egységekben** (32 bites szavakban).

| IHL érték | Fejléc hossza | Megjegyzés |
|---|---|---|
| **5** (`0101`) | 5 × 4 = **20 bájt** | Minimum (nincsenek Options) |
| **15** (`1111`) | 15 × 4 = **60 bájt** | Maximum |

> **CCNA vizsgafókusz:** az IPv4-fejléc **minimum 20, maximum 60 bájt**. Az IHL miatt tudja a fogadó, hol kezdődik az adat (payload).

---

## 4. DSCP, ECN – QoS mezők

| Mező | Méret | Szerep |
|---|---|---|
| **DSCP** – Differentiated Services Code Point | 6 bit | A csomag **prioritása** a **QoS** számára (pl. hangforgalom elsőbbséget kap). |
| **ECN** – Explicit Congestion Notification | 2 bit | **Torlódás jelzése** csomageldobás nélkül; mindkét végpontnak támogatnia kell. |

A két mező együtt egy bájt. Régen ennek a neve **ToS (Type of Service)** volt.

> **Kapcsolódó:** részletesen a QoS napokon (Day 46–47).

---

## 5. Total Length – Teljes hossz

- **16 bit**, a **teljes csomag** (fejléc + encapsulált L4 szegmens) hossza **bájtban**.
- Minimum **20 bájt** (csak fejléc, adat nélkül), maximum **65 535 bájt** (2¹⁶ − 1).

| Mező | Mit mér? | Egység |
|---|---|---|
| IHL | Csak a fejlécet | 4 bájt |
| Total Length | Fejléc + adat | 1 bájt |

---

## 6. Identification, Flags, Fragment Offset – Fragmentáció

### Mi a fragmentáció?

Ha egy csomag **nagyobb, mint a kimenő link MTU-ja** (Ethernetnél tipikusan **1500 bájt**), a router **darabokra (fragmentekre)** bonthatja. A darabokat csak a **célállomás** rakja össze újra.

```mermaid
flowchart LR
    P["Eredeti csomag<br/>4000 bájt<br/>ID = 1234"] --> R(("Router<br/>MTU 1500"))
    R --> F1["Fragment 1<br/>ID = 1234<br/>MF = 1, Offset = 0"]
    R --> F2["Fragment 2<br/>ID = 1234<br/>MF = 1, Offset = 185"]
    R --> F3["Fragment 3<br/>ID = 1234<br/>MF = 0, Offset = 370"]
```

### Identification (16 bit)

Az eredeti csomag azonosítója. Az ugyanabból a csomagból származó fragmentek **azonos ID-t** kapnak, így a cél tudja, melyek tartoznak össze.

### Flags (3 bit)

| Bit | Név | Jelentés |
|---|---|---|
| Bit 0 | Reserved | Mindig 0 |
| Bit 1 | **DF** – Don't Fragment | `1` = **tilos** fragmentálni. Ha túl nagy, a router eldobja (és ICMP üzenetet küld). |
| Bit 2 | **MF** – More Fragments | `1` = **még jön** fragment; `0` = ez az **utolsó** (vagy nem fragmentált csomag). |

### Fragment Offset (13 bit)

A fragment **helye** az eredeti csomagon belül, **8 bájtos egységekben**. Az első fragment offsetje 0. (A fenti példában 1480 bájt adat / 8 = 185.)

> **Gyakorlati felhasználás:** a fragmentáció rontja a teljesítményt, ezért a modern hálózatokban kerülik (Path MTU Discovery a DF bittel). A CCNA-n elég a mezők **szerepét** tudni.

---

## 7. Time To Live – Élettartam

### Definíció

A **TTL** (8 bit) megakadályozza, hogy egy csomag **végtelen ideig keringjen** egy routing hurokban.

- Minden router, amely továbbítja a csomagot, **1-gyel csökkenti** a TTL-t.
- Ha a TTL eléri a **0**-t, a router **eldobja** a csomagot, és **ICMP Time Exceeded** üzenetet küld a feladónak.
- A nevével ellentétben ma már **hop-számláló**, nem időmérő.

| Tipikus kezdőérték | Rendszer |
|---|---|
| **64** | Ajánlott alapérték, Linux, macOS |
| 128 | Windows |
| 255 | Cisco eszközök (sok esetben) |

> **Gyakorlati felhasználás:** a `traceroute` (Windowson `tracert`) a TTL-t használja ki: TTL = 1, 2, 3 … értékkel küld csomagokat, és a visszaérkező *Time Exceeded* üzenetekből rajzolja ki az útvonal routereit.

---

## 8. Protocol – Protokoll mező

A **Protocol** (8 bit) megmondja, milyen protokoll van **encapsulálva** a csomagban (mit kell továbbadni a felsőbb rétegnek). Az Ethernet **EtherType** mezőjéhez hasonló szerepe van, csak egy réteggel feljebb.

| Érték | Protokoll |
|---|---|
| **1** | **ICMP** (ping, traceroute) |
| **6** | **TCP** |
| **17** | **UDP** |
| **89** | **OSPF** |

> **CCNA vizsgafókusz:** a **1 = ICMP, 6 = TCP, 17 = UDP, 89 = OSPF** értékeket érdemes fejből tudni.

---

## 9. Header Checksum, Source/Destination, Options

| Mező | Méret | Részletek |
|---|---|---|
| **Header Checksum** | 16 bit | Csak a **fejléc** hibáit ellenőrzi (az adatot nem). A fogadó újraszámolja; ha nem egyezik, **eldobja** a csomagot. Mivel a TTL hopponként változik, minden router **újraszámolja**. |
| **Source IP Address** | 32 bit | A küldő IPv4-címe |
| **Destination IP Address** | 32 bit | A cél IPv4-címe |
| **Options** | 0–320 bit | Opcionális, ritkán használt (pl. record route). Ha van, az IHL 5-nél nagyobb. |

> **Megjegyzés:** az IP-címek az útvonal során **nem változnak** (kivéve NAT esetén, Day 44–45), a MAC-címek viszont minden hopnál igen. Ezt Day 12-ben (Life of a Packet) látjuk részletesen.

---

## 10. Wireshark Packet Capture – Csomagelemzés

Jeremy egy `ping` (ICMP Echo Request) csomagot vizsgál Wiresharkban. A kibontott IPv4-fejléc nagyjából így néz ki:

```text
Internet Protocol Version 4, Src: 192.168.1.10, Dst: 8.8.8.8
    0100 .... = Version: 4
    .... 0101 = Header Length: 20 bytes (5)
    Differentiated Services Field: 0x00 (DSCP: CS0, ECN: Not-ECT)
    Total Length: 60
    Identification: 0x1c46 (7238)
    Flags: 0x0
        0... .... = Reserved bit: Not set
        .0.. .... = Don't fragment: Not set
        ..0. .... = More fragments: Not set
    ...0 0000 0000 0000 = Fragment Offset: 0
    Time to Live: 128
    Protocol: ICMP (1)
    Header Checksum: 0x0000 [validation disabled]
    Source Address: 192.168.1.10
    Destination Address: 8.8.8.8
```

| Megfigyelés | Értelmezés |
|---|---|
| Header Length 20 bytes (5) | Nincsenek Options |
| Total Length 60 | 20 bájt IP-fejléc + 40 bájt ICMP |
| TTL 128 | Windows a küldő |
| Protocol: ICMP (1) | Ping-csomag |
| Flags: 0, Offset: 0 | Nem fragmentált csomag |

> **Gyakorlati felhasználás:** telepítsd a [Wiresharkot](https://www.wireshark.org/), indíts capture-t a hálókártyádon, pingelj meg egy címet, és szűrj rá: `icmp`. Nézd meg a fejléc mezőit, és vesd össze a fenti táblázattal.

> **Network Engineer szempont:** a Wireshark (és a routereken/switcheken futtatható capture-ök) a hibakeresés egyik legerősebb eszköze. Ha a fejléc mezőit ismered, gyorsan látod, ha pl. a TTL túl alacsony (hurok), vagy a DF bit miatt dobódnak el a nagy csomagok (MTU-probléma VPN-en).

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| L3 PDU | Packet |
| Fejléc mérete | **20–60 bájt** |
| Version | 4 bit, IPv4 = 4 |
| IHL | 4 bit, 4 bájtos egységek, min. 5, max. 15 |
| DSCP / ECN | 6 / 2 bit, QoS és torlódásjelzés |
| Total Length | 16 bit, fejléc + adat, max. 65 535 bájt |
| Identification | Fragmentek összetartozása |
| Flags | DF = ne fragmentálj, MF = jön még fragment |
| Fragment Offset | 13 bit, 8 bájtos egységek |
| TTL | Hoponként −1, 0-nál eldobás; ajánlott kezdőérték 64 |
| Protocol | 1 ICMP · 6 TCP · 17 UDP · 89 OSPF |
| Header Checksum | Csak a fejlécet ellenőrzi |
| Source / Destination | 32 + 32 bit |
| Options | 0–320 bit, ritka |

### Legfontosabb megjegyzendő ismeretek

- Az IPv4-fejléc alapmérete **20 bájt**, opciókkal max. **60 bájt**; az **IHL** ezt 4 bájtos egységekben adja meg.
- A **TTL** hurok elleni védelem: minden router csökkenti, 0-nál eldobja a csomagot.
- A **Protocol** mező mondja meg, mi van a csomagban: **1 ICMP, 6 TCP, 17 UDP, 89 OSPF**.
- Fragmentációhoz az **Identification, Flags (DF, MF) és Fragment Offset** mezők tartoznak.
- A **DSCP** a QoS alapja; az IP-címek az út során változatlanok, a MAC-címek hoponként cserélődnek.

> **Kapcsolódó későbbi tananyag:** Day 11 – Routing Fundamentals · Day 12 – Life of a Packet · Day 26–28 – OSPF (Protocol 89) · Day 30 – TCP & UDP · Day 31–33 – IPv6 · Day 46–47 – QoS (DSCP).

---

## Quiz – Ellenőrző kérdések

**1.** Mekkora az IPv4-fejléc minimális mérete?
- A) 8 bájt
- B) 20 bájt
- C) 40 bájt
- D) 60 bájt

<details><summary>Megoldás</summary>

**B) 20 bájt** – Minimum **20 bájt** (IHL = 5), maximum 60 bájt opciókkal.

</details>

**2.** Mire szolgál a **TTL** mező?
- A) A csomag prioritását jelzi
- B) Megakadályozza, hogy a csomag végtelenül keringjen; minden router csökkenti 1-gyel
- C) A fragmentációt jelzi
- D) A fejléc hosszát adja meg

<details><summary>Megoldás</summary>

**B) Megakadályozza, hogy a csomag végtelenül keringjen; minden router csökkenti 1-gyel** – Ha a TTL eléri a 0-t, a router eldobja a csomagot (és ICMP Time Exceeded-et küld).

</details>

**3.** Melyik **Protocol** mezőérték jelöli a TCP-t?
- A) 1
- B) 6
- C) 17
- D) 89

<details><summary>Megoldás</summary>

**B) 6** – 1 = ICMP, **6 = TCP**, 17 = UDP, 89 = OSPF.

</details>

**4.** Melyik mező(k) a fragmentációhoz kapcsolódnak?
- A) DSCP és ECN
- B) Identification, Flags, Fragment Offset
- C) TTL és Protocol
- D) Version és IHL

<details><summary>Megoldás</summary>

**B) Identification, Flags, Fragment Offset** – Az **Identification, Flags (DF, MF), Fragment Offset** mezők írják le a darabokat.

</details>

**5.** Melyik mező alapján történik a **QoS** jelölés az IPv4-fejlécben?
- A) TTL
- B) DSCP
- C) Total Length
- D) Header Checksum

<details><summary>Megoldás</summary>

**B) DSCP** – A **DSCP** (6 bit) a forgalom prioritását jelöli (Day 46–47).

</details>

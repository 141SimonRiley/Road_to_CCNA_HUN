# Day 5 – Ethernet LAN Switching, Part 1 (Ethernet LAN-kapcsolás, 1. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 5 |
| **Témakör** | Network Access / Network Fundamentals |
| **Forrás** | [Day 5 – Ethernet LAN Switching (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az Ethernet-keret felépítésének, a MAC-címek formátumának, a hexadecimális számrendszernek, valamint a switch MAC-tanulási, flooding- és forwarding-működésének megértése. |

> **Videó fejezetei:** OSI Physical & Data Link review · LANs · PDUs review · Ethernet Frame (Preamble & SFD, Destination & Source, Type/Length, FCS) · MAC Addresses · Decimal & Hexadecimal · Unicast frames · MAC Address Table · Unknown Unicast / Flooding · Known Unicast / Forwarding · Review

---

## Tartalom

1. [OSI Layer 1 & 2 review – Fizikai és adatkapcsolati réteg](#1-osi-layer-1--2-review--fizikai-és-adatkapcsolati-réteg)
2. [Local Area Networks (LAN) – Helyi hálózatok](#2-local-area-networks-lan--helyi-hálózatok)
3. [PDU review – Adategységek](#3-pdu-review--adategységek)
4. [Ethernet Frame – Az Ethernet-keret](#4-ethernet-frame--az-ethernet-keret)
5. [Preamble & SFD](#5-preamble--sfd)
6. [Destination & Source – Cél- és forrás-MAC](#6-destination--source--cél--és-forrás-mac)
7. [Type / Length](#7-type--length)
8. [FCS – Frame Check Sequence](#8-fcs--frame-check-sequence)
9. [MAC Addresses – MAC-címek](#9-mac-addresses--mac-címek)
10. [Decimal & Hexadecimal – Számrendszerek](#10-decimal--hexadecimal--számrendszerek)
11. [Unicast frames & MAC Address Table](#11-unicast-frames--mac-address-table)
12. [Unknown Unicast – Flooding](#12-unknown-unicast--flooding)
13. [Known Unicast – Forwarding](#13-known-unicast--forwarding)
14. [Network Engineer szempont – A MAC-tábla a gyakorlatban](#14-network-engineer-szempont--a-mac-tábla-a-gyakorlatban)
15. [Összefoglalás – CCNA vizsgafókusz](#15-összefoglalás--ccna-vizsgafókusz)
16. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. OSI Layer 1 & 2 review – Fizikai és adatkapcsolati réteg

| Réteg | Feladat |
|---|---|
| **Layer 1 – Physical** | A bitek fizikai átvitele: kábel, csatlakozó, feszültségszint, fény, rádió |
| **Layer 2 – Data Link** | **Hop-to-hop** (node-to-node) adatátvitel ugyanazon a helyi hálózaton belül; fizikai (MAC) címzés; hibaellenőrzés; a fizikai közeghez való hozzáférés szabályozása |

- A **switch** Layer 2 eszköz: MAC-címek alapján dönt.
- Az Ethernet L1-et és L2-t is szabványosít (lásd Day 2–3).

---

## 2. Local Area Networks (LAN) – Helyi hálózatok

### Definíció

A **LAN** egy viszonylag kis területű (iroda, épület, otthon) hálózat. CCNA-szemmel egy LAN-t **routerek határolnak**: a router másik oldalán már egy másik LAN (másik IP-hálózat) kezdődik.

```mermaid
flowchart LR
    subgraph LAN1["LAN 1"]
      PC1["PC1"] --- SW1["SW1"]
      PC2["PC2"] --- SW1
      SW1 --- SW2["SW2"]
      SW2 --- PC3["PC3"]
    end
    subgraph LAN2["LAN 2"]
      SW3["SW3"] --- PC4["PC4"]
    end
    SW2 --- R1["R1 (router)"] --- SW3
```

A fenti ábrán két LAN van: a switchek **nem** választják el a LAN-okat, a router igen.

> **CCNA vizsgafókusz:** több switch is lehet ugyanabban a LAN-ban. A LAN határa a router (Layer 3 eszköz).

---

## 3. PDU review – Adategységek

| OSI-réteg | PDU |
|---|---|
| L4 Transport | Segment (TCP) / Datagram (UDP) |
| L3 Network | **Packet** |
| L2 Data Link | **Frame** |
| L1 Physical | Bits |

A switch **frame**-eket továbbít.

---

## 4. Ethernet Frame – Az Ethernet-keret

Az Ethernet-keret a csomagot (L3 PDU) egy **fejléc (header)** és egy **zárómező (trailer)** közé fogja.

```text
┌──────────┬─────┬─────────────┬─────────────┬─────────────┬──────────────────┬───────┐
│ Preamble │ SFD │ Destination │   Source    │ Type/Length │     Payload      │  FCS  │
│  7 byte  │ 1 B │   6 byte    │   6 byte    │   2 byte    │  (Packet) 46–1500│ 4 byte│
└──────────┴─────┴─────────────┴─────────────┴─────────────┴──────────────────┴───────┘
 ◄──────────────────── Header (8 + 14 = 22 byte) ─────────────────────►            ◄Trailer►
```

| Mező | Méret | Feladat |
|---|---|---|
| Preamble | 7 byte | Órajel-szinkronizálás |
| SFD | 1 byte | A keret kezdetének jelzése |
| Destination | 6 byte | Cél MAC-cím |
| Source | 6 byte | Forrás MAC-cím |
| Type / Length | 2 byte | A payload protokollja (pl. IPv4) vagy hossza |
| Payload | 46–1500 byte | A beágyazott L3 csomag |
| FCS | 4 byte | Hibaellenőrzés (CRC) |

- **Header + trailer = 26 byte** (Preamble és SFD nélkül 18 byte).
- **Minimum keretméret: 64 byte** (Preamble/SFD nélkül) → a minimum payload **46 byte**. Ha kevesebb az adat, **padding** (0-k) tölti ki.
- **Maximum payload: 1500 byte** (ez az alapértelmezett **MTU**).

> **CCNA vizsgafókusz:** tudd a mezők sorrendjét és méretét, valamint hogy a minimum keret 64 byte, a minimum payload 46 byte.

---

## 5. Preamble & SFD

| Mező | Bitminta | Feladat |
|---|---|---|
| **Preamble** | `10101010` × 7 | Lehetővé teszi, hogy a fogadó eszköz szinkronizálja az órajelét |
| **SFD** (Start Frame Delimiter) | `10101011` | Jelzi, hogy a Preamble véget ért, innen indul a keret többi része |

A Preamble és az SFD-t általában **nem** számoljuk bele az Ethernet header méretébe, és a Wireshark sem mutatja.

---

## 6. Destination & Source – Cél- és forrás-MAC

- **Destination:** a fogadó eszköz MAC-címe (6 byte). Azért van **elöl**, hogy a switch minél hamarabb dönthessen.
- **Source:** a küldő eszköz MAC-címe (6 byte).

Mindkettő a **Layer 2 címzés** része. A MAC-címek csak a helyi hálózaton belül (hop-to-hop) számítanak, routeren átlépve a keret **újraépül** új MAC-címekkel.

---

## 7. Type / Length

A 2 byte-os mező kétféleképpen értelmezhető:

| Érték | Jelentés |
|---|---|
| **≤ 1500** | **Length**: a payload hossza byte-ban |
| **≥ 1536** | **Type** (EtherType): a beágyazott protokoll |

| EtherType | Protokoll |
|---|---|
| `0x0800` | **IPv4** |
| `0x86DD` | **IPv6** |
| `0x0806` | **ARP** (Day 6) |

> **CCNA vizsgafókusz:** IPv4 = `0x0800`, IPv6 = `0x86DD`. A gyakorlatban szinte mindig Type-ként használják.

---

## 8. FCS – Frame Check Sequence

- 4 byte (32 bit), a keret **végén** (trailer).
- Egy **CRC** (Cyclic Redundancy Check) algoritmussal számolják.
- A fogadó újraszámolja: ha nem egyezik, a keret **sérült**, és **eldobja**.

Az FCS **csak hibát jelez**, nem javítja és nem kéri újra a keretet. Az újraküldés (ha kell) a felsőbb réteg (pl. TCP) dolga.

> **Network Engineer szempont:** a `show interfaces` kimenetében növekvő **CRC / input errors** számláló jellemzően fizikai hibára utal (rossz kábel, duplex-eltérés, zavar).

---

## 9. MAC Addresses – MAC-címek

### Definíció

A **MAC-cím (Media Access Control address)** **6 byte (48 bit)** hosszú fizikai cím, amelyet a gyártó éget be az eszközbe (**BIA – Burned-In Address**).

- **Globálisan egyedi** (elvben).
- Leírása **12 hexadecimális** számjeggyel, többféle formátumban:

```text
E8:BA:70:11:28:74     (Windows: E8-BA-70-11-28-74)
e8ba.7011.2874        (Cisco formátum)
```

### Felépítése

```text
    E8:BA:70  :  11:28:74
   └───OUI───┘  └─ eszköz-specifikus rész ─┘
     3 byte          3 byte
```

| Rész | Jelentés |
|---|---|
| **OUI** (Organizationally Unique Identifier) | A gyártót azonosítja, az IEEE osztja ki |
| Eszközrész | A gyártó osztja ki, egyedi az adott OUI-n belül |

> **Network Engineer szempont:** a MAC-cím első felét (OUI) beírva egy online OUI-keresőbe megtudod, milyen gyártó eszköze csatlakozik egy porthoz. Ez ismeretlen eszközök azonosításánál hasznos.

---

## 10. Decimal & Hexadecimal – Számrendszerek

### Decimális (10-es alap)

Számjegyek: `0–9`. Helyiértékek: 1, 10, 100, 1000…

```text
  2 7 4 = 2×100 + 7×10 + 4×1
```

### Hexadecimális (16-os alap)

Számjegyek: `0–9` és `A–F` (A=10 … F=15). Helyiértékek: 1, 16, 256, 4096…

| Dec | Hex | Dec | Hex |
|---|---|---|---|
| 0 | 0 | 8 | 8 |
| 1 | 1 | 9 | 9 |
| 2 | 2 | 10 | **A** |
| 3 | 3 | 11 | **B** |
| 4 | 4 | 12 | **C** |
| 5 | 5 | 13 | **D** |
| 6 | 6 | 14 | **E** |
| 7 | 7 | 15 | **F** |

Átváltás hex → dec:

```text
  0x2D = 2×16 + 13×1 = 45
  0xFF = 15×16 + 15  = 255
  0x10 = 1×16 + 0    = 16
```

Jelölés: a hexadecimális számot gyakran `0x` előtaggal írjuk (pl. `0x0800`).

- **1 hex számjegy = 4 bit**, ezért a 48 bites MAC-cím **12 hex** számjegy.

> **CCNA vizsgafókusz:** tudj gyorsan hex ↔ dec váltani kis számokkal. Az IPv6-nál (később) ez még fontosabb lesz.

---

## 11. Unicast frames & MAC Address Table

### Unicast

A **unicast** keret **egyetlen** célállomásnak szól (a Destination egy konkrét eszköz MAC-címe).

### MAC Address Table

A switch egy **MAC-címtáblában** (MAC Address Table, más néven CAM table) tartja nyilván, melyik MAC-cím melyik porton érhető el.

**MAC Learning:** amikor keret érkezik, a switch a **forrás** MAC-címet és a **bejövő portot** beírja a táblába.

| MAC-cím | Interfész | Típus |
|---|---|---|
| `aaaa.aaaa.000a` | Gi0/1 | DYNAMIC |
| `aaaa.aaaa.000b` | Gi0/2 | DYNAMIC |

- **Dynamic MAC address:** automatikusan tanult bejegyzés.
- **Aging:** a dinamikus bejegyzés **5 perc** inaktivitás után törlődik (Cisco alapértelmezés).

> **CCNA vizsgafókusz:** a switch a **forrás** MAC alapján **tanul**, a **cél** MAC alapján **továbbít**.

---

## 12. Unknown Unicast – Flooding

Ha a cél MAC-cím **nincs** a MAC-táblában, ez **unknown unicast**. A switch ilyenkor **floodol**: a keretet **minden porton kiküldi, kivéve azt, ahol érkezett**.

```mermaid
sequenceDiagram
    participant PC1
    participant SW1
    participant PC2
    participant PC3
    PC1->>SW1: Frame (dst: PC2 MAC) – Gi0/1
    Note over SW1: Tanul: PC1 MAC → Gi0/1<br/>PC2 MAC ismeretlen → flood
    SW1->>PC2: Frame (Gi0/2)
    SW1->>PC3: Frame (Gi0/3)
    Note over PC3: Nem neki szól → eldobja
    Note over PC2: Neki szól → feldolgozza
```

A keretet csak az az eszköz dolgozza fel, akinek a MAC-címe egyezik a Destinationnel, a többi eldobja.

---

## 13. Known Unicast – Forwarding

Ha a cél MAC **benne van** a táblában, ez **known unicast**. A switch **csak a megfelelő porton** küldi ki (**forwarding**).

```mermaid
sequenceDiagram
    participant PC1
    participant SW1
    participant PC2
    PC2->>SW1: Válaszkeret (dst: PC1 MAC) – Gi0/2
    Note over SW1: Tanul: PC2 MAC → Gi0/2<br/>PC1 MAC ismert (Gi0/1) → forward
    SW1->>PC1: Frame csak Gi0/1-en
```

### Több switch esetén

Minden switch **önállóan** tanul. Egy távoli eszköz MAC-címét a switch az **uplink portjához** rendeli, mert onnan érkezett tőle keret.

```text
 PC1 ── Gi0/1 [SW1] Gi0/3 ════ Gi0/3 [SW2] Gi0/1 ── PC3

 SW1 MAC-táblája:              SW2 MAC-táblája:
 PC1 MAC → Gi0/1               PC1 MAC → Gi0/3   ← az uplinken jött
 PC3 MAC → Gi0/3               PC3 MAC → Gi0/1
```

### Összefoglaló folyamat

```mermaid
flowchart TB
    A["Keret érkezik egy porton"] --> B["Forrás MAC + bejövő port → MAC-tábla (Learning)"]
    B --> C{"Cél MAC benne van<br/>a táblában?"}
    C -- "Nem (unknown unicast)" --> D["Flooding: minden port, kivéve a bejövőt"]
    C -- "Igen (known unicast)" --> E["Forwarding: csak a megfelelő port"]
```

---

## 14. Network Engineer szempont – A MAC-tábla a gyakorlatban

```text
SW1# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0c2f.b011.9d00    DYNAMIC     Gi0/1
   1    0c2f.b06a.3900    DYNAMIC     Gi0/2
```

- „Melyik porton van ez a gép?” → keresd a MAC-címét a táblában, és kövesd switchről switchre.
- Ha egy MAC-cím **folyamatosan portot vált** (MAC flapping), az **hurok** (loop) vagy hibás konfiguráció jele (STP, Day 20).
- Sok unknown unicast flooding feleslegesen terheli a hálózatot.

A tábla részletes kezelését (törlés, szűrés) a Day 6 mutatja be.

---

## 15. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| LAN határa | Router |
| L2 PDU | Frame |
| Ethernet header | Preamble 7 + SFD 1 + Dst 6 + Src 6 + Type 2 byte |
| Ethernet trailer | FCS 4 byte (CRC) |
| Min. keret / payload | 64 byte / 46 byte (padding) |
| Max. payload (MTU) | 1500 byte |
| EtherType | IPv4 `0x0800`, IPv6 `0x86DD`, ARP `0x0806` |
| MAC-cím | 48 bit, 12 hex, OUI (3 B) + eszközrész (3 B) |
| BIA | Burned-In Address |
| Hex | 0–9, A–F; 1 hex = 4 bit |
| MAC learning | Forrás MAC + bejövő port |
| Unknown unicast | Flooding (a bejövő port kivételével) |
| Known unicast | Forwarding a megfelelő porton |
| Aging time | 5 perc |

### Legfontosabb megjegyzendő ismeretek

- Az Ethernet-keret: **Preamble – SFD – Destination – Source – Type/Length – Payload – FCS**.
- Az **FCS** csak felismeri a hibát, a sérült keretet a switch eldobja.
- A MAC-cím **48 bit**, az első 24 bit a gyártói **OUI**.
- A switch a **forrás** MAC-ből **tanul**, a **cél** MAC alapján **dönt**.
- **Ismeretlen cél → flooding, ismert cél → forwarding.**
- A dinamikus MAC-bejegyzések **5 perc** után elévülnek.

> **Kapcsolódó későbbi tananyag:** Day 6 – Ethernet LAN Switching (Part 2): ARP, broadcast, MAC-tábla kezelése · Day 16–17 – VLAN · Day 20 – STP.

---

## Quiz – Ellenőrző kérdések

**1.** Hány bit egy MAC-cím, és mit jelent az első fele?
- A) 32 bit, hálózati rész
- B) 48 bit, OUI (gyártóazonosító)
- C) 64 bit, interfészazonosító
- D) 48 bit, VLAN-azonosító

<details><summary>Megoldás</summary>

**B) 48 bit, OUI (gyártóazonosító)** – A MAC **48 bit** (12 hex karakter); az első 24 bit a gyártó **OUI**-ja.

</details>

**2.** Mi alapján **tanul** a switch MAC-címet?
- A) A cél MAC alapján
- B) A forrás MAC alapján
- C) Az IP-cím alapján
- D) A VLAN alapján

<details><summary>Megoldás</summary>

**B) A forrás MAC alapján** – A switch a beérkező frame **forrás** MAC-jét jegyzi fel a beérkezés portjával.

</details>

**3.** Mit tesz a switch egy **unknown unicast** frame-mel?
- A) Eldobja
- B) Visszaküldi
- C) Minden porton kiküldi, kivéve a beérkezőt (flooding)
- D) A routernek küldi

<details><summary>Megoldás</summary>

**C) Minden porton kiküldi, kivéve a beérkezőt (flooding)** – Ismeretlen cél → **flooding**; ismert cél → **forwarding** a megfelelő porton.

</details>

**4.** Melyik mező ellenőrzi a frame sérülését?
- A) Preamble
- B) Type
- C) FCS
- D) SFD

<details><summary>Megoldás</summary>

**C) FCS** – Az **FCS** (Frame Check Sequence, 4 bájt CRC) a trailerben van.

</details>

**5.** Mennyi ideig maradnak a dinamikus MAC-bejegyzések a táblában (Cisco alapértelmezés)?
- A) 30 mp
- B) 5 perc
- C) 1 óra
- D) Örökre

<details><summary>Megoldás</summary>

**B) 5 perc** – Az **aging time** alapból **300 mp (5 perc)**, inaktivitás után.

</details>

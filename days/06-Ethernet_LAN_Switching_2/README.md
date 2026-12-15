# Day 6 – Ethernet LAN Switching, Part 2 (Ethernet LAN-kapcsolás, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 6 |
| **Témakör** | Network Access / Network Fundamentals |
| **Forrás** | [Day 6 – Ethernet LAN Switching (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az ARP működésének (request, reply, ARP-tábla), a broadcast keretek, a ping és a Wireshark-elemzés, valamint a switch MAC-címtáblájának megtekintése és törlése. |

> **Videó fejezetei:** Ethernet Frame · ARP · ARP Request · ARP Reply · ARP Table · GNS3 · Ping · Wireshark packet capture · MAC Address Table · Clearing the MAC Address Table · Ethernet Frame review · Topics we covered

> 🧪 **Lab:** [Day 6 Lab – Ethernet LAN Switching](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Ethernet Frame – Ismétlés és kiegészítés](#1-ethernet-frame--ismétlés-és-kiegészítés)
2. [ARP – Address Resolution Protocol](#2-arp--address-resolution-protocol)
3. [ARP Request – ARP-kérés](#3-arp-request--arp-kérés)
4. [ARP Reply – ARP-válasz](#4-arp-reply--arp-válasz)
5. [ARP Table – ARP-tábla](#5-arp-table--arp-tábla)
6. [GNS3 – Hálózatszimulátor](#6-gns3--hálózatszimulátor)
7. [Ping – ICMP Echo](#7-ping--icmp-echo)
8. [Wireshark packet capture – Csomagelemzés](#8-wireshark-packet-capture--csomagelemzés)
9. [MAC Address Table – Megtekintés](#9-mac-address-table--megtekintés)
10. [Clearing the MAC Address Table – Törlés](#10-clearing-the-mac-address-table--törlés)
11. [Network Engineer szempont – ARP és MAC a hibakeresésben](#11-network-engineer-szempont--arp-és-mac-a-hibakeresésben)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Ethernet Frame – Ismétlés és kiegészítés

```text
┌──────────┬─────┬─────────┬─────────┬──────┬───────────────┬─────┐
│ Preamble │ SFD │ Dst MAC │ Src MAC │ Type │    Payload    │ FCS │
│    7     │  1  │    6    │    6    │  2   │   46 – 1500   │  4  │
└──────────┴─────┴─────────┴─────────┴──────┴───────────────┴─────┘
```

| Fogalom | Jelentés |
|---|---|
| Minimum keretméret | **64 byte** (Preamble/SFD nélkül) |
| Minimum payload | **46 byte** – a hiányt **padding** (nullák) pótolja |
| Maximum payload | 1500 byte |

### Címzéstípusok

| Típus | Cél | Cél MAC |
|---|---|---|
| **Unicast** | Egy eszköz | Konkrét MAC |
| **Broadcast** | A LAN összes eszköze | `FFFF.FFFF.FFFF` |
| **Multicast** | Egy csoport | `01:00:5E:…` (IPv4) |

A **broadcast domain** azon eszközök csoportja, amelyek megkapják egymás broadcastjait. Egy LAN = egy broadcast domain, a **router megállítja** a broadcastot.

> **CCNA vizsgafókusz:** a broadcast MAC-cím **`FFFF.FFFF.FFFF`** (minden bit 1). A switch a broadcastot mindig **floodolja**.

---

## 2. ARP – Address Resolution Protocol

### Definíció

Az **ARP** egy **ismert IP-címhez** keresi meg a hozzá tartozó **ismeretlen MAC-címet** a helyi hálózaton.

Miért kell? Az alkalmazás IP-címmel címez (L3), de a keretet az Ethernet MAC-címmel kell kiküldeni (L2).

```mermaid
flowchart LR
    IP["Ismert:<br/>cél IP-cím"] -- ARP --> MAC["Kérdés:<br/>cél MAC-cím?"]
```

- Az ARP **két üzenetből** áll: **ARP Request** és **ARP Reply**.
- EtherType: **`0x0806`**.

> **Megjegyzés:** ha a cél **másik hálózatban** van, a gép nem a célt, hanem a **default gateway** MAC-címét kérdezi le ARP-pal (részletesen: Routing, Day 11).

---

## 3. ARP Request – ARP-kérés

- **Broadcast**: cél MAC = `FFFF.FFFF.FFFF`, így minden eszköz megkapja a LAN-ban.
- Tartalma: „**Ki a 192.168.1.3? Mondd meg a 192.168.1.1-nek (MAC: aaaa.aaaa.000a)!**”

```text
ARP Request (PC1 → mindenki)
  Ethernet: Src = PC1 MAC          Dst = FFFF.FFFF.FFFF
  ARP:      Sender IP  = 192.168.1.1   Sender MAC = PC1 MAC
            Target IP  = 192.168.1.3   Target MAC = 0000.0000.0000 (ismeretlen)
```

A switch a broadcastot **minden porton kiküldi** (a bejövőt kivéve), és közben megtanulja PC1 MAC-címét.

---

## 4. ARP Reply – ARP-válasz

- **Unicast**: csak a kérdezőnek megy vissza.
- Csak az az eszköz válaszol, akinek az IP-címe egyezik a Target IP-vel. A többiek eldobják a kérést.

```text
ARP Reply (PC3 → PC1)
  Ethernet: Src = PC3 MAC          Dst = PC1 MAC
  ARP:      Sender IP  = 192.168.1.3   Sender MAC = PC3 MAC
            Target IP  = 192.168.1.1   Target MAC = PC1 MAC
```

```mermaid
sequenceDiagram
    participant PC1 as PC1 (192.168.1.1)
    participant SW as SW1
    participant PC2 as PC2 (192.168.1.2)
    participant PC3 as PC3 (192.168.1.3)
    PC1->>SW: ARP Request (broadcast) – Ki a 192.168.1.3?
    SW->>PC2: flood
    SW->>PC3: flood
    Note over PC2: Nem az én IP-m → eldob
    PC3->>SW: ARP Reply (unicast) – Én vagyok, MAC: PC3
    SW->>PC1: forward (PC1 MAC már a táblában)
    Note over PC1: ARP-táblába: 192.168.1.3 → PC3 MAC
```

> **CCNA vizsgafókusz:** **ARP Request = broadcast, ARP Reply = unicast.**

---

## 5. ARP Table – ARP-tábla

A gép az eredményt az **ARP-táblában (ARP cache)** tárolja, így nem kell minden keret előtt újra kérdeznie.

Windows / macOS / Linux:

```text
C:\> arp -a

Interface: 192.168.1.1 --- 0x3
  Internet Address      Physical Address      Type
  192.168.1.3           0c-2f-b0-6a-39-00     dynamic
  192.168.1.255         ff-ff-ff-ff-ff-ff     static
```

| Típus | Jelentés |
|---|---|
| **dynamic** | ARP-pal tanult bejegyzés, idővel elévül |
| **static** | Kézzel vagy a rendszer által rögzített (pl. broadcast cím) |

Cisco eszközön:

```text
R1# show arp
R1# show ip arp
```

---

## 6. GNS3 – Hálózatszimulátor

A **GNS3** ingyenes hálózatemulátor, amelyben **valódi Cisco IOS image-eket** lehet futtatni virtuális gépeken. Jeremy ebben mutatja be a forgalmat.

| Eszköz | Jellemző |
|---|---|
| **Cisco Packet Tracer** | Szimulátor, egyszerű, a CCNA-hoz bőven elég, ingyenes (NetAcad) |
| **GNS3** | Emulátor, valódi IOS image kell, több erőforrást igényel, Wireshark-integráció |
| **Cisco CML** | A Cisco hivatalos (fizetős) labkörnyezete |
| **EVE-NG** | Hasonló a GNS3-hoz, böngészős felület |

> **Gyakorlati felhasználás:** a CCNA-hoz a **Packet Tracer** elég, de ha Wiresharkkal valódi forgalmat akarsz látni, érdemes a GNS3-at vagy a CML-t is kipróbálni.

---

## 7. Ping – ICMP Echo

A **ping** a hálózati elérhetőség (reachability) tesztelésére szolgál. **ICMP** üzeneteket használ:

| Üzenet | Irány |
|---|---|
| **ICMP Echo Request** | Küldő → cél |
| **ICMP Echo Reply** | Cél → küldő |

```text
PC1> ping 192.168.1.3
```

Cisco IOS-en alapértelmezetten **5** csomagot küld:

```text
R1# ping 192.168.1.3
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.1.3, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 1/2/4 ms
```

| Jel | Jelentés |
|---|---|
| `!` | Sikeres válasz |
| `.` | Időtúllépés (nincs válasz) |

> **CCNA vizsgafókusz:** az első ping gyakran **elveszik** (`.!!!!`), mert a küldőnek előbb **ARP**-pal ki kell derítenie a cél MAC-címét. Ez normális.

---

## 8. Wireshark packet capture – Csomagelemzés

A **Wireshark** ingyenes csomagelemző: elkapja és rétegenként megmutatja a forgalmat.

Egy ping közben ezt látjuk:

```text
No.  Source          Destination      Protocol  Info
1    PC1 MAC         Broadcast        ARP       Who has 192.168.1.3? Tell 192.168.1.1
2    PC3 MAC         PC1 MAC          ARP       192.168.1.3 is at 0c:2f:b0:6a:39:00
3    192.168.1.1     192.168.1.3      ICMP      Echo (ping) request
4    192.168.1.3     192.168.1.1      ICMP      Echo (ping) reply
```

Egy ICMP-keret rétegei:

```text
Frame 3: 98 bytes on wire
▸ Ethernet II, Src: PC1 MAC, Dst: PC3 MAC       ← L2, Type: IPv4 (0x0800)
▸ Internet Protocol Version 4, Src: 192.168.1.1, Dst: 192.168.1.3   ← L3
▸ Internet Control Message Protocol (Echo request)                   ← ICMP
```

> **Megfigyelés:** a Wireshark **nem mutatja** a Preamble/SFD és általában az FCS mezőt sem, mert a hálózati kártya ezeket már kezeli.

Hasznos szűrők:

```text
arp
icmp
eth.addr == 0c:2f:b0:6a:39:00
```

---

## 9. MAC Address Table – Megtekintés

```text
SW1# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    0c2f.b011.9d00    DYNAMIC     Gi0/0
   1    0c2f.b06a.3900    DYNAMIC     Gi0/1
   1    0c2f.b0e1.ab00    DYNAMIC     Gi0/2
Total Mac Addresses for this criterion: 3
```

| Oszlop | Jelentés |
|---|---|
| Vlan | Melyik VLAN-ban van (Day 16) |
| Mac Address | Tanult MAC-cím (Cisco formátum) |
| Type | DYNAMIC (tanult) / STATIC (kézzel beállított) |
| Ports | Melyik porton érhető el |

Szűrés:

```text
SW1# show mac address-table dynamic
SW1# show mac address-table address 0c2f.b06a.3900
SW1# show mac address-table interface gigabitEthernet0/1
SW1# show mac address-table aging-time
```

---

## 10. Clearing the MAC Address Table – Törlés

A dinamikus bejegyzések **5 perc** inaktivitás után maguktól törlődnek (aging), de kézzel is törölhetők:

```text
SW1# clear mac address-table dynamic
SW1# clear mac address-table dynamic address 0c2f.b06a.3900
SW1# clear mac address-table dynamic interface gigabitEthernet0/1
```

> **Network Engineer szempont:** a törlés hasznos, ha egy eszközt áthelyeztek másik portra, és nem akarsz 5 percet várni. A switch a következő bejövő keretből azonnal újratanulja a címet.

---

## 11. Network Engineer szempont – ARP és MAC a hibakeresésben

| Tünet | Mit nézz meg? |
|---|---|
| Nincs ping ugyanabban a LAN-ban | `arp -a` a gépen: van-e bejegyzés a célra? |
| ARP-bejegyzés van, ping mégsem megy | Tűzfal a célgépen (pl. Windows blokkolja az ICMP-t) |
| Nem tudod, melyik porton van egy gép | `show mac address-table address <MAC>` |
| Két gép „harcol” egy IP-ért | IP-ütközés: ugyanarra az IP-re két különböző MAC jön ARP-válaszként |

Hibakeresési lánc „PC-t keresek” esetre:

```mermaid
flowchart LR
    A["IP-cím ismert"] --> B["Router / L3 switch:<br/>show ip arp → MAC"]
    B --> C["Switch:<br/>show mac address-table address MAC"]
    C --> D{"Port egy másik<br/>switch felé mutat?"}
    D -- Igen --> C
    D -- Nem --> E["Megvan a végponti port"]
```

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Broadcast MAC | `FFFF.FFFF.FFFF` |
| Broadcast domain | Egy LAN, a router határolja |
| ARP | IP-címből MAC-címet keres |
| ARP EtherType | `0x0806` |
| ARP Request | Broadcast |
| ARP Reply | Unicast |
| ARP-tábla (PC) | `arp -a` |
| ARP-tábla (Cisco) | `show arp` / `show ip arp` |
| Ping | ICMP Echo Request / Echo Reply |
| IOS ping | 5 csomag, `!` = siker, `.` = timeout |
| Min. payload | 46 byte, padding tölti ki |
| MAC-tábla | `show mac address-table` |
| MAC-tábla törlése | `clear mac address-table dynamic` |

### Legfontosabb megjegyzendő ismeretek

- Az **ARP** az ismert **IP** címhez megkeresi a **MAC**-címet.
- **ARP Request = broadcast (`FFFF.FFFF.FFFF`), ARP Reply = unicast.**
- Az első ping gyakran elveszik az ARP-folyamat miatt (`.!!!!`).
- A switch a broadcastot **mindig floodolja**, a router **nem** továbbítja.
- A Wireshark rétegenként mutatja a keretet: Ethernet II → IPv4 → ICMP.
- A MAC-tábla megtekintése: `show mac address-table`, törlése: `clear mac address-table dynamic`.

> **Kapcsolódó későbbi tananyag:** Day 7–8 – IPv4 Addressing · Day 11 – Routing Fundamentals (default gateway, ARP más hálózat felé) · Day 16 – VLAN (VLAN = broadcast domain).

---

## Quiz – Ellenőrző kérdések

**1.** Mi az ARP Request cél MAC-címe?
- A) A célgép MAC-je
- B) ffff.ffff.ffff (broadcast)
- C) 0000.0000.0000
- D) A default gateway MAC-je

<details><summary>Megoldás</summary>

**B) ffff.ffff.ffff (broadcast)** – Az ARP Request **broadcast**, mert még nem ismerjük a cél MAC-et.

</details>

**2.** Milyen típusú frame az ARP Reply?
- A) Broadcast
- B) Multicast
- C) Unicast
- D) Anycast

<details><summary>Megoldás</summary>

**C) Unicast** – Az ARP Reply **unicast**, közvetlenül a kérdezőnek megy.

</details>

**3.** Melyik parancs mutatja egy Windows PC ARP-tábláját?
- A) `show arp`
- B) `arp -a`
- C) `ipconfig /all`
- D) `show mac address-table`

<details><summary>Megoldás</summary>

**B) `arp -a`** – Windowson **`arp -a`**; Cisco eszközön `show arp`.

</details>

**4.** Melyik ICMP-üzeneteket használja a ping?
- A) Echo Request és Echo Reply
- B) Destination Unreachable
- C) Time Exceeded
- D) Redirect

<details><summary>Megoldás</summary>

**A) Echo Request és Echo Reply** – A ping **Echo Request**-et küld és **Echo Reply**-t vár.

</details>

**5.** Melyik parancs törli a switch összes **dinamikus** MAC-bejegyzését?
- A) `clear arp`
- B) `clear mac address-table dynamic`
- C) `no mac address-table`
- D) `delete mac`

<details><summary>Megoldás</summary>

**B) `clear mac address-table dynamic`** – `clear mac address-table dynamic` (opcionálisan `address` vagy `interface` szűréssel).

</details>

> 🧪 **Gyakorold:** [Day 6 Lab – Ethernet LAN Switching](lab/LAB.md)

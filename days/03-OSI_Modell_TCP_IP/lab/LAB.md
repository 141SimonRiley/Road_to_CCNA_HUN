# Day 3 Lab – OSI Model (Az OSI-modell a gyakorlatban)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 3 – OSI Model & TCP/IP Suite](../README.md) |
| **Lab fájl** | [`Day03_Lab_OSI_Model.pkt`](Day03_Lab_OSI_Model.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 20–30 perc |
| **Cél** | A Packet Tracer **Simulation módjának** megismerése, és a hálózaton átmenő üzenetek rétegenkénti (OSI) elemzése, köztük egy valódi Layer 7 (DHCP) forgalomé. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day03_Lab_OSI_Model.pkt`. Itt a hálózat már készen áll és működik, neked csak megfigyelned kell.
3. **Oldd meg a feladatot önállóan.** Ha még sosem használtál Simulation módot, előbb nézd meg Jeremy Day 3 lab-videóját.
4. A válaszaidat írd le magadnak, és csak utána nyisd le a megoldást.

### Simulation mód röviden

| Elem | Hol / mire? |
|---|---|
| **Realtime / Simulation** váltó | Jobb alsó sarok (óra, illetve stopper ikon) |
| **Event List** | Simulation módban jobb oldalt: minden üzenet (PDU) egy sor |
| **Play / Capture-Forward** | Lejátssza, vagy lépésenként mutatja a forgalmat |
| **Edit Filters** | Melyik protokollokat mutassa (pl. csak DHCP) |
| **Boríték ikon** a munkaterületen vagy az Event List egy sorára kattintás | Megnyílik a **PDU Information** ablak: **OSI Model** fül (In / Out rétegek) és **Inbound/Outbound PDU Details** fül (a fejlécek mezői) |

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>DHCP-kliens"] -- "F0 – F0/1" --- SW2["SW2"]
    SW2 -- "G0/1 – G0/1" --- SW1["SW1"]
    SRV1["SRV1<br/>192.168.1.100<br/>DHCP + HTTP szerver"] -- "F0 – F0/1" --- SW1
    SW1 -- "G0/2 – G0/0" --- R1["R1<br/>G0/0: 192.168.1.1<br/>G0/1: 10.0.0.1"]
    R1 -- "G0/1 – G0/0<br/>10.0.0.0/24" --- R2["R2<br/>G0/0: 10.0.0.2"]
```

| Eszköz | Beállítás |
|---|---|
| LAN | 192.168.1.0/24, gateway: R1 (192.168.1.1) |
| SRV1 | 192.168.1.100, DHCP-szerver (pool: .10 – .98), webszerver |
| PC1 | DHCP-ről kap címet |
| R1 – R2 | 10.0.0.0/24, a routerek OSPF-fel cserélnek útvonalat (Day 26-ban tanulod) |

---

## Feladat

1. Kapcsolj **Simulation módba**, és figyeld meg, milyen forgalom megy a hálózaton magától (beavatkozás nélkül).
   **Kérdés:** melyik protokollokat látod, és az OSI-modell **melyik rétegeit** használják?
2. **Engedd el, majd kérd újra PC1 IP-címét** (release / renew), hogy Layer 7 forgalom keletkezzen. Elemezd ezt a forgalmat Simulation módban.
   **Kérdés:** milyen üzenetek mennek, ki küldi őket, és milyen rétegeket látsz bennük?
3. *(Ráadás)* PC1 böngészőjéből nyisd meg a `http://192.168.1.100` oldalt, és nézd meg a HTTP-forgalmat is.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. A „háttérforgalom”

Simulation módban, beavatkozás nélkül is jönnek üzenetek. Ezek a hálózati eszközök saját vezérlőprotokolljai:

| Protokoll | Ki küldi? | Legfelső használt OSI-réteg | Mire való? (később tanulod) |
|---|---|---|---|
| **STP** (BPDU) | Switchek | **L2** | Hurokmentesség (Day 20) |
| **CDP** | Cisco eszközök | **L2** | Szomszédok felfedezése (Day 36) |
| **DTP** | Switchek | **L2** | Trunk-egyeztetés (Day 19) |
| **OSPF** (Hello) | R1 ↔ R2 | **L3** | Dinamikus routing (Day 26) |

Az **OSI Model** fülön látszik, hogy ezek **nem** mennek fel a 7. rétegig: az STP/CDP/DTP csak L1–L2, az OSPF L1–L3 rétegeket használ (közvetlenül IP-be van ágyazva, nincs TCP/UDP).

> **Tipp:** az *Edit Filters* gombbal kikapcsolhatod a felesleges protokollokat, hogy csak az látszódjon, ami érdekel.

### 2. DHCP release / renew

PC1-en: *Desktop → Command Prompt*:

```text
C:\> ipconfig /release
C:\> ipconfig /renew
```

(Vagy: *Desktop → IP Configuration* → kapcsold át **Static**-ra, majd vissza **DHCP**-re.)

A keletkező üzenetek:

```mermaid
sequenceDiagram
    participant PC1
    participant SRV1 as SRV1 (DHCP)
    PC1->>SRV1: DHCP Release
    PC1->>SRV1: DHCP Discover (broadcast)
    SRV1->>PC1: DHCP Offer
    PC1->>SRV1: DHCP Request (broadcast)
    SRV1->>PC1: DHCP ACK
```

Egy DHCP-üzenet rétegei a PDU Information ablakban:

| OSI-réteg | Mit látsz? |
|---|---|
| L7 | DHCP (az üzenet tartalma, pl. a felajánlott IP) |
| L4 | **UDP**, kliens port **68**, szerver port **67** |
| L3 | IP: forrás / cél (a Discovernél 0.0.0.0 → 255.255.255.255) |
| L2 | Ethernet II: forrás / cél MAC (a Discovernél cél: `FFFF.FFFF.FFFF`) |
| L1 | A fizikai port, amin ki-/bemegy |

Figyeld meg: a switchek (SW1, SW2) az üzenetet csak **L1–L2-ig** dolgozzák fel, a 7. rétegig csak a két végpont (PC1 és SRV1) „lát fel”. Ez a **same-layer interaction** a gyakorlatban.

A DHCP részletes működését a Day 39 tanítja, most elég, hogy lásd a rétegeket.

### 3. HTTP (ráadás)

A webböngészős kérés előtt PC1 **ARP**-pal megkeresi SRV1 MAC-címét (L2), majd **TCP háromutas kézfogás** (L4: SYN, SYN-ACK, ACK) jön, és csak utána a **HTTP** (L7) kérés és válasz.

</details>

---

## Ellenőrzés

- Simulation módban legalább **4 különböző** háttérprotokollt azonosítottál, a hozzájuk tartozó réteggel.
- PC1 a renew után **újra kapott IP-címet** a 192.168.1.10 – .98 tartományból (`ipconfig` mutatja).
- Egy DHCP-üzenetnél végignézted az **OSI Model** fülön a rétegeket L1-től L7-ig.

---

## Mit tanultam?

- A Simulation mód lépésenként mutatja az üzeneteket, és **rétegenként** kibontja őket.
- A hálózati eszközök akkor is forgalmaznak, ha a felhasználó semmit sem csinál (STP, CDP, OSPF…).
- A switch jellemzően **L2**-ig, a router **L3**-ig dolgozza fel a forgalmat, az alkalmazási rétegig csak a végpontok jutnak el.
- A DHCP egy **UDP**-alapú (67/68) **L7** protokoll.

> **Saját jegyzet:** ide írd, melyik protokoll volt számodra új.

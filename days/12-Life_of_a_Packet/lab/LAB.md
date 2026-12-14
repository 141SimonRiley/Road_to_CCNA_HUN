# Day 12 Lab – Life of a Packet (Egy csomag útja – MAC-címek nyomon követése)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 12 – The Life of a Packet](../README.md) · [Day 11 – Routing Fundamentals](../../11-Routing_Fundamentals/README.md) |
| **Lab fájl** | [`Day12_Lab_Life_of_a_Packet.pkt`](Day12_Lab_Life_of_a_Packet.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 30–40 perc |
| **Cél** | Három ping útján minden szakaszon meghatározni a frame forrás- és cél-MAC-címét, majd Packet Tracer **Simulation módban** ellenőrizni. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day12_Lab_Life_of_a_Packet.pkt`. A hálózat **már konfigurálva van** (IP-címek, statikus útvonalak).
3. **MAC-címek kiderítése:** routeren `show interfaces g0/0` (sor: `address is …`), PC-n *Command Prompt* → `ipconfig /all`.
4. **Ellenőrzés:** előbb pingelj egyszer *Realtime* módban (hogy lefusson az ARP és a MAC-tanulás), utána válts **Simulation** módra (jobb alsó sarok), pingelj újra, és kattints a PDU-kra: az *Inbound/Outbound PDU Details* fülön látod az Ethernet-fejlécet.
5. **Előbb írd le a válaszaidat**, csak utána nyisd le a megoldást.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 .1"] -- "F0/1" --- SW1["SW1"]
    PC2["PC2 .2"] -- "F0/2" --- SW1
    PC3["PC3 .3"] -- "F0/3" --- SW1
    SW1 -- "G0/1 ↔ G0/0 .254" --- R1(("R1"))
    R1 -- "G0/1 .1 ↔ G0/0 .2<br/>192.168.12.0/24" --- R2(("R2"))
    R2 -- "G0/1 .2 ↔ G0/0 .3<br/>192.168.13.0/24" --- R3(("R3"))
    R3 -- "G0/1 .254 ↔ G0/1" --- SW2["SW2"]
    SW2 -- "F0/1" --- PC4["PC4 .1"]
    SW2 -- "F0/2" --- PC5["PC5 .2"]
    SW2 -- "F0/3" --- PC6["PC6 .3"]
```

| Hálózat | Eszközök |
|---|---|
| 192.168.1.0/24 | PC1–PC3 (.1–.3), R1 G0/0 (.254) |
| 192.168.12.0/24 | R1 G0/1 (.1), R2 G0/0 (.2) |
| 192.168.13.0/24 | R2 G0/1 (.2), R3 G0/0 (.3) |
| 192.168.3.0/24 | PC4–PC6 (.1–.3), R3 G0/1 (.254) |

---

## Feladat

A MAC-címet **eszköz + interfész** formában add meg (pl. „R1 G0/0 MAC-je”).

**1. PC1 pingeli PC4-et.** Add meg a forrás/cél MAC-címet az alábbi szakaszokon:

| | Szakasz |
|---|---|
| A | PC1 → SW1 |
| B | SW1 → R1 |
| C | R1 → R2 |
| D | R2 → R3 |
| E | R3 → SW2 |
| F | SW2 → PC4 |

**2. PC1 pingeli PC3-at.** A: PC1 → SW1, B: SW1 → PC3.

**3. PC4 pingeli PC1-et.** Add meg a forrás/cél MAC-címeket minden szakaszon PC1 felé.

> **Gondold végig előre:** melyik pingnél kell egyáltalán routerhez fordulni? Változik-e a MAC-cím, amikor a frame „csak” egy switchen megy át?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### MAC-címek a lab fájlban

Jeremy „beszédes” MAC-címeket állított be, hogy könnyű legyen követni:

| Eszköz / interfész | MAC-cím |
|---|---|
| PC1 | 00D0.BA**11.1111** |
| PC2 | 000A.41**22.2222** |
| PC3 | 0010.11**33.3333** |
| R1 G0/0 | 0000.01**AA.AAAA** |
| R1 G0/1 | 0000.01**BB.BBBB** |
| R2 G0/0 | 0000.01**CC.CCCC** |
| R2 G0/1 | 0000.01**DD.DDDD** |
| R3 G0/0 | 0000.01**EE.EEEE** |
| R3 G0/1 | 0000.01**FF.FFFF** |
| PC4 | 000C.85**44.4444** |
| PC5 | 0002.16**55.5555** |
| PC6 | 0001.42**66.6666** |

### 1. PC1 → PC4

| | Szakasz | Forrás MAC | Cél MAC |
|---|---|---|---|
| A | PC1 → SW1 | PC1 | R1 G0/0 |
| B | SW1 → R1 | PC1 | R1 G0/0 |
| C | R1 → R2 | R1 G0/1 | R2 G0/0 |
| D | R2 → R3 | R2 G0/1 | R3 G0/0 |
| E | R3 → SW2 | R3 G0/1 | PC4 |
| F | SW2 → PC4 | R3 G0/1 | PC4 |

- A és B **azonos**: a switch nem módosítja a frame-et.
- A routerek **minden hopnál új** Ethernet-fejlécet tesznek a csomagra.
- Az IP-címek végig: **192.168.1.1 → 192.168.3.1**.

### 2. PC1 → PC3

| | Szakasz | Forrás MAC | Cél MAC |
|---|---|---|---|
| A | PC1 → SW1 | PC1 | PC3 |
| B | SW1 → PC3 | PC1 | PC3 |

PC3 **ugyanabban az alhálózatban** van (192.168.1.0/24), ezért PC1 közvetlenül PC3 MAC-címére küld, a router nem vesz részt.

### 3. PC4 → PC1

| Szakasz | Forrás MAC | Cél MAC |
|---|---|---|
| PC4 → SW2 | PC4 | R3 G0/1 |
| SW2 → R3 | PC4 | R3 G0/1 |
| R3 → R2 | R3 G0/0 | R2 G0/1 |
| R2 → R1 | R2 G0/0 | R1 G0/1 |
| R1 → SW1 | R1 G0/0 | PC1 |
| SW1 → PC1 | R1 G0/0 | PC1 |

### Ellenőrzés a CLI-ben

```text
R1# show interfaces g0/1 | include address
  Hardware is CN Gigabit Ethernet, address is 0000.01bb.bbbb (bia ...)
R1# show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.1.1             1   00d0.ba11.1111  ARPA   GigabitEthernet0/0
Internet  192.168.1.254           -   0000.01aa.aaaa  ARPA   GigabitEthernet0/0
Internet  192.168.12.2            1   0000.01cc.cccc  ARPA   GigabitEthernet0/1
...
```

</details>

---

## Ellenőrzés

- Simulation módban a PDU-ra kattintva az **Outbound PDU Details** Ethernet II fejléce egyezik a táblázatoddal.
- A switchen áthaladó frame **forrás- és cél-MAC-je nem változik**.
- Routeren áthaladva a MAC-címek **cserélődnek**, az IP-címek **nem**.
- `show mac address-table` a switcheken: SW1 megtanulta PC1–3 és R1 G0/0 MAC-jét a megfelelő portokon.

---

## Mit tanultam?

- **IP = végponttól végpontig, MAC = hopról hopra.**
- Saját alhálózaton belül a cél MAC maga a célhoszt, más alhálózat felé a **default gateway** MAC-je.
- Az első ping ARP-ja után a táblák feltöltődnek, ezért érdemes Simulation mód előtt egyszer pingelni.
- `show ip arp`, `show interfaces`, `show mac address-table` = a csomag útjának CLI-s nyomai.

> **Saját jegyzet:** ide írd, melyik szakasznál tévedtél elsőre.

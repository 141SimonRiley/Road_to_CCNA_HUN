# Day 6 Lab – Ethernet LAN Switching (ARP, MAC-tanulás, flooding)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 6 – Ethernet LAN Switching (Part 2)](../README.md) · [Day 5 – Part 1](../../05-Ethernet_LAN_Switching_1/README.md) |
| **Lab fájl** | [`Day06_Lab_Ethernet_LAN_Switching.pkt`](Day06_Lab_Ethernet_LAN_Switching.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 25–30 perc |
| **Cél** | Az ARP Request / Reply, a flooding és a forwarding megfigyelése Simulation módban, a switch MAC-címtáblájának kiolvasása és törlése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day06_Lab_Ethernet_LAN_Switching.pkt`.
3. **Pingelés:** kattints a PC-re → *Desktop* → *Command Prompt*.
   **Switch parancsok:** kattints a switchre → *CLI* fül.
   **Simulation mód:** jobb alsó sarok (stopper ikon); a Day 3 lab leírja a kezelését.
4. **Az 1. kérdésre előbb papíron válaszolj**, és csak utána ellenőrizd Simulation módban.
5. A megoldást csak a végén nyisd le.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.1"] -- "F0/1" --- SW1["SW1"]
    PC2["PC2<br/>192.168.1.2"] -- "F0/2" --- SW1
    SW1 -- "G0/1 – G0/1" --- SW2["SW2"]
    SW2 -- "F0/1" --- PC3["PC3<br/>192.168.1.3"]
    SW2 -- "F0/2" --- PC4["PC4<br/>192.168.1.4"]
```

- Egyetlen LAN: **192.168.1.0/24**, nincs router.
- Kiinduló állapot: **mindkét switch MAC-táblája üres**, és **minden PC ARP-táblája üres**.

---

## Feladat

1. Ha **PC1 megpingeli PC3-at**, milyen üzenetek mennek a hálózaton, és **melyik eszközök kapják meg** őket? *(Előbb gondold végig!)*
2. Küldd el a pinget, és **Simulation módban** ellenőrizd a válaszodat.
3. Pingelj még a PC-k között, hogy a switchek **minden PC MAC-címét megtanulják**.
4. `show` parancsokkal azonosítsd a switcheken **minden PC MAC-címét**, és hogy melyik porton érhetők el.
5. **Töröld** a dinamikus MAC-címeket mindkét switch MAC-táblájából.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–2. PC1 → PC3 ping lépésről lépésre

PC1 tudja PC3 IP-címét, de a MAC-címét nem, ezért először **ARP** kell.

| # | Üzenet | Típus | Ki kapja meg? | Mit tanulnak a switchek? |
|---|---|---|---|---|
| 1 | **ARP Request** (PC1: „Ki a 192.168.1.3?”) | **Broadcast** (`FFFF.FFFF.FFFF`) | SW1 **floodolja** → PC2, SW2; SW2 **floodolja** → PC3, PC4 | SW1: PC1 → F0/1; SW2: PC1 → G0/1 |
| 2 | PC2 és PC4 eldobja a kérést | – | – | – |
| 3 | **ARP Reply** (PC3: „Én vagyok, a MAC-em …”) | **Unicast** | SW2 → SW1 → **csak PC1** (forwarding, mert PC1 MAC-címe már ismert) | SW2: PC3 → F0/1; SW1: PC3 → G0/1 |
| 4 | **ICMP Echo Request** | Unicast | SW1 → SW2 → **csak PC3** (known unicast) | – |
| 5 | **ICMP Echo Reply** | Unicast | SW2 → SW1 → **csak PC1** | – |

```mermaid
sequenceDiagram
    participant PC1
    participant SW1
    participant SW2
    participant PC3
    PC1->>SW1: ARP Request (broadcast)
    Note over SW1: tanul: PC1 → F0/1<br/>flood: PC2, SW2
    SW1->>SW2: ARP Request
    Note over SW2: tanul: PC1 → G0/1<br/>flood: PC3, PC4
    SW2->>PC3: ARP Request
    PC3->>SW2: ARP Reply (unicast)
    Note over SW2: tanul: PC3 → F0/1
    SW2->>SW1: ARP Reply
    Note over SW1: tanul: PC3 → G0/1
    SW1->>PC1: ARP Reply
    PC1->>PC3: ICMP Echo Request (SW1 → SW2, forward)
    PC3->>PC1: ICMP Echo Reply (SW2 → SW1, forward)
```

**PC2 és PC4** csak az ARP Requestet kapja meg (broadcast), a többi üzenetet nem.

### 3. Forgalom generálása

PC1-ről (vagy bármelyikről) pingeld meg a többieket:

```text
C:\> ping 192.168.1.2
C:\> ping 192.168.1.3
C:\> ping 192.168.1.4
```

A PC ARP-táblája:

```text
C:\> arp -a
  Internet Address      Physical Address      Type
  192.168.1.2           xxxx.xxxx.xxxx        dynamic
  192.168.1.3           xxxx.xxxx.xxxx        dynamic
  192.168.1.4           xxxx.xxxx.xxxx        dynamic
```

### 4. MAC-címek a switcheken

```text
SW1# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
   1    <PC1 MAC>         DYNAMIC     Fa0/1
   1    <PC2 MAC>         DYNAMIC     Fa0/2
   1    <PC3 MAC>         DYNAMIC     Gig0/1
   1    <PC4 MAC>         DYNAMIC     Gig0/1
```

```text
SW2# show mac address-table
   1    <PC1 MAC>         DYNAMIC     Gig0/1
   1    <PC2 MAC>         DYNAMIC     Gig0/1
   1    <PC3 MAC>         DYNAMIC     Fa0/1
   1    <PC4 MAC>         DYNAMIC     Fa0/2
```

A **másik switch mögötti** PC-ket mindkét switch az **uplink portra** (G0/1) tanulja meg. A MAC-címeket ellenőrizheted a PC-n is: `ipconfig /all` (Physical Address).

### 5. Törlés

```text
SW1# clear mac address-table dynamic
SW1# show mac address-table
          Mac Address Table
-------------------------------------------
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
```

Ugyanígy SW2-n. (Csak egy címet vagy portot: `clear mac address-table dynamic address <MAC>` / `… interface g0/1`.)

</details>

---

## Ellenőrzés

- Simulation módban láttad, hogy az **ARP Request mind a 3 másik PC-hez** eljut, a **Reply csak PC1-hez**.
- `show mac address-table`: SW1-en 4 bejegyzés (2 helyi port + 2 a G0/1-en), SW2-n ugyanígy.
- A törlés után a tábla üres, de egy újabb ping után **azonnal újratanulja** a címeket.

---

## Mit tanultam?

- **ARP Request = broadcast**, minden eszköz megkapja a LAN-ban, **ARP Reply = unicast**.
- A switch a **forrás** MAC-ből **tanul**, a **cél** MAC alapján **floodol** vagy **forwardol**.
- Egy távoli switch mögötti eszközt a switch az **uplink portjához** rendel.
- `show mac address-table`, `clear mac address-table dynamic`, PC-n `arp -a`.

> **Saját jegyzet:** ide írd, mi lepett meg a Simulation módban.

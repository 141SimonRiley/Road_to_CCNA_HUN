# Day 36 Lab – CDP & LLDP (szomszédfelderítés)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 36 – CDP & LLDP](../README.md) |
| **Lab fájl** | [`Day36_Lab_CDP_LLDP.pkt`](Day36_Lab_CDP_LLDP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | A topológia feltérképezése **CDP**-vel, a CDP kikapcsolása interfész- és globális szinten, majd az **LLDP** bekapcsolása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day36_Lab_CDP_LLDP.pkt`.
3. A topológián **hiányoznak** az IP-címek és az interfésznevek: ezeket kell kiderítened. A routing (EIGRP) működik. Az LLDP Tx/Rx minden interfészen ki van kapcsolva.

---

## Topológia (a megoldás után)

```mermaid
flowchart TB
    R1["R1"] -- "G0/1 .1 ↔ G0/0 .2<br/>10.0.12.0/30" --- R2["R2"]
    R1 -- "G0/0 .1 ↔ G0/1 .2<br/>10.0.13.0/30" --- R3["R3"]
    R2 -- "G0/2 .1 ↔ G0/2 .2<br/>10.0.23.0/30" --- R3
    R1 -- "G0/2 192.168.1.254 ↔ G0/1" --- SW1["SW1"]
    R2 -- "G0/1 192.168.2.254 ↔ G0/2" --- SW2["SW2"]
    R3 -- "G0/0 192.168.3.254 ↔ G0/1" --- SW3["SW3"]
    SW1 -- "F0/10" --- PC1["PC1 192.168.1.1"]
    SW2 -- "F0/1" --- PC2["PC2 192.168.2.1"]
    SW3 -- "F0/24" --- PC3["PC3 192.168.3.1"]
```

> Ezt a táblázatot **ne nézd meg előre**: a feladat lényege, hogy CDP-vel magad töltsd ki!

<details>
<summary>Teljes címtábla</summary>

| Eszköz | Interfész | IP | Szomszéd |
|---|---|---|---|
| R1 | G0/0 | 10.0.13.1/30 | R3 G0/1 |
| R1 | G0/1 | 10.0.12.1/30 | R2 G0/0 |
| R1 | G0/2 | 192.168.1.254/24 | SW1 G0/1 |
| R2 | G0/0 | 10.0.12.2/30 | R1 G0/1 |
| R2 | G0/1 | 192.168.2.254/24 | SW2 G0/2 |
| R2 | G0/2 | 10.0.23.1/30 | R3 G0/2 |
| R3 | G0/0 | 192.168.3.254/24 | SW3 G0/1 |
| R3 | G0/1 | 10.0.13.2/30 | R1 G0/0 |
| R3 | G0/2 | 10.0.23.2/30 | R2 G0/2 |
| PC1 / PC2 / PC3 | F0 | 192.168.1.1 / 192.168.2.1 / 192.168.3.1 | SW1 F0/10 / SW2 F0/1 / SW3 F0/24 |

</details>

---

## Feladat

1. **CDP**-vel (és más parancsokkal) derítsd ki és írd fel a topológiára a hiányzó IP-címeket és interfészneveket.
2. Kapcsold ki a CDP-t a switchek **PC-k felé néző** interfészein.
3. Kapcsold ki a CDP-t **globálisan** minden hálózati eszközön.
4. Kapcsold be az **LLDP**-t globálisan minden hálózati eszközön, és engedélyezd a **Tx/Rx**-et a más hálózati eszközök felé néző interfészeken.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Feltérképezés CDP-vel

```text
R1# show cdp neighbors
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
R2           Gig 0/1         150        R            C2900       Gig 0/0
R3           Gig 0/0         150        R            C2900       Gig 0/1
SW1          Gig 0/2         150        S            2960        Gig 0/1

R1# show cdp neighbors detail      ← a szomszéd IP-címe is látszik
R1# show ip interface brief        ← a saját IP-címek
```

A **PC-k** nem küldenek CDP-t. Hogy melyik switchporton vannak, azt így tudod meg:

```text
SW1# show interfaces status       ← melyik port connected
SW1# show mac address-table       ← a PC MAC-címe melyik porton van
```

A PC IP-címét a PC-n (`ipconfig`) vagy a router ARP-táblájából (`show arp`) látod.

### 2. CDP ki a PC-portokon

```text
SW1(config)# interface f0/10
SW1(config-if)# no cdp enable
SW2(config)# interface f0/1
SW2(config-if)# no cdp enable
SW3(config)# interface f0/24
SW3(config-if)# no cdp enable
```

### 3. CDP ki globálisan

```text
R1(config)# no cdp run
R2(config)# no cdp run
R3(config)# no cdp run
SW1(config)# no cdp run
SW2(config)# no cdp run
SW3(config)# no cdp run
```

### 4. LLDP be

```text
R1(config)# lldp run
R1(config)# interface range g0/0 - 2
R1(config-if-range)# lldp transmit
R1(config-if-range)# lldp receive
```

R2-n és R3-on ugyanígy (`g0/0 - 2`, mind hálózati eszköz felé néz).

```text
SW1(config)# lldp run
SW1(config)# interface g0/1
SW1(config-if)# lldp transmit
SW1(config-if)# lldp receive
```

SW2-n a **G0/2**, SW3-on a **G0/1** a router felé néző port.

> A PC-portokon az LLDP Tx/Rx kikapcsolva marad (a lab kezdeti állapota így van beállítva).

```text
R1# show lldp neighbors
```

> Az LLDP-szomszédok megjelenése 30 másodpercig is eltarthat (alapértelmezett timer 30 s, holdtime 120 s).

</details>

---

## Ellenőrzés

```text
R1# show cdp
R1# show lldp
R1# show lldp neighbors detail
SW1# show lldp interface
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Nincs LLDP szomszéd | `lldp run` globálisan? Tx **és** Rx is be van kapcsolva mindkét oldalon? |
| A CDP még mindig fut | `show cdp`: „CDP is not enabled” kell |

---

## Mit tanultam?

- **CDP**: Cisco-saját, alapból **be** van kapcsolva; 60 s timer, 180 s holdtime.
- **LLDP**: IEEE 802.1AB szabvány, Cisco eszközökön alapból **ki** van kapcsolva; 30 s timer, 120 s holdtime.
- `no cdp enable` / `no cdp run` – interfész / globális; `lldp run` + `lldp transmit/receive`.
- Biztonsági okból a végpontok felé kapcsold ki a felderítő protokollokat.

> **Saját jegyzet:** melyik adatot volt a legnehezebb kideríteni?

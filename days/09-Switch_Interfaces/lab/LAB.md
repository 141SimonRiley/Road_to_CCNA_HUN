# Day 9 Lab – Interface Configuration (Interfészek konfigurálása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 9 – Switch Interfaces](../README.md) · [Day 8 – IPv4 Addressing (Part 2)](../../08-IPv4_Addressing_2/README.md) |
| **Lab fájl** | [`Day09_Lab_Interface_Configuration.pkt`](Day09_Lab_Interface_Configuration.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 30–40 perc |
| **Cél** | Hostname és IP-címek beállítása, a hálózati eszközök közötti linkeken a speed/duplex kézi rögzítése, interfészleírások, a nem használt portok letiltása `interface range`-dzsel, végül mentés. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day09_Lab_Interface_Configuration.pkt`.
3. **Router / switch:** kattints az eszközre → *CLI* fül. **PC:** *Desktop* → *IP Configuration*.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.
5. **Mentsd el** a megoldásodat külön néven (pl. `Day09_Lab_megoldas.pkt`).

---

## Topológia

```mermaid
flowchart LR
    R1(("R1")) -- "G0/0 ↔ G0/1" --- SW1["SW1"]
    SW1 -- "G0/2 ↔ G0/1" --- SW2["SW2"]
    SW1 -- "F0/1" --- PC1["PC1<br/>.0.1"]
    SW1 -- "F0/2" --- PC2["PC2<br/>.0.2"]
    SW2 -- "F0/1" --- PC3["PC3<br/>.0.3"]
    SW2 -- "F0/2" --- PC4["PC4<br/>.0.4"]
```

| Eszköz | Interfész | Cím | Csatlakozik |
|---|---|---|---|
| R1 | G0/0 | 172.16.**255.254**/16 | SW1 G0/1 |
| SW1 | G0/2 | – | SW2 G0/1 |
| PC1 – PC4 | F0 | 172.16.**0.1** – 172.16.**0.4**/16 | SW1 F0/1–2, SW2 F0/1–2 |

Hálózat: **172.16.0.0/16**. A PC-k gatewayje (172.16.255.254) a fájlban már be van állítva.

---

## Feladat

1. Állítsd be **R1, SW1 és SW2** hostname-jét.
2. Állítsd be a megfelelő **IP-címeket** R1-en és PC1–PC4-en.
3. A **hálózati eszközök közötti** interfészeken (nem a végpontok felé) **kézzel** rögzítsd a **speed** és **duplex** értékét.
4. Adj megfelelő **leírást** (description) minden interfésznek.
5. **Tiltsd le** azokat az interfészeket, amelyekhez nem csatlakozik eszköz.
6. **Mentsd** a konfigurációkat.

> **Gondold végig előre:** mi a 172.16.0.0/16 netmaskja? Mely portok „eszköz–eszköz” linkek, és melyek nem használtak az egyes eszközökön?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### R1

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 172.16.255.254 255.255.0.0
R1(config-if)# speed 1000
R1(config-if)# duplex full
R1(config-if)# description ## to SW1 ##
R1(config-if)# no shutdown
R1(config-if)# interface range g0/1 - 2
R1(config-if-range)# description ## not in use ##
R1(config-if-range)# shutdown
R1(config-if-range)# end
R1# write memory
```

> A router többi portja alapból is `shutdown`, de a leírás és a kifejezett `shutdown` jó gyakorlat.

### SW1

```text
Switch(config)# hostname SW1
SW1(config)# interface g0/1
SW1(config-if)# speed 1000
SW1(config-if)# duplex full
SW1(config-if)# description ## to R1 ##
SW1(config-if)# interface g0/2
SW1(config-if)# speed 1000
SW1(config-if)# duplex full
SW1(config-if)# description ## to SW2 ##
SW1(config-if)# interface range f0/1 - 2
SW1(config-if-range)# description ## to end hosts ##
SW1(config-if-range)# interface range f0/3 - 24
SW1(config-if-range)# description ## not in use ##
SW1(config-if-range)# shutdown
SW1(config-if-range)# end
SW1# write memory
```

### SW2

```text
Switch(config)# hostname SW2
SW2(config)# interface g0/1
SW2(config-if)# speed 1000
SW2(config-if)# duplex full
SW2(config-if)# description ## to SW1 ##
SW2(config-if)# interface range f0/1 - 2
SW2(config-if-range)# description ## to end hosts ##
SW2(config-if-range)# interface range f0/3 - 24 , g0/2
SW2(config-if-range)# description ## not in use ##
SW2(config-if-range)# shutdown
SW2(config-if-range)# end
SW2# write memory
```

> Pontosabb leírás is lehet portonként (pl. `## to PC1 ##`), az `interface range` csak gyorsítás.

### PC-k

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 172.16.0.1 | 255.255.0.0 | 172.16.255.254 |
| PC2 | 172.16.0.2 | 255.255.0.0 | 172.16.255.254 |
| PC3 | 172.16.0.3 | 255.255.0.0 | 172.16.255.254 |
| PC4 | 172.16.0.4 | 255.255.0.0 | 172.16.255.254 |

### Ellenőrzés a CLI-ben

```text
SW1# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     ## to end hosts ## connected    1          a-full  a-100 10/100BaseTX
Fa0/2     ## to end hosts ## connected    1          a-full  a-100 10/100BaseTX
Fa0/3     ## not in use ##   disabled     1            auto   auto 10/100BaseTX
...
Gig0/1    ## to R1 ##        connected    1            full   1000 10/100/1000BaseTX
Gig0/2    ## to SW2 ##       connected    1            full   1000 10/100/1000BaseTX
```

A **Gig0/x** portokon nincs `a-` előtag (kézzel rögzítve), a PC-k felé `a-full / a-100` (autonegotiation).

</details>

---

## Ellenőrzés

- `show interfaces status`: a nem használt portok **disabled**, a gigabites linkek **full / 1000** (`a-` nélkül).
- `show ip interface brief` R1-en: G0/0 **up / up**, 172.16.255.254.
- Bármelyik PC-ről **sikeres ping** a többi PC-re és R1-re (172.16.255.254).
- `show startup-config` mindhárom eszközön tartalmazza a beállításokat.

| Ha nem megy | Mit nézz meg? |
|---|---|
| Egy link nem jön fel speed/duplex után | Mindkét oldalon **ugyanaz** a speed és duplex? |
| PC nem pingel | Netmask 255.255.0.0? Nem tiltottad le véletlenül az F0/1–2-t? |
| R1 G0/0 `administratively down` | Kimaradt a `no shutdown` |

---

## Mit tanultam?

- A switch portjai alapból **bekapcsoltak**, a nem használtakat nekem kell letiltani.
- Az **`interface range`** sok időt spórol (`f0/3 - 24 , g0/2`).
- Eszköz–eszköz linken a speed/duplex **mindkét oldalon** egyformán rögzítendő, különben duplex mismatch lehet.
- A `show interfaces status` **`a-`** előtagja mutatja, mi jött autonegotiationnel.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

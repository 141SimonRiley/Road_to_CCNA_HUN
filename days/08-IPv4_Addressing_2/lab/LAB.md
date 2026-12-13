# Day 8 Lab – IPv4 Addresses (IPv4-címek konfigurálása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 8 – IPv4 Addressing (Part 2)](../README.md) · [Day 7 – Part 1](../../07-IPv4_Addressing_1/README.md) |
| **Lab fájl** | [`Day08_Lab_IPv4_Addresses.pkt`](Day08_Lab_IPv4_Addresses.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 25–30 perc |
| **Cél** | IP-címek és interfészleírások beállítása egy routeren, az interfészek bekapcsolása és ellenőrzése, a PC-k IP-beállítása, végül ping három különböző hálózat között. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day08_Lab_IPv4_Addresses.pkt`.
3. **Router:** kattints R1-re → *CLI* fül.
   **PC IP-cím:** kattints a PC-re → *Desktop* → *IP Configuration*.
   **Ping:** PC → *Desktop* → *Command Prompt*.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.
5. **Mentsd el** a megoldásodat külön néven (pl. `Day08_Lab_megoldas.pkt`).

---

## Topológia

```mermaid
flowchart TB
    R1(("R1"))
    R1 -- "G0/0<br/>15.255.255.254" --- SW1["SW1"]
    R1 -- "G0/1<br/>182.98.255.254" --- SW2["SW2"]
    R1 -- "G0/2<br/>201.191.20.254" --- SW3["SW3"]
    SW1 -- "F0/1" --- PC1["PC1<br/>15.0.0.1"]
    SW2 -- "F0/1" --- PC2["PC2<br/>182.98.0.1"]
    SW3 -- "F0/1" --- PC3["PC3<br/>201.191.20.1"]
```

| Hálózat | Router interfész | Router IP | PC | PC IP |
|---|---|---|---|---|
| **15.0.0.0/8** | G0/0 | 15.255.255.254 | PC1 | 15.0.0.1 |
| **182.98.0.0/16** | G0/1 | 182.98.255.254 | PC2 | 182.98.0.1 |
| **201.191.20.0/24** | G0/2 | 201.191.20.254 | PC3 | 201.191.20.1 |

A router mindhárom hálózatban az **utolsó használható** címet kapja.

---

## Feladat

1. Állítsd be R1 **hostname**-jét.
2. Egy `show` paranccsal nézd meg R1 interfészeinek listáját, IP-címeit és állapotát.
3. Állítsd be a megfelelő **IP-címeket** R1 interfészein, és **kapcsold be** őket. Adj az interfészeknek megfelelő **leírást** (description).
4. Ellenőrizd újra az interfészeket egy `show` paranccsal.
5. Nézd meg a running-configot, majd **mentsd** a konfigurációt.
6. Állítsd be **PC1, PC2 és PC3** IP-címét (a netmaskot és a default gatewayt is).
7. **Pingelj** PC1-ről PC2-re és PC3-ra.

> **Gondold végig előre:** mi lesz az egyes hálózatok **netmaskja**? (Melyik osztályba tartozik a 15.x, a 182.x és a 201.x?)

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Netmaskok

| Hálózat | Osztály | Prefix | Netmask |
|---|---|---|---|
| 15.0.0.0 | A (1–126) | /8 | **255.0.0.0** |
| 182.98.0.0 | B (128–191) | /16 | **255.255.0.0** |
| 201.191.20.0 | C (192–223) | /24 | **255.255.255.0** |

### 1–2. Hostname és kiinduló állapot

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# do show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  administratively down down
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

### 3. IP-címek, bekapcsolás, leírás

```text
R1(config)# interface g0/0
R1(config-if)# ip address 15.255.255.254 255.0.0.0
R1(config-if)# description ## to SW1 ##
R1(config-if)# no shutdown

R1(config-if)# interface g0/1
R1(config-if)# ip address 182.98.255.254 255.255.0.0
R1(config-if)# description ## to SW2 ##
R1(config-if)# no shutdown

R1(config-if)# interface g0/2
R1(config-if)# ip address 201.191.20.254 255.255.255.0
R1(config-if)# description ## to SW3 ##
R1(config-if)# no shutdown
R1(config-if)# end
```

### 4. Ellenőrzés

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     15.255.255.254  YES manual up                    up
GigabitEthernet0/1     182.98.255.254  YES manual up                    up
GigabitEthernet0/2     201.191.20.254  YES manual up                    up
Vlan1                  unassigned      YES unset  administratively down down

R1# show interfaces description
Interface                      Status         Protocol Description
Gig0/0                         up             up       ## to SW1 ##
Gig0/1                         up             up       ## to SW2 ##
Gig0/2                         up             up       ## to SW3 ##
```

> Ha egy interfész `down / down`, várj néhány másodpercet: a switchport bekapcsolásakor az STP kb. 30 másodpercig narancssárgán tartja a portot.

### 5. Running-config és mentés

```text
R1# show running-config
...
interface GigabitEthernet0/0
 description ## to SW1 ##
 ip address 15.255.255.254 255.0.0.0
...
R1# write memory
Building configuration...
[OK]
```

### 6. PC-k IP-beállítása

*Desktop → IP Configuration → Static*:

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 15.0.0.1 | 255.0.0.0 | 15.255.255.254 |
| PC2 | 182.98.0.1 | 255.255.0.0 | 182.98.255.254 |
| PC3 | 201.191.20.1 | 255.255.255.0 | 201.191.20.254 |

(A fájlban a default gateway már be van állítva, de ellenőrizd.)

### 7. Ping

```text
C:\> ping 182.98.0.1

Pinging 182.98.0.1 with 32 bytes of data:
Request timed out.
Reply from 182.98.0.1: bytes=32 time<1ms TTL=127
Reply from 182.98.0.1: bytes=32 time<1ms TTL=127
Reply from 182.98.0.1: bytes=32 time<1ms TTL=127

C:\> ping 201.191.20.1
...
```

Az **első csomag elveszhet**: előbb ARP kell PC1 → gateway, és a routernek is ARP-oznia kell a cél felé (Day 6). A **TTL=127** azt jelzi, hogy a csomag egy routeren ment át (128 − 1).

</details>

---

## Ellenőrzés

- `show ip interface brief`: mindhárom G0/x interfész **up / up**, a helyes IP-címmel.
- `show interfaces description`: mindegyiknek van leírása.
- `show startup-config` tartalmazza az IP-címeket (mentve van).
- PC1-ről **sikeres ping** PC2-re és PC3-ra is, holott három különböző hálózatban vannak.

| Ha nem megy a ping | Mit nézz meg? |
|---|---|
| Interfész `administratively down` | Kimaradt a `no shutdown` |
| Rossz netmask | A PC és a router maszkja egyezzen |
| Nincs / rossz default gateway | A PC gatewayje a router saját hálózatbeli címe legyen |

---

## Mit tanultam?

- Az IOS-ben az IP-címet **netmaskkal** adod meg: `ip address <IP> <netmask>`.
- A router portjai alapból **le vannak tiltva**, a `no shutdown` kell.
- `show ip interface brief`: **Status = L1, Protocol = L2**.
- A router a közvetlenül csatlakozó hálózatai között **külön beállítás nélkül** routol (connected route, Day 11).
- A PC-nek **default gateway** kell, hogy más hálózatot elérjen.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

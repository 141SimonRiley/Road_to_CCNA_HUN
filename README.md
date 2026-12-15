<a id="top"></a>

<div align="center">

<img src="assets/banner.svg" alt="Road to CCNA – magyar nyelvű CCNA 200-301 jegyzetek és Packet Tracer labok" width="100%">

**Magyar nyelvű CCNA (200-301) jegyzetek, ábrák és Packet Tracer labok**<br>a [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) ingyenes CCNA kurzusára felépítve, Day 1-től Day 63-ig.

![CCNA 200-301](https://img.shields.io/badge/Cisco-CCNA%20200--301-1BA0D7?logo=cisco&logoColor=white) ![Nyelv: magyar](https://img.shields.io/badge/nyelv-magyar-CE2939) ![63 nap](https://img.shields.io/badge/jegyzet-63%20nap-2ea44f) ![47 lab](https://img.shields.io/badge/Packet%20Tracer-47%20lab-049fd9) ![Licenc: MIT](https://img.shields.io/badge/licenc-MIT-blue) ![Utolsó commit](https://img.shields.io/github/last-commit/141SimonRiley/road-to-ccna?label=friss%C3%ADtve)

[![Kezdd itt: Day 1](https://img.shields.io/badge/%E2%96%B6%20Kezdd%20itt-Day%201-049fd9?style=for-the-badge)](days/01-Network-Devices/README.md) [![Parancs-puska](https://img.shields.io/badge/%F0%9F%A7%BE%20Parancs--puska-CHEATSHEET-0b1f3a?style=for-the-badge)](CHEATSHEET.md)

[Hogyan tanulj](#-hogyan-tanulj) · [Tananyag](#-tananyag) · [Témakörök](#-vizsgatémakörök) · [Vizsgatippek](#-vizsgatippek) · [Források](#-hasznos-források)

</div>

> [!NOTE]
> A jegyzetek a saját szavaimmal készültek, tanulási segédletként. Nem helyettesítik az eredeti kurzust, nézd meg mellé a videókat is!

## 🎯 Kinek szól?

- Akik a **Cisco CCNA** vizsgára készülnek
- Akik **Jeremy's IT Lab** kurzusával haladnak, és kell mellé egy tömör, rendszerezett jegyzet.
- Akik a szeretnék a hálózati ismereteiket bővíteni.

## 🚀 Hogyan tanulj

> **Hol kezdd?** Ha most indulsz, nyisd meg a [Day 1 – Network Devices](days/01-Network-Devices/README.md) jegyzetet, és haladj sorban: a kurzus minden napja az előzőekre épül.


Egy nap anyaga így áll össze a legjobban:

1. 🎬 **Videó:** nézd meg Jeremy adott napi videóját (a link minden nap jegyzetének fejlécében ott van).
2. 📖 **Jegyzet:** olvasd át a nap `README.md`-jét. A fejezetek követik a videó fejezeteit, a „CCNA vizsgafókusz” és a „Legfontosabb megjegyzendő ismeretek” részek a vizsgára kiemelt tudnivalók.
3. ❓ **Quiz:** a jegyzet végén 5 vizsgaszerű kérdés van. Előbb válaszolj, csak utána nyisd le a megoldást.
4. 🧪 **Lab:** nyisd meg a `lab/` mappában lévő `.pkt` fájlt Packet Tracerben, és oldd meg a `LAB.md` feladatait. A megoldás lenyitható blokkban van, ha elakadnál.
5. 🔁 **Ismétlés:** pár nap múlva fusd át újra az összefoglaló táblázatot és a Quizt.

<details>
<summary><b>🧰 Mi kell hozzá?</b></summary>

| Eszköz | Mire jó | Hol érhető el |
|---|---|---|
| Jeremy's IT Lab CCNA kurzus | A videós tananyag, erre épül minden | [YouTube](https://www.youtube.com/@JeremysITLab) |
| Cisco Packet Tracer | A `.pkt` labok megnyitása, szimuláció | Ingyenes, [Cisco NetAcad](https://www.netacad.com/) regisztrációval |
| Markdown-olvasó | A jegyzetek olvasása offline | GitHub, VS Code, Obsidian |

</details>

## 📚 Tananyag

Mind a 63 nap sorrendben. A cím a nap jegyzetére visz, a 🧪 Lab a Packet Tracer feladatra.

<sub>**Nehézség:** `●○○` könnyű · `●●○` közepes · `●●●` nehéz &nbsp;|&nbsp; **⏱ Idő:** videó + jegyzet + lab, becslés &nbsp;|&nbsp; **Témakör:** 🌐 Alapok · 🔀 Hozzáférés · 🧭 Routing · 🛠️ Szolgáltatások · 🔒 Biztonság · 🤖 Automatizálás</sub>

#### 1. Alapok: eszközök, kábelek, modellek, CLI <sub>· Day 1–6</sub>

| | | |
|:--|:--|:--|
| **[01 · Network Devices](days/01-Network-Devices/README.md)**<br><sub>🌐 Router, switch, firewall, végpontok: ki mit csinál a hálózatban</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/01-Network-Devices/lab/LAB.md) | **[02 · Interfaces and Cables](days/02-Interfaces_and_Cables/README.md)**<br><sub>🌐 Rézkábelek, UTP, optika, Ethernet szabványok és csatlakozók</sub><br><sub>`●○○` könnyű · ⏱ 1 óra</sub> · [🧪 Lab](days/02-Interfaces_and_Cables/lab/LAB.md) | **[03 · OSI Model & TCP/IP Suite](days/03-OSI_Modell_TCP_IP/README.md)**<br><sub>🌐 Az OSI és a TCP/IP modell rétegei, beágyazás</sub><br><sub>`●●○` közepes · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/03-OSI_Modell_TCP_IP/lab/LAB.md) |
| **[04 · Intro to the CLI](days/04-Intro_to_the_CLI/README.md)**<br><sub>🌐 IOS parancssor, módok, jelszavak, konfiguráció mentése</sub><br><sub>`●○○` könnyű · ⏱ 1 óra</sub> · [🧪 Lab](days/04-Intro_to_the_CLI/lab/LAB.md) | **[05 · Ethernet LAN Switching (Part 1)](days/05-Ethernet_LAN_Switching_1/README.md)**<br><sub>🔀 Az Ethernet keret felépítése, MAC-címek, switch működése</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[06 · Ethernet LAN Switching (Part 2)](days/06-Ethernet_LAN_Switching_2/README.md)**<br><sub>🔀 ARP, ping és Wireshark, a MAC-tábla kezelése</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/06-Ethernet_LAN_Switching_2/lab/LAB.md) |

#### 2. IPv4 címzés, routing és subnetting <sub>· Day 7–15</sub>

| | | |
|:--|:--|:--|
| **[07 · IPv4 Addressing (Part 1)](days/07-IPv4_Addressing_1/README.md)**<br><sub>🌐 Bináris számok, IPv4-cím, címosztályok, netmask</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · <sub>nincs lab</sub> | **[08 · IPv4 Addressing (Part 2)](days/08-IPv4_Addressing_2/README.md)**<br><sub>🌐 Hosztszám, első/utolsó cím, IP beállítása routeren</sub><br><sub>`●●○` közepes · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/08-IPv4_Addressing_2/lab/LAB.md) | **[09 · Switch Interfaces](days/09-Switch_Interfaces/README.md)**<br><sub>🔀 Speed, duplex, interface range, CSMA/CD</sub><br><sub>`●○○` könnyű · ⏱ 1 óra</sub> · [🧪 Lab](days/09-Switch_Interfaces/lab/LAB.md) |
| **[10 · The IPv4 Header](days/10-IPv4_Header/README.md)**<br><sub>🌐 Az IPv4-fejléc mezői: TTL, Protocol, fragmentáció</sub><br><sub>`●●○` közepes · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[11 · Routing Fundamentals & Static Routing](days/11-Routing_Fundamentals/README.md)**<br><sub>🧭 Routing tábla, longest prefix match, statikus útvonalak</sub><br><sub>`●●○` közepes · ⏱ 1 óra 30 perc</sub> · [🧪 Lab](days/11-Routing_Fundamentals/lab/LAB.md) | **[12 · The Life of a Packet](days/12-Life_of_a_Packet/README.md)**<br><sub>🧭 Egy csomag útja ARP-pal, routerről routerre</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/12-Life_of_a_Packet/lab/LAB.md) |
| **[13 · Subnetting (Part 1)](days/13-Subnetting_1/README.md)**<br><sub>🌐 CIDR, /31 és /32, alhálózatok számolása</sub><br><sub>`●●●` nehéz · ⏱ 1 óra</sub> · <sub>nincs lab</sub> | **[14 · Subnetting (Part 2)](days/14-Subnetting_2/README.md)**<br><sub>🌐 Gyors fejben subnetting, B osztályú hálózatok</sub><br><sub>`●●●` nehéz · ⏱ 1 óra</sub> · <sub>nincs lab</sub> | **[15 · Subnetting (Part 3 – VLSM)](days/15-Subnetting_3_VLSM/README.md)**<br><sub>🌐 A osztály felosztása és VLSM</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/15-Subnetting_3_VLSM/lab/LAB.md) |

#### 3. Switching: VLAN, STP, EtherChannel <sub>· Day 16–23</sub>

| | | |
|:--|:--|:--|
| **[16 · VLANs (Part 1)](days/16-VLANs_1/README.md)**<br><sub>🔀 Broadcast domain, szegmentálás, VLAN-ok, access port</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/16-VLANs_1/lab/LAB.md) | **[17 · VLANs (Part 2)](days/17-VLANs_2/README.md)**<br><sub>🔀 Trunk, 802.1Q, native VLAN, Router on a Stick</sub><br><sub>`●●○` közepes · ⏱ 1 óra 30 perc</sub> · [🧪 Lab](days/17-VLANs_2/lab/LAB.md) | **[18 · VLANs (Part 3)](days/18-VLANs_3/README.md)**<br><sub>🔀 Native VLAN a routeren, multilayer switch és SVI</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 30 perc</sub> · [🧪 Lab](days/18-VLANs_3/lab/LAB.md) |
| **[19 · DTP / VTP](days/19-DTP_VTP/README.md)**<br><sub>🔀 Trunk-tárgyalás (DTP) és VLAN-terjesztés (VTP)</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/19-DTP_VTP/lab/LAB.md) | **[20 · Spanning Tree Protocol (Part 1)](days/20-Spanning_Tree_Protocol_1/README.md)**<br><sub>🔀 Miért kell STP, root bridge, port szerepek</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/20-Spanning_Tree_Protocol_1/lab/LAB.md) | **[21 · Spanning Tree Protocol (Part 2) + STP Toolkit](days/21-Spanning_Tree_Protocol_2/README.md)**<br><sub>🔀 STP állapotok, időzítők, PortFast, BPDU/Root/Loop Guard</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 45 perc</sub> · [🧪 Lab](days/21-Spanning_Tree_Protocol_2/lab/LAB.md) |
| **[22 · Rapid Spanning Tree Protocol](days/22-Rapid_Spanning_Tree_Protocol/README.md)**<br><sub>🔀 RSTP gyors konvergencia, új port szerepek és típusok</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/22-Rapid_Spanning_Tree_Protocol/lab/LAB.md) | **[23 · EtherChannel](days/23-EtherChannel/README.md)**<br><sub>🔀 Portok összevonása: LACP, PAgP, terheléselosztás</sub><br><sub>`●●○` közepes · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/23-EtherChannel/lab/LAB.md) |  |

#### 4. Dinamikus routing, FHRP, TCP/UDP <sub>· Day 24–30</sub>

| | | |
|:--|:--|:--|
| **[24 · Dynamic Routing](days/24-Dynamic_Routing/README.md)**<br><sub>🧭 Dinamikus routing típusai, metrika, AD, floating route</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/24-Dynamic_Routing/lab/LAB.md) | **[25 · RIP & EIGRP](days/25-RIP_EIGRP/README.md)**<br><sub>🧭 Distance vector protokollok, RIP és EIGRP beállítása</sub><br><sub>`●●○` közepes · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/25-RIP_EIGRP/lab/LAB.md) | **[26 · OSPF (Part 1)](days/26-OSPF_1/README.md)**<br><sub>🧭 Link state, OSPF területek, alap konfiguráció</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/26-OSPF_1/lab/LAB.md) |
| **[27 · OSPF (Part 2)](days/27-OSPF_2/README.md)**<br><sub>🧭 OSPF költség, szomszédság, passzív interfészek</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/27-OSPF_2/lab/LAB.md) | **[28 · OSPF (Part 3)](days/28-OSPF_3/README.md)**<br><sub>🧭 DR/BDR választás, hálózattípusok, LSA-k</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 30 perc</sub> · [🧪 Lab](days/28-OSPF_3/lab/LAB.md) | **[29 · First Hop Redundancy Protocols](days/29-First_Hop_Redundancy_Protocols/README.md)**<br><sub>🧭 HSRP, VRRP, GLBP: redundáns default gateway</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/29-First_Hop_Redundancy_Protocols/lab/LAB.md) |
| **[30 · TCP & UDP](days/30-TCP_UDP/README.md)**<br><sub>🌐 Portszámok, TCP kézfogás, TCP és UDP összevetése</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · <sub>nincs lab</sub> |  |  |

#### 5. IPv6 és ACL-ek <sub>· Day 31–35</sub>

| | | |
|:--|:--|:--|
| **[31 · IPv6 (Part 1)](days/31-IPv6_1/README.md)**<br><sub>🌐 Hex átváltás, IPv6-cím felépítése és rövidítése</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/31-IPv6_1/lab/LAB.md) | **[32 · IPv6 (Part 2)](days/32-IPv6_2/README.md)**<br><sub>🌐 EUI-64, címtípusok: link-local, multicast, anycast</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/32-IPv6_2/lab/LAB.md) | **[33 · IPv6 (Part 3)](days/33-IPv6_3/README.md)**<br><sub>🌐 IPv6 fejléc, NDP, SLAAC, IPv6 statikus routing</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/33-IPv6_3/lab/LAB.md) |
| **[34 · Standard ACLs](days/34-Standard_ACLs/README.md)**<br><sub>🔒 Standard ACL: szűrés forráscím alapján</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/34-Standard_ACLs/lab/LAB.md) | **[35 · Extended ACLs](days/35-Extended_ACLs/README.md)**<br><sub>🔒 Extended ACL: protokoll, port, cél szerinti szűrés</sub><br><sub>`●●●` nehéz · ⏱ 1 óra 15 perc</sub> · [🧪 Lab](days/35-Extended_ACLs/lab/LAB.md) |  |

#### 6. Hálózati szolgáltatások <sub>· Day 36–47</sub>

| | | |
|:--|:--|:--|
| **[36 · CDP & LLDP](days/36-CDP_LLDP/README.md)**<br><sub>🔀 Szomszédfelderítés: CDP és LLDP</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/36-CDP_LLDP/lab/LAB.md) | **[37 · NTP](days/37-NTP/README.md)**<br><sub>🛠️ Pontos idő a hálózatban: NTP, stratum, hitelesítés</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/37-NTP/lab/LAB.md) | **[38 · DNS](days/38-DNS/README.md)**<br><sub>🛠️ Névfeloldás, DNS rekordok, router mint DNS</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/38-DNS/lab/LAB.md) |
| **[39 · DHCP](days/39-DHCP/README.md)**<br><sub>🛠️ Automatikus címkiosztás, DHCP relay, DHCP kliens</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/39-DHCP/lab/LAB.md) | **[40 · SNMP](days/40-SNMP/README.md)**<br><sub>🛠️ Eszközfelügyelet: MIB, OID, community, trapek</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/40-SNMP/lab/LAB.md) | **[41 · Syslog](days/41-Syslog/README.md)**<br><sub>🛠️ Naplózás: syslog szintek, formátum, beállítás</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/41-Syslog/lab/LAB.md) |
| **[42 · SSH](days/42-SSH/README.md)**<br><sub>🛠️ Console és VTY védelme, Telnet helyett SSH</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/42-SSH/lab/LAB.md) | **[43 · FTP & TFTP](days/43-FTP_TFTP/README.md)**<br><sub>🛠️ Fájlátvitel FTP/TFTP-vel, IOS frissítés</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/43-FTP_TFTP/lab/LAB.md) | **[44 · NAT (Part 1)](days/44-NAT_1/README.md)**<br><sub>🛠️ RFC 1918 címek, NAT fogalmak, static NAT</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/44-NAT_1/lab/LAB.md) |
| **[45 · NAT (Part 2)](days/45-NAT_2/README.md)**<br><sub>🛠️ Dinamikus NAT és PAT (overload)</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/45-NAT_2/lab/LAB.md) | **[46 · QoS (Part 1)](days/46-QoS_1/README.md)**<br><sub>🛠️ Voice VLAN, PoE és a QoS célja</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/46-QoS_1/lab/LAB.md) | **[47 · QoS (Part 2)](days/47-QoS_2/README.md)**<br><sub>🛠️ QoS: osztályozás, jelölés, sorkezelés, shaping</sub><br><sub>`●●○` közepes · ⏱ 45 perc</sub> · [🧪 Lab](days/47-QoS_2/lab/LAB.md) |

#### 7. Biztonság <sub>· Day 48–51</sub>

| | | |
|:--|:--|:--|
| **[48 · Security Fundamentals](days/48-Security_Fundamentals/README.md)**<br><sub>🔒 Biztonsági fogalmak, támadások, AAA, 802.1X</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[49 · Port Security](days/49-Port_Security/README.md)**<br><sub>🔒 Port Security: MAC-alapú hozzáférés a switchen</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/49-Port_Security/lab/LAB.md) | **[50 · DHCP Snooping](days/50-DHCP_Snooping/README.md)**<br><sub>🔒 Hamis DHCP szerverek kiszűrése</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/50-DHCP_Snooping/lab/LAB.md) |
| **[51 · Dynamic ARP Inspection](days/51-Dynamic_ARP_Inspection/README.md)**<br><sub>🔒 ARP-mérgezés elleni védelem DAI-jal</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/51-Dynamic_ARP_Inspection/lab/LAB.md) |  |  |

#### 8. Architektúrák, felhő és wireless <sub>· Day 52–58</sub>

| | | |
|:--|:--|:--|
| **[52 · LAN Architectures](days/52-LAN_Architectures/README.md)**<br><sub>🌐 2 és 3 rétegű design, spine-leaf, SOHO</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/52-LAN_Architectures/lab/LAB.md) | **[53 · WAN Architectures](days/53-WAN_Architectures/README.md)**<br><sub>🌐 Bérelt vonal, MPLS, internet, VPN-ek</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · [🧪 Lab](days/53-WAN_Architectures/lab/LAB.md) | **[54 · Virtualization & Cloud + Containers + VRF](days/54-Virtualization_and_Cloud/README.md)**<br><sub>🌐 VM, hypervisor, felhőmodellek, konténerek, VRF</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · <sub>nincs lab</sub> |
| **[55 · Wireless Fundamentals](days/55-Wireless_Fundamentals/README.md)**<br><sub>🌐 RF alapok, 802.11 szabványok, sávok és csatornák</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · <sub>nincs lab</sub> | **[56 · Wireless Architectures](days/56-Wireless_Architectures/README.md)**<br><sub>🔀 802.11 keretek, AP architektúrák, WLC, CAPWAP</sub><br><sub>`●●○` közepes · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[57 · Wireless Security](days/57-Wireless_Security/README.md)**<br><sub>🔒 WPA, WPA2, WPA3, hitelesítés és titkosítás</sub><br><sub>`●●○` közepes · ⏱ 45 perc</sub> · <sub>nincs lab</sub> |
| **[58 · Wireless Configuration](days/58-Wireless_Configuration/README.md)**<br><sub>🔀 WLAN beállítása WLC grafikus felületén</sub><br><sub>`●●○` közepes · ⏱ 1 óra</sub> · [🧪 Lab](days/58-Wireless_Configuration/lab/LAB.md) |  |  |

#### 9. Automatizálás és programozhatóság <sub>· Day 59–63</sub>

| | | |
|:--|:--|:--|
| **[59 · Intro to Network Automation + AI & ML](days/59-Network_Automation/README.md)**<br><sub>🤖 Automatizálás előnyei, síkok, SDN, AI és ML</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[60 · JSON, XML & YAML](days/60-JSON_XML_YAML/README.md)**<br><sub>🤖 Adatformátumok összevetése: JSON, XML, YAML</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[61 · REST APIs](days/61-REST_APIs/README.md)**<br><sub>🤖 REST API működése, CRUD, HTTP metódusok</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> |
| **[62 · Software-Defined Networking](days/62-Software_Defined_Networking/README.md)**<br><sub>🤖 SD-Access, fabric, Catalyst (DNA) Center</sub><br><sub>`●●○` közepes · ⏱ 45 perc</sub> · <sub>nincs lab</sub> | **[63 · Ansible, Puppet & Chef + IaC (Terraform)](days/63-Ansible_Puppet_Chef/README.md)**<br><sub>🤖 Konfigurációkezelés: Ansible, Puppet, Chef, Terraform</sub><br><sub>`●○○` könnyű · ⏱ 45 perc</sub> · <sub>nincs lab</sub> |  |

## 🎯 Vizsgatémakörök

Melyik nap melyik vizsgatémakörhöz tartozik a CCNA 200-301 v1.1 tematika szerint. Ismétléskor innen könnyű egy témát egyben átvenni.

| | Témakör | Súly | Napok |
|:-:|---|:-:|---|
| 🌐 | **1.0 Network Fundamentals**<br><sub>Hálózati alapok</sub> | 20% | [1](days/01-Network-Devices/README.md) · [2](days/02-Interfaces_and_Cables/README.md) · [3](days/03-OSI_Modell_TCP_IP/README.md) · [4](days/04-Intro_to_the_CLI/README.md) · [7](days/07-IPv4_Addressing_1/README.md) · [8](days/08-IPv4_Addressing_2/README.md) · [10](days/10-IPv4_Header/README.md) · [13](days/13-Subnetting_1/README.md) · [14](days/14-Subnetting_2/README.md) · [15](days/15-Subnetting_3_VLSM/README.md) · [30](days/30-TCP_UDP/README.md) · [31](days/31-IPv6_1/README.md) · [32](days/32-IPv6_2/README.md) · [33](days/33-IPv6_3/README.md) · [52](days/52-LAN_Architectures/README.md) · [53](days/53-WAN_Architectures/README.md) · [54](days/54-Virtualization_and_Cloud/README.md) · [55](days/55-Wireless_Fundamentals/README.md) |
| 🔀 | **2.0 Network Access**<br><sub>Hálózati hozzáférés</sub> | 20% | [5](days/05-Ethernet_LAN_Switching_1/README.md) · [6](days/06-Ethernet_LAN_Switching_2/README.md) · [9](days/09-Switch_Interfaces/README.md) · [16](days/16-VLANs_1/README.md) · [17](days/17-VLANs_2/README.md) · [18](days/18-VLANs_3/README.md) · [19](days/19-DTP_VTP/README.md) · [20](days/20-Spanning_Tree_Protocol_1/README.md) · [21](days/21-Spanning_Tree_Protocol_2/README.md) · [22](days/22-Rapid_Spanning_Tree_Protocol/README.md) · [23](days/23-EtherChannel/README.md) · [36](days/36-CDP_LLDP/README.md) · [56](days/56-Wireless_Architectures/README.md) · [58](days/58-Wireless_Configuration/README.md) |
| 🧭 | **3.0 IP Connectivity**<br><sub>IP-összeköttetés (routing)</sub> | 25% | [11](days/11-Routing_Fundamentals/README.md) · [12](days/12-Life_of_a_Packet/README.md) · [24](days/24-Dynamic_Routing/README.md) · [25](days/25-RIP_EIGRP/README.md) · [26](days/26-OSPF_1/README.md) · [27](days/27-OSPF_2/README.md) · [28](days/28-OSPF_3/README.md) · [29](days/29-First_Hop_Redundancy_Protocols/README.md) |
| 🛠️ | **4.0 IP Services**<br><sub>IP-szolgáltatások</sub> | 10% | [37](days/37-NTP/README.md) · [38](days/38-DNS/README.md) · [39](days/39-DHCP/README.md) · [40](days/40-SNMP/README.md) · [41](days/41-Syslog/README.md) · [42](days/42-SSH/README.md) · [43](days/43-FTP_TFTP/README.md) · [44](days/44-NAT_1/README.md) · [45](days/45-NAT_2/README.md) · [46](days/46-QoS_1/README.md) · [47](days/47-QoS_2/README.md) |
| 🔒 | **5.0 Security Fundamentals**<br><sub>Biztonsági alapok</sub> | 15% | [34](days/34-Standard_ACLs/README.md) · [35](days/35-Extended_ACLs/README.md) · [48](days/48-Security_Fundamentals/README.md) · [49](days/49-Port_Security/README.md) · [50](days/50-DHCP_Snooping/README.md) · [51](days/51-Dynamic_ARP_Inspection/README.md) · [57](days/57-Wireless_Security/README.md) |
| 🤖 | **6.0 Automation and Programmability**<br><sub>Automatizálás</sub> | 10% | [59](days/59-Network_Automation/README.md) · [60](days/60-JSON_XML_YAML/README.md) · [61](days/61-REST_APIs/README.md) · [62](days/62-Software_Defined_Networking/README.md) · [63](days/63-Ansible_Puppet_Chef/README.md) |

## 💡 Vizsgatippek

- **A subnetting legyen reflex.** A vizsgán nincs idő hosszan számolni: a [Day 13–15](days/13-Subnetting_1/README.md) módszereit gyakorold, amíg fejben, másodpercek alatt megy.
- **Gépeld, ne másold.** A labokban minden parancsot kézzel írj be, így rögzül a szintaxis. Elakadásnál jön jól a [parancs-puska](CHEATSHEET.md).
- **Tudd olvasni a `show` kimeneteket.** Sok kérdés egy `show ip route`, `show interfaces trunk` vagy `show spanning-tree` kimenetre épül.
- **Ismételj rendszeresen.** A napok végén lévő Quiz és összefoglaló táblázat pár nappal később is jó gyors ismétlés, mellé jól jönnek a flashcardok (pl. Anki).
- **Írj gyakorló vizsgát.** A végén legalább egy teljes, időre írt próbavizsga sokat segít az időbeosztásban.
- **A vizsgán nincs visszalépés.** Egy kérdésre adott válasz után nem lehet visszamenni, ezért ne ragadj le, és figyelj az időre.

> [!IMPORTANT]
> **Új vizsgaverzió:** a Cisco bejelentette a **CCNA v2.0**-t (új témakörök, köztük AI és hálózatüzemeltetés). A v1.1 vizsga **2027. február 2-ig** tehető le, **2027. február 3-tól** csak a v2.0 érhető el. A kurzus és ez a jegyzet a v1.1-re épül, az alapok nagy része mindkettőben közös. Részletek: [CCNA v2.0 Exam Topics (Cisco, PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)

## 🔗 Hasznos források

| Forrás | Mire jó |
|---|---|
| [Jeremy's IT Lab – YouTube](https://www.youtube.com/@JeremysITLab) | A kurzus videói, erre épül minden nap |
| [Cisco NetAcad](https://www.netacad.com/) | Packet Tracer letöltése (ingyenes regisztrációval) |
| [CCNA v2.0 Exam Topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf) | A hivatalos új vizsgatematika |
| [Cisco Learning Network](https://learningnetwork.cisco.com/) | Hivatalos vizsgainfók, közösség |
| [Parancs-puska](CHEATSHEET.md) | A jegyzetek Cisco IOS parancsai témakörönként |

## 🗂️ Felépítés

```
Road_to_CCNA_HUN/
├── README.md                  ← ez az oldal
├── CHEATSHEET.md              ← parancs-puska
├── assets/                    ← képek (banner)
├── LICENSE
└── days/
    ├── 01-Network-Devices/
    │   ├── README.md          ← a nap jegyzete
    │   └── lab/
    │       ├── LAB.md         ← lab feladat, megoldás, ellenőrzés
    │       └── *.pkt          ← Packet Tracer fájl
    ├── 02-Interfaces_and_Cables/
    ├── ...
    └── 63-Ansible_Puppet_Chef/
```

Minden nap külön mappában van a `days/` mappán belül, a mappa `README.md` fájlja a nap jegyzete. A GitHub a mappát megnyitva automatikusan megjeleníti. Ha a naphoz lab is tartozik, az a `lab/` almappában van.

## 🤝 Hozzájárulás

Hibát találtál, vagy van ötleted? Nyiss egy [Issue-t](../../issues)! ⭐ Ha hasznos volt, egy csillaggal sokat segítesz.

## 📄 Licenc

[MIT](LICENSE) © Simon Riley

<div align="right"><a href="#top">⬆️ Vissza a tetejére</a></div>

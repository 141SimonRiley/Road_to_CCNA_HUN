<a id="top"></a>

<div align="center">

# 🛣️ Road to CCNA

**Magyar nyelvű CCNA (200-301) jegyzetek, ábrák és Packet Tracer labok**<br>
a [Jeremy's IT Lab](https://www.youtube.com/@JeremysITLab) ingyenes CCNA kurzusára felépítve, Day 1-től Day 63-ig.

![CCNA 200-301](https://img.shields.io/badge/Cisco-CCNA%20200--301-1BA0D7?logo=cisco&logoColor=white) ![Nyelv: magyar](https://img.shields.io/badge/nyelv-magyar-CE2939) ![Jegyzetek](https://img.shields.io/badge/jegyzetek-30%2F63-2ea44f) ![Labok](https://img.shields.io/badge/labok-23%2F50-8957e5) ![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-.pkt-049fd9) ![Licenc: MIT](https://img.shields.io/badge/licenc-MIT-blue) ![Utolsó commit](https://img.shields.io/github/last-commit/141SimonRiley/road-to-ccna?label=friss%C3%ADtve)

[Haladás](#-haladás) · [Hogyan használd](#-hogyan-használd) · [Tartalom](#-tartalom) · [Felépítés](#️-felépítés) · [Források](#-hasznos-források)

</div>

> [!NOTE]
> A jegyzetek a saját szavaimmal készültek, tanulási segédletként. Nem helyettesítik az eredeti kurzust, nézd meg mellé a videókat is!

## 🎯 Kinek szól?

- Akik a **Cisco CCNA** vizsgára készülnek
- Akik **Jeremy's IT Lab** kurzusával haladnak, és kell mellé egy tömör, rendszerezett jegyzet.
- Akik a szeretnék a hálózati ismereteiket bővíteni.

## 📊 Haladás

**Állapot:** 🚧 Folyamatban · **30 / 63** jegyzet kész (48%) · **23 / 50** lab kész (46%)

```text
Jegyzetek  ██████████░░░░░░░░░░   48%   30/63
Labok      █████████░░░░░░░░░░░   46%   23/50
```

Témakörönként, a CCNA 200-301 v1.1 vizsgatematika (blueprint) szerint (a napok listája lent, a [Tartalom](#-tartalom) részben):

| | Témakör | Vizsgasúly | Jegyzet | Lab | Haladás |
|:-:|---|:-:|:-:|:-:|---|
| 🌐 | 1.0 Network Fundamentals | 20% | 11/18 | 6/13 | `██████░░░░` 61% |
| 🔀 | 2.0 Network Access | 20% | 11/14 | 10/12 | `████████░░` 79% |
| 🧭 | 3.0 IP Connectivity | 25% | 8/8 | 7/8 | `██████████` 100% |
| 🛠️ | 4.0 IP Services | 10% | 0/11 | 0/11 | `░░░░░░░░░░` 0% |
| 🔒 | 5.0 Security Fundamentals | 15% | 0/7 | 0/6 | `░░░░░░░░░░` 0% |
| 🤖 | 6.0 Automation and Programmability | 10% | 0/5 | ➖ | `░░░░░░░░░░` 0% |

> [!IMPORTANT]
> **Új vizsgaverzió:** a Cisco bejelentette a **CCNA v2.0**-t (új témakörök, köztük AI és hálózatüzemeltetés). A v1.1 vizsga **2027. február 2-ig** tehető le, **2027. február 3-tól** csak a v2.0 érhető el. A kurzus és ez a jegyzet a v1.1-re épül, az alapok nagy része mindkettőben közös. Részletek: [CCNA v2.0 Exam Topics (Cisco, PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf)

## 🚀 Hogyan használd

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

## 📚 Tartalom

A napok a kurzus sorrendjében követik egymást, érdemes így, sorban haladni. A **Témakör** oszlop mutatja, hogy az adott nap a CCNA vizsgatematika melyik fő részéhez tartozik:

🌐 Alapok (Network Fundamentals) · 🔀 Hozzáférés (Network Access) · 🧭 Routing (IP Connectivity) · 🛠️ Szolgáltatások (IP Services) · 🔒 Biztonság (Security Fundamentals) · 🤖 Automatizálás (Automation and Programmability)

| Nap | Téma | Témakör | Jegyzet | Lab |
|---|---|---|:---:|:---:|
| Day 1 | [Network Devices – Hálózati eszközök](days/01-Network-Devices/README.md) | 🌐 Alapok | ✅ | [✅](days/01-Network-Devices/lab/LAB.md) |
| Day 2 | [Interfaces and Cables – Interfészek és kábelek](days/02-Interfaces_and_Cables/README.md) | 🌐 Alapok | ✅ | [✅](days/02-Interfaces_and_Cables/lab/LAB.md) |
| Day 3 | [OSI Model & TCP/IP Suite – OSI modell és TCP/IP](days/03-OSI_Modell_TCP_IP/README.md) | 🌐 Alapok | ✅ | [✅](days/03-OSI_Modell_TCP_IP/lab/LAB.md) |
| Day 4 | [Intro to the CLI – Bevezetés a parancssori felületbe](days/04-Intro_to_the_CLI/README.md) | 🌐 Alapok | ✅ | [✅](days/04-Intro_to_the_CLI/lab/LAB.md) |
| Day 5 | [Ethernet LAN Switching (Part 1) – Ethernet LAN-kapcsolás 1.](days/05-Ethernet_LAN_Switching_1/README.md) | 🔀 Hozzáférés | ✅ | ➖ |
| Day 6 | [Ethernet LAN Switching (Part 2) – Ethernet LAN-kapcsolás 2.](days/06-Ethernet_LAN_Switching_2/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/06-Ethernet_LAN_Switching_2/lab/LAB.md) |
| Day 7 | [IPv4 Addressing (Part 1) – IPv4-címzés 1.](days/07-IPv4_Addressing_1/README.md) | 🌐 Alapok | ✅ | ➖ |
| Day 8 | [IPv4 Addressing (Part 2) – IPv4-címzés 2.](days/08-IPv4_Addressing_2/README.md) | 🌐 Alapok | ✅ | [✅](days/08-IPv4_Addressing_2/lab/LAB.md) |
| Day 9 | [Switch Interfaces – Switch interfészek](days/09-Switch_Interfaces/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/09-Switch_Interfaces/lab/LAB.md) |
| Day 10 | [The IPv4 Header – Az IPv4-fejléc](days/10-IPv4_Header/README.md) | 🌐 Alapok | ✅ | ➖ |
| Day 11 | [Routing Fundamentals & Static Routing – Útválasztási alapok és statikus routing](days/11-Routing_Fundamentals/README.md) | 🧭 Routing | ✅ | [✅](days/11-Routing_Fundamentals/lab/LAB.md) |
| Day 12 | [The Life of a Packet – Egy csomag útja](days/12-Life_of_a_Packet/README.md) | 🧭 Routing | ✅ | [✅](days/12-Life_of_a_Packet/lab/LAB.md) |
| Day 13 | [Subnetting (Part 1) – Alhálózatokra bontás 1.](days/13-Subnetting_1/README.md) | 🌐 Alapok | ✅ | ➖ |
| Day 14 | [Subnetting (Part 2) – Alhálózatokra bontás 2.](days/14-Subnetting_2/README.md) | 🌐 Alapok | ✅ | ➖ |
| Day 15 | [Subnetting (Part 3 – VLSM) – Alhálózatokra bontás 3. – VLSM](days/15-Subnetting_3_VLSM/README.md) | 🌐 Alapok | ✅ | [✅](days/15-Subnetting_3_VLSM/lab/LAB.md) |
| Day 16 | [VLANs (Part 1) – VLAN-ok 1.](days/16-VLANs_1/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/16-VLANs_1/lab/LAB.md) |
| Day 17 | [VLANs (Part 2) – VLAN-ok 2.](days/17-VLANs_2/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/17-VLANs_2/lab/LAB.md) |
| Day 18 | [VLANs (Part 3) – VLAN-ok 3.](days/18-VLANs_3/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/18-VLANs_3/lab/LAB.md) |
| Day 19 | [DTP / VTP – DTP és VTP](days/19-DTP_VTP/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/19-DTP_VTP/lab/LAB.md) |
| Day 20 | [Spanning Tree Protocol (Part 1) – Feszítőfa-protokoll 1.](days/20-Spanning_Tree_Protocol_1/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/20-Spanning_Tree_Protocol_1/lab/LAB.md) |
| Day 21 | [Spanning Tree Protocol (Part 2) + STP Toolkit – Feszítőfa-protokoll 2. és STP-eszköztár](days/21-Spanning_Tree_Protocol_2/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/21-Spanning_Tree_Protocol_2/lab/LAB.md) |
| Day 22 | [Rapid Spanning Tree Protocol – Gyors feszítőfa-protokoll](days/22-Rapid_Spanning_Tree_Protocol/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/22-Rapid_Spanning_Tree_Protocol/lab/LAB.md) |
| Day 23 | [EtherChannel – Portösszevonás](days/23-EtherChannel/README.md) | 🔀 Hozzáférés | ✅ | [✅](days/23-EtherChannel/lab/LAB.md) |
| Day 24 | [Dynamic Routing – Dinamikus routing](days/24-Dynamic_Routing/README.md) | 🧭 Routing | ✅ | [✅](days/24-Dynamic_Routing/lab/LAB.md) |
| Day 25 | [RIP & EIGRP – RIP és EIGRP](days/25-RIP_EIGRP/README.md) | 🧭 Routing | ✅ | [✅](days/25-RIP_EIGRP/lab/LAB.md) |
| Day 26 | [OSPF (Part 1) – OSPF 1.](days/26-OSPF_1/README.md) | 🧭 Routing | ✅ | [✅](days/26-OSPF_1/lab/LAB.md) |
| Day 27 | [OSPF (Part 2) – OSPF 2.](days/27-OSPF_2/README.md) | 🧭 Routing | ✅ | [✅](days/27-OSPF_2/lab/LAB.md) |
| Day 28 | [OSPF (Part 3) – OSPF 3.](days/28-OSPF_3/README.md) | 🧭 Routing | ✅ | [✅](days/28-OSPF_3/lab/LAB.md) |
| Day 29 | [First Hop Redundancy Protocols – Átjáró-redundancia protokollok](days/29-First_Hop_Redundancy_Protocols/README.md) | 🧭 Routing | ✅ | 🔜 |
| Day 30 | [TCP & UDP – TCP és UDP](days/30-TCP_UDP/README.md) | 🌐 Alapok | ✅ | 🔜 |
| Day 31 | [IPv6 (Part 1) – IPv6 1.](days/31-IPv6_1/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 32 | [IPv6 (Part 2) – IPv6 2.](days/32-IPv6_2/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 33 | [IPv6 (Part 3) – IPv6 3.](days/33-IPv6_3/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 34 | [Standard ACLs – Standard hozzáférési listák](days/34-Standard_ACLs/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 35 | [Extended ACLs – Kiterjesztett hozzáférési listák](days/35-Extended_ACLs/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 36 | [CDP & LLDP – CDP és LLDP](days/36-CDP_LLDP/README.md) | 🔀 Hozzáférés | 🔜 | 🔜 |
| Day 37 | [NTP – Időszinkronizálás](days/37-NTP/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 38 | [DNS – Névfeloldás](days/38-DNS/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 39 | [DHCP – Dinamikus címkiosztás](days/39-DHCP/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 40 | [SNMP – Hálózatfelügyelet](days/40-SNMP/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 41 | [Syslog – Naplózás](days/41-Syslog/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 42 | [SSH – Biztonságos távoli elérés](days/42-SSH/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 43 | [FTP & TFTP – Fájlátvitel](days/43-FTP_TFTP/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 44 | [NAT (Part 1) – Címfordítás 1.](days/44-NAT_1/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 45 | [NAT (Part 2) – Címfordítás 2.](days/45-NAT_2/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 46 | [QoS (Part 1) – Szolgáltatásminőség 1. (Voice VLAN)](days/46-QoS_1/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 47 | [QoS (Part 2) – Szolgáltatásminőség 2.](days/47-QoS_2/README.md) | 🛠️ Szolgáltatások | 🔜 | 🔜 |
| Day 48 | [Security Fundamentals – Biztonsági alapok](days/48-Security_Fundamentals/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 49 | [Port Security – Portbiztonság](days/49-Port_Security/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 50 | [DHCP Snooping – DHCP Snooping](days/50-DHCP_Snooping/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 51 | [Dynamic ARP Inspection – Dinamikus ARP-ellenőrzés](days/51-Dynamic_ARP_Inspection/README.md) | 🔒 Biztonság | 🔜 | 🔜 |
| Day 52 | [LAN Architectures – LAN-architektúrák](days/52-LAN_Architectures/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 53 | [WAN Architectures – WAN-architektúrák](days/53-WAN_Architectures/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 54 | [Virtualization & Cloud – Virtualizáció és felhő](days/54-Virtualization_and_Cloud/README.md) | 🌐 Alapok | 🔜 | 🔜 |
| Day 55 | [Wireless Fundamentals – Vezeték nélküli alapok](days/55-Wireless_Fundamentals/README.md) | 🌐 Alapok | 🔜 | ➖ |
| Day 56 | [Wireless Architectures – Vezeték nélküli architektúrák](days/56-Wireless_Architectures/README.md) | 🔀 Hozzáférés | 🔜 | ➖ |
| Day 57 | [Wireless Security – Vezeték nélküli biztonság](days/57-Wireless_Security/README.md) | 🔒 Biztonság | 🔜 | ➖ |
| Day 58 | [Wireless Configuration – Vezeték nélküli konfiguráció](days/58-Wireless_Configuration/README.md) | 🔀 Hozzáférés | 🔜 | 🔜 |
| Day 59 | [Intro to Network Automation – Bevezetés a hálózatautomatizálásba](days/59-Network_Automation/README.md) | 🤖 Automatizálás | 🔜 | ➖ |
| Day 60 | [JSON, XML & YAML – Adatformátumok](days/60-JSON_XML_YAML/README.md) | 🤖 Automatizálás | 🔜 | ➖ |
| Day 61 | [REST APIs – REST API-k](days/61-REST_APIs/README.md) | 🤖 Automatizálás | 🔜 | ➖ |
| Day 62 | [Software-Defined Networking – Szoftveresen definiált hálózatok](days/62-Software_Defined_Networking/README.md) | 🤖 Automatizálás | 🔜 | ➖ |
| Day 63 | [Ansible, Puppet & Chef – Konfigurációkezelő eszközök](days/63-Ansible_Puppet_Chef/README.md) | 🤖 Automatizálás | 🔜 | ➖ |

**Jelmagyarázat:** ✅ kész · 🚧 folyamatban · 🔜 hamarosan · ➖ ehhez a naphoz nincs lab

## 🗂️ Felépítés

```
Road_to_CCNA_HUN/
├── README.md                  ← ez az oldal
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

Minden nap külön mappában van a `days/` mappán belül, a mappa `README.md` fájlja a nap jegyzete. A GitHub a mappát megnyitva automatikusan megjeleníti. Ha a naphoz lab is tartozik, az a `lab/` almappában van. A még el nem készült napok mappájában egy „🔜 Hamarosan” helykitöltő áll.

## 🔗 Hasznos források

- [Jeremy's IT Lab – YouTube csatorna](https://www.youtube.com/@JeremysITLab): a kurzus videói
- [Cisco NetAcad](https://www.netacad.com/): Packet Tracer letöltése
- [CCNA v2.0 Exam Topics (PDF)](https://learningcontent.cisco.com/documents/marketing/exam-topics/200-301_CCNA_v2.0_Exam_Topics_PDF.pdf): a hivatalos új vizsgatematika

## 🤝 Hozzájárulás

Hibát találtál, vagy van ötleted? Nyiss egy [Issue-t](../../issues)! ⭐ Ha hasznos volt, egy csillaggal sokat segítesz.

## 📄 Licenc

[MIT](LICENSE) © Simon Riley

<div align="right"><a href="#top">⬆️ Vissza a tetejére</a></div>

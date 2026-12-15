<a id="top"></a>

# 🧾 CCNA parancs-puska (Cisco IOS)

A 63 nap jegyzeteiben szereplő legfontosabb parancsok egy helyen, témakörönként. Minden blokknál ott a nap, ahol részletesen el van magyarázva.

> [!TIP]
> Az IOS-ben a parancsok rövidíthetők (`conf t`, `sh ip int br`, `no shut`), a `?` megmutatja a lehetséges folytatásokat. Konfigurációs módból a `do` előtaggal futtathatsz `show` parancsot.

**Prompt jelölések:** `R1>` user EXEC · `R1#` privileged EXEC · `R1(config)#` globális konfiguráció · `R1(config-if)#` interfész · `R1(config-router)#` routing protokoll · `R1(config-line)#` line

<details open>
<summary><b>Tartalom</b></summary>

| Alapok | Switching | Routing | Szolgáltatások | Biztonság |
|---|---|---|---|---|
| [CLI és mentés](#cli-alapok-és-mentés) | [MAC és ARP](#mac-cím-tábla-és-arp) | [Statikus routing](#statikus-routing) | [CDP / LLDP](#cdp-és-lldp) | [Eszközelérés, SSH](#eszközelérés-console-és-ssh) |
| [Interfészek](#interfészek) | [VLAN, trunk](#vlan-és-trunk) | [RIP / EIGRP](#rip-és-eigrp) | [NTP és idő](#ntp-és-idő) | [ACL](#acl) |
| [IOS fájlok](#ios-fájlok-ftp-és-tftp) | [Inter-VLAN routing](#inter-vlan-routing-roas-és-svi) | [OSPF](#ospf) | [DNS](#dns) | [Port Security](#port-security) |
| [Hibaelhárítás](#hibaelhárítás-gyorslista) | [DTP / VTP](#dtp-és-vtp) | [HSRP](#hsrp-fhrp) | [DHCP](#dhcp) | [DHCP Snooping](#dhcp-snooping) |
| | [STP / RSTP](#stp-és-rstp) | [IPv6](#ipv6) | [SNMP](#snmp) | [DAI](#dynamic-arp-inspection) |
| | [EtherChannel](#etherchannel) | [VRF](#vrf) | [Syslog](#syslog) | |
| | [Voice VLAN, PoE](#voice-vlan-és-poe) | | [NAT](#nat) | |

</details>

---

## Alapok

### CLI alapok és mentés
📖 [Day 4](days/04-Intro_to_the_CLI/README.md)

| Parancs | Mire jó |
|---|---|
| `enable` / `disable` | Belépés a privileged EXEC módba / vissza user EXEC-be |
| `configure terminal` | Globális konfigurációs mód |
| `exit` / `end` | Egy szinttel vissza / egyből vissza privileged EXEC-be |
| `hostname R1` | Eszköznév beállítása |
| `enable secret <jelszó>` | Titkosított (hash-elt) enable jelszó, ezt használd |
| `enable password <jelszó>` | Régi, titkosítatlan enable jelszó (a `secret` felülírja) |
| `service password-encryption` | A sima szöveges jelszavak gyenge titkosítása a konfigban |
| `show running-config` / `show startup-config` | Futó (RAM) / mentett (NVRAM) konfiguráció |
| `copy running-config startup-config` | Mentés (ugyanez: `write` / `write memory`) |
| `do show ip interface brief` | `show` parancs futtatása konfigurációs módból |
| `no <parancs>` | Egy beállítás visszavonása |

### Interfészek
📖 [Day 2](days/02-Interfaces_and_Cables/README.md) · [Day 8](days/08-IPv4_Addressing_2/README.md) · [Day 9](days/09-Switch_Interfaces/README.md)

| Parancs | Mire jó |
|---|---|
| `interface g0/0` | Belépés egy interfész konfigurációjába |
| `interface range f0/5 - 12` | Több interfész egyszerre (`,`-vel több tartomány is) |
| `ip address 10.0.0.1 255.255.255.0` | IPv4-cím beállítása |
| `no shutdown` / `shutdown` | Interfész be- / kikapcsolása (routeren alapból le van tiltva) |
| `description ## to SW1 ##` | Leírás az interfészhez |
| `speed 100` · `duplex full` | Sebesség és duplex kézi beállítása |
| `default interface g0/1` | Interfész visszaállítása gyári állapotra |
| `show ip interface brief` | Interfészek, IP-címek, állapot (status/protocol) röviden |
| `show interfaces status` | Switch portok: állapot, VLAN, duplex, sebesség |
| `show interfaces g0/0` | Részletes állapot, hibaszámlálók |
| `show interfaces description` | Interfészek leírásai |

### IOS fájlok, FTP és TFTP
📖 [Day 43](days/43-FTP_TFTP/README.md)

| Parancs | Mire jó |
|---|---|
| `show version` · `show flash` · `show file systems` | IOS verzió, flash tartalma, fájlrendszerek |
| `copy tftp: flash:` | IOS-kép letöltése TFTP-szerverről |
| `ip ftp username cisco` · `ip ftp password cisco` | FTP hitelesítési adatok |
| `copy ftp: flash:` | IOS-kép letöltése FTP-szerverről |
| `boot system flash:<fájl.bin>` | Melyik IOS-képről induljon az eszköz |
| `reload` | Újraindítás |
| `delete flash:<fájl.bin>` | Régi kép törlése |

---

## Switching

### MAC-cím tábla és ARP
📖 [Day 5](days/05-Ethernet_LAN_Switching_1/README.md) · [Day 6](days/06-Ethernet_LAN_Switching_2/README.md)

| Parancs | Mire jó |
|---|---|
| `show mac address-table [dynamic]` | Megtanult MAC-címek |
| `show mac address-table interface g0/1` | Egy port mögötti MAC-címek |
| `clear mac address-table dynamic [interface g0/1]` | Dinamikus bejegyzések törlése |
| `show arp` / `show ip arp` | ARP-tábla (IP ↔ MAC) |

### VLAN és trunk
📖 [Day 16](days/16-VLANs_1/README.md) · [Day 17](days/17-VLANs_2/README.md) · [Day 18](days/18-VLANs_3/README.md)

| Parancs | Mire jó |
|---|---|
| `vlan 10` · `name ENGINEERING` | VLAN létrehozása és elnevezése |
| `switchport mode access` · `switchport access vlan 10` | Access port egy VLAN-ba |
| `switchport trunk encapsulation dot1q` | 802.1Q beállítása (csak ahol ISL is választható) |
| `switchport mode trunk` | Trunk port |
| `switchport trunk allowed vlan 10,30` | Engedélyezett VLAN-ok (`add` / `remove` / `except` / `none`) |
| `switchport trunk native vlan 1001` | Native VLAN (mindkét végén egyezzen) |
| `show vlan brief` | VLAN-ok és access portjaik |
| `show interfaces trunk` | Trunkök, engedélyezett és aktív VLAN-ok, native VLAN |

### Inter-VLAN routing (ROAS és SVI)
📖 [Day 17](days/17-VLANs_2/README.md) · [Day 18](days/18-VLANs_3/README.md)

| Parancs | Mire jó |
|---|---|
| `interface g0/0.10` · `encapsulation dot1q 10` | ROAS: alinterfész VLAN 10-hez |
| `encapsulation dot1q 10 native` | Alinterfész a native VLAN-hoz |
| `ip routing` | Routing bekapcsolása multilayer switchen |
| `interface vlan10` · `ip address …` · `no shutdown` | SVI: a VLAN default gatewayje a switchen |
| `no switchport` | Switchport átállítása routed portra |

### DTP és VTP
📖 [Day 19](days/19-DTP_VTP/README.md)

| Parancs | Mire jó |
|---|---|
| `switchport mode dynamic desirable` / `auto` | DTP: aktívan / passzívan tárgyal trunkről |
| `switchport nonegotiate` | DTP kikapcsolása (ajánlott) |
| `show interfaces g0/0 switchport` | Adminisztratív és működési mód, DTP állapot |
| `vtp domain cisco` · `vtp mode {server\|client\|transparent}` · `vtp version 2` | VTP beállítások |
| `show vtp status` | VTP domain, mód, revision number |

### STP és RSTP
📖 [Day 20](days/20-Spanning_Tree_Protocol_1/README.md) · [Day 21](days/21-Spanning_Tree_Protocol_2/README.md) · [Day 22](days/22-Rapid_Spanning_Tree_Protocol/README.md)

| Parancs | Mire jó |
|---|---|
| `spanning-tree mode rapid-pvst` | Rapid PVST+ bekapcsolása |
| `spanning-tree vlan 10 root primary` / `secondary` | Root bridge / tartalék root kijelölése |
| `spanning-tree vlan 1 priority 4096` | Bridge priority kézzel (4096 többszöröse) |
| `spanning-tree vlan 1 cost 200` · `port-priority 64` | Port költség / port priority (interfészen) |
| `spanning-tree portfast` | PortFast végponti porton |
| `spanning-tree portfast default` | PortFast minden access porton |
| `spanning-tree bpduguard enable` | BPDU Guard porton |
| `spanning-tree portfast bpduguard default` | BPDU Guard minden PortFast porton |
| `spanning-tree guard root` · `spanning-tree guard loop` | Root Guard / Loop Guard |
| `errdisable recovery cause bpduguard` · `errdisable recovery interval 180` | Automatikus visszaállás err-disabled állapotból |
| `show spanning-tree [vlan 1]` | Root, port szerepek és állapotok |

### EtherChannel
📖 [Day 23](days/23-EtherChannel/README.md)

| Parancs | Mire jó |
|---|---|
| `channel-group 1 mode active` / `passive` | LACP |
| `channel-group 1 mode desirable` / `auto` | PAgP (Cisco) |
| `channel-group 1 mode on` | Statikus, tárgyalás nélkül |
| `interface port-channel 1` | A logikai interfész (ide jön a trunk / IP beállítás) |
| `port-channel load-balance src-dst-mac` | Terheléselosztás módja |
| `show etherchannel summary` | Csatornák és tagportok állapota |
| `show etherchannel load-balance` | Aktuális terheléselosztás |

### Voice VLAN és PoE
📖 [Day 46](days/46-QoS_1/README.md)

| Parancs | Mire jó |
|---|---|
| `switchport voice vlan 11` | Voice VLAN az IP-telefonnak |
| `power inline police [action log]` | PoE túlfogyasztás figyelése |
| `show power inline police` | PoE rendőrzés állapota |

---

## Routing

### Statikus routing
📖 [Day 11](days/11-Routing_Fundamentals/README.md) · [Day 24](days/24-Dynamic_Routing/README.md)

| Parancs | Mire jó |
|---|---|
| `ip route 192.168.4.0 255.255.255.0 192.168.12.2` | Statikus útvonal next-hop címmel |
| `ip route 192.168.4.0 255.255.255.0 g0/0` | Statikus útvonal kimenő interfésszel |
| `ip route 0.0.0.0 0.0.0.0 203.0.113.1` | Default route |
| `ip route 10.0.0.0 255.255.255.0 203.0.113.2 111` | Floating static route (magasabb AD) |
| `show ip route` | Routing tábla |

### RIP és EIGRP
📖 [Day 25](days/25-RIP_EIGRP/README.md)

| Parancs | Mire jó |
|---|---|
| `router rip` · `version 2` · `no auto-summary` | RIPv2 |
| `router eigrp 100` | EIGRP (az AS számnak egyeznie kell) |
| `network 172.16.1.0 0.0.0.15` | Interfészek bevonása (wildcard maszkkal) |
| `passive-interface g2/0` | Nem küld hello-t, de a hálózatot hirdeti |
| `default-information originate` | Default route hirdetése |
| `show ip protocols` | Futó routing protokollok beállításai |

### OSPF
📖 [Day 26](days/26-OSPF_1/README.md) · [Day 27](days/27-OSPF_2/README.md) · [Day 28](days/28-OSPF_3/README.md)

| Parancs | Mire jó |
|---|---|
| `router ospf 1` | OSPF folyamat (a process ID helyi) |
| `network 10.0.12.0 0.0.0.3 area 0` | Interfészek bevonása wildcarddal |
| `ip ospf 1 area 0` | OSPF közvetlenül az interfészen |
| `router-id 1.1.1.1` · `clear ip ospf process` | Router ID kézzel, majd újraindítás |
| `passive-interface default` · `no passive-interface g0/0` | Minden passzív, csak ahol szomszéd kell, ott nem |
| `auto-cost reference-bandwidth 100000` | Referencia sávszélesség (Mbps) |
| `ip ospf cost 100` · `bandwidth 1000000` | Költség kézzel / sávszélesség (kbps) |
| `ip ospf priority 255` | DR/BDR választás befolyásolása (0 = sosem DR) |
| `ip ospf network point-to-point` | Hálózattípus (nincs DR/BDR) |
| `ip ospf hello-interval 5` · `ip ospf dead-interval 20` | Időzítők (a szomszédoknál egyezzenek) |
| `show ip ospf neighbor` | Szomszédok és állapotuk (FULL, 2-WAY) |
| `show ip ospf interface [brief]` | OSPF interfészek, költség, DR/BDR |
| `show ip ospf database` | LSDB |

### HSRP (FHRP)
📖 [Day 29](days/29-First_Hop_Redundancy_Protocols/README.md)

| Parancs | Mire jó |
|---|---|
| `standby version 2` | HSRPv2 |
| `standby 1 ip 172.16.0.254` | Virtuális IP (a hostok default gatewayje) |
| `standby 1 priority 200` · `standby 1 preempt` | Active router kijelölése és visszavétel |
| `show standby [brief]` | HSRP állapot |

### IPv6
📖 [Day 31](days/31-IPv6_1/README.md) · [Day 32](days/32-IPv6_2/README.md) · [Day 33](days/33-IPv6_3/README.md)

| Parancs | Mire jó |
|---|---|
| `ipv6 unicast-routing` | IPv6 routing bekapcsolása |
| `ipv6 address 2001:db8::1/64` | Global unicast cím |
| `ipv6 address 2001:db8::/64 eui-64` | Cím EUI-64 interfészazonosítóval |
| `ipv6 address fe80::1 link-local` · `ipv6 enable` | Link-local cím kézzel / automatikusan |
| `ipv6 address autoconfig` | SLAAC |
| `ipv6 route 2001:db8:3::/64 g0/0 fe80::2` | Statikus IPv6 route (link-local next-hopnál kell az interfész) |
| `show ipv6 interface brief` · `show ipv6 route` · `show ipv6 neighbor` | Ellenőrzés |

### VRF
📖 [Day 54](days/54-Virtualization_and_Cloud/README.md)

| Parancs | Mire jó |
|---|---|
| `ip vrf CUSTOMER1` | VRF létrehozása |
| `ip vrf forwarding CUSTOMER1` | Interfész a VRF-be (utána újra kell adni az IP-t) |
| `show ip route vrf CUSTOMER1` · `ping vrf CUSTOMER1 <ip>` | Ellenőrzés a VRF-en belül |

---

## Szolgáltatások

### CDP és LLDP
📖 [Day 36](days/36-CDP_LLDP/README.md)

| Parancs | Mire jó |
|---|---|
| `show cdp neighbors [detail]` | Szomszédos Cisco eszközök (detail: IP, IOS) |
| `cdp run` / `no cdp run` · `no cdp enable` | CDP globálisan / interfészen |
| `lldp run` · `lldp transmit` · `lldp receive` | LLDP bekapcsolása (alapból ki van kapcsolva) |
| `show lldp neighbors [detail]` | LLDP szomszédok |

### NTP és idő
📖 [Day 37](days/37-NTP/README.md)

| Parancs | Mire jó |
|---|---|
| `clock set 14:30:00 15 Dec 2026` | Óra kézi beállítása (privileged EXEC) |
| `clock timezone CET 1` | Időzóna |
| `ntp server <ip> [prefer]` | NTP szerver megadása |
| `ntp master [stratum]` | Az eszköz NTP szerver lesz |
| `ntp peer <ip>` | Szimmetrikus NTP |
| `ntp update-calendar` | A hardveres órát is frissíti |
| `ntp authenticate` · `ntp authentication-key 1 md5 <kulcs>` · `ntp trusted-key 1` | NTP hitelesítés |
| `show ntp associations` · `show ntp status` · `show clock detail` | Ellenőrzés |

### DNS
📖 [Day 38](days/38-DNS/README.md)

| Parancs | Mire jó |
|---|---|
| `ip name-server 8.8.8.8 1.1.1.1` | DNS szerverek |
| `ip domain lookup` | DNS feloldás bekapcsolása |
| `ip domain name jeremysitlab.com` | Alapértelmezett domain |
| `ip dns server` · `ip host PC1 192.168.0.101` | A router DNS szerverként, kézi bejegyzés |
| `show hosts` | DNS gyorsítótár és kézi bejegyzések |

### DHCP
📖 [Day 39](days/39-DHCP/README.md)

| Parancs | Mire jó |
|---|---|
| `ip dhcp excluded-address 192.168.1.1 192.168.1.10` | Kiosztásból kihagyott címek |
| `ip dhcp pool LAB_POOL` | Pool létrehozása |
| `network 192.168.1.0 /24` · `default-router 192.168.1.1` · `dns-server 8.8.8.8` | Pool beállítások |
| `lease 0 5 30` | Bérleti idő (nap óra perc) |
| `ip helper-address 10.0.0.100` | DHCP relay (a kliensek felőli interfészen) |
| `ip address dhcp` | Az interfész DHCP kliens |
| `show ip dhcp binding` · `show ip dhcp pool` | Kiosztott címek, pool állapot |

### SNMP
📖 [Day 40](days/40-SNMP/README.md)

| Parancs | Mire jó |
|---|---|
| `snmp-server community <név> ro` / `rw` | Community string (csak olvas / ír is) |
| `snmp-server host 192.168.2.1 version 2c <community>` | Hova menjenek a trapek |
| `snmp-server enable traps snmp linkdown linkup` | Trapek bekapcsolása |
| `snmp-server contact` · `snmp-server location` | Leíró adatok |

### Syslog
📖 [Day 41](days/41-Syslog/README.md)

| Parancs | Mire jó |
|---|---|
| `logging console 6` · `logging monitor informational` | Szint a konzolra / VTY-ra |
| `logging buffered 8192 6` | Naplók a RAM-ban |
| `logging 192.168.1.100` · `logging trap debugging` | Külső syslog szerver és szint |
| `terminal monitor` | Naplók megjelenítése SSH/Telnet sessionben |
| `logging synchronous` | A naplók nem szakítják meg a gépelést (line alatt) |
| `service timestamps log datetime msec` · `service sequence-numbers` | Időbélyeg és sorszám |
| `show logging` | Naplók és beállítások |

### NAT
📖 [Day 44](days/44-NAT_1/README.md) · [Day 45](days/45-NAT_2/README.md)

| Parancs | Mire jó |
|---|---|
| `ip nat inside` / `ip nat outside` | Belső / külső interfész |
| `ip nat inside source static 192.168.0.167 100.0.0.1` | Static NAT |
| `access-list 1 permit 192.168.0.0 0.0.0.255` | Melyik belső címeket fordítsa |
| `ip nat pool POOL1 100.0.0.1 100.0.0.10 prefix-length 24` | Dinamikus NAT pool |
| `ip nat inside source list 1 pool POOL1 [overload]` | Dinamikus NAT / PAT poolból |
| `ip nat inside source list 1 interface g0/0 overload` | PAT a külső interfész címével |
| `show ip nat translations` · `show ip nat statistics` | Fordítások, statisztika |
| `clear ip nat translation *` | Dinamikus fordítások törlése |

---

## Biztonság

### Eszközelérés: console és SSH
📖 [Day 4](days/04-Intro_to_the_CLI/README.md) · [Day 42](days/42-SSH/README.md)

| Parancs | Mire jó |
|---|---|
| `line console 0` · `password ccna` · `login` | Console jelszó |
| `username jeremy secret ccna` · `login local` | Helyi felhasználó használata |
| `exec-timeout 5 0` | Kiléptetés 5 perc tétlenség után |
| `interface vlan 1` · `ip address …` · `ip default-gateway …` | Switch menedzsment IP és gateway |
| `ip domain name jeremysitlab.com` | SSH kulcshoz kell (hostname mellett) |
| `crypto key generate rsa modulus 2048` | RSA kulcs generálása |
| `ip ssh version 2` | Csak SSHv2 |
| `line vty 0 15` · `transport input ssh` | Csak SSH-val lehessen belépni |
| `access-class 1 in` | VTY elérés korlátozása ACL-lel |
| `show ip ssh` | SSH állapot |

### ACL
📖 [Day 34](days/34-Standard_ACLs/README.md) · [Day 35](days/35-Extended_ACLs/README.md)

| Parancs | Mire jó |
|---|---|
| `access-list 1 deny 192.168.2.0 0.0.0.255` · `access-list 1 permit any` | Számozott standard ACL (1–99, 1300–1999) |
| `ip access-list standard BLOCK_SALES` | Nevesített standard ACL |
| `access-list 100 deny tcp 10.0.0.0 0.0.0.255 host 192.168.1.1 eq 80` | Számozott extended ACL (100–199, 2000–2699) |
| `ip access-list extended A_RULES` · `deny icmp … ` · `permit ip any any` | Nevesített extended ACL |
| `ip access-group A_RULES in` / `out` | ACL alkalmazása interfészen |
| `15 deny host 192.168.3.1` · `no 10` | Sor beszúrása / törlése sorszámmal |
| `ip access-list resequence 1 10 10` | Átszámozás |
| `show access-lists` · `show ip interface g0/1` | ACL-ek, találatok, hol van alkalmazva |

> Ökölszabály: a standard ACL a célhoz, az extended ACL a forráshoz közel kerüljön. Minden ACL végén ott egy rejtett `deny any`.

### Port Security
📖 [Day 49](days/49-Port_Security/README.md)

| Parancs | Mire jó |
|---|---|
| `switchport mode access` · `switchport port-security` | Port security bekapcsolása (access porton) |
| `switchport port-security maximum 2` | Engedélyezett MAC-címek száma |
| `switchport port-security violation {shutdown\|restrict\|protect}` | Mi történjen szabálysértéskor |
| `switchport port-security mac-address sticky` | Megtanult címek mentése a konfigba |
| `switchport port-security aging time 30` · `aging type inactivity` | Címek elévülése |
| `errdisable recovery cause psecure-violation` | Automatikus visszaállás |
| `show port-security [interface f0/1]` | Állapot, számlálók |

### DHCP Snooping
📖 [Day 50](days/50-DHCP_Snooping/README.md)

| Parancs | Mire jó |
|---|---|
| `ip dhcp snooping` · `ip dhcp snooping vlan 1` | Bekapcsolás globálisan és VLAN-ra |
| `ip dhcp snooping trust` | Megbízható port (a DHCP szerver felé) |
| `ip dhcp snooping limit rate 1` | DHCP üzenetek korlátozása |
| `no ip dhcp snooping information option` | Option 82 beszúrás kikapcsolása |
| `show ip dhcp snooping binding` | Binding tábla |

### Dynamic ARP Inspection
📖 [Day 51](days/51-Dynamic_ARP_Inspection/README.md)

| Parancs | Mire jó |
|---|---|
| `ip arp inspection vlan 1` | DAI bekapcsolása |
| `ip arp inspection trust` | Megbízható port |
| `ip arp inspection limit rate 25 burst interval 2` | ARP üzenetek korlátozása |
| `ip arp inspection validate dst-mac ip src-mac` | Extra ellenőrzések |
| `arp access-list ARP-ACL-1` · `ip arp inspection filter ARP-ACL-1 vlan 1` | Statikus IP-hez ARP ACL |
| `show ip arp inspection [interfaces]` | Állapot |

---

## Hibaelhárítás gyorslista

| Kérdés | Parancs |
|---|---|
| Fent van az interfész, jó az IP? | `show ip interface brief` |
| Hibák, duplex, sebesség? | `show interfaces g0/0` · `show interfaces status` |
| Melyik VLAN-ban van a port? | `show vlan brief` · `show interfaces g0/1 switchport` |
| Átmennek a VLAN-ok a trunkön? | `show interfaces trunk` |
| Blokkol valamit az STP? | `show spanning-tree vlan 10` |
| Van útvonal a célhoz? | `show ip route` · `show ip route 10.1.1.1` |
| Megvannak az OSPF szomszédok? | `show ip ospf neighbor` |
| Ki a szomszéd ezen a porton? | `show cdp neighbors detail` |
| Szűri egy ACL? | `show access-lists` · `show ip interface g0/1 \| include access list` |
| Fordít a NAT? | `show ip nat translations` |
| Kap címet a kliens? | `show ip dhcp binding` |
| Működik az elérés? | `ping` · `traceroute` |

<div align="right"><a href="#top">⬆️ Vissza a tetejére</a> · <a href="README.md">🏠 Főoldal</a></div>

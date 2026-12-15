# Day 51 Lab – Dynamic ARP Inspection (dinamikus ARP-ellenőrzés)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 51 – Dynamic ARP Inspection](../README.md) |
| **Lab fájl** | [`Day51_Lab_Dynamic_ARP_Inspection.pkt`](Day51_Lab_Dynamic_ARP_Inspection.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | DHCP szerver és **DHCP snooping** beállítása, majd a rá épülő **DAI** bekapcsolása kiegészítő ellenőrzésekkel és trusted portokkal. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day51_Lab_Dynamic_ARP_Inspection.pkt`.
3. A topológia ugyanaz, mint a [Day 50 labban](../../50-DHCP_Snooping/lab/LAB.md). R1-en van egy **Loopback0 = 8.8.8.8**, ezt pingelheted teszteléshez.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1"] -- "F0/1" --- SW2["SW2"]
    PC2["PC2"] -- "F0/2" --- SW2
    PC3["PC3"] -- "F0/3" --- SW2
    SW2 -- "G0/1 ↔ G0/1" --- SW1["SW1"]
    SW1 -- "G0/2 ↔ G0/0" --- R1["R1<br/>192.168.1.1<br/>Lo0 8.8.8.8"]
```

---

## Feladat

1. Állítsd be R1-et **DHCP szervernek**.
   - Zárd ki a **192.168.1.1–192.168.1.9** tartományt.
   - Default gateway: R1.
2. Állíts be **DHCP snooping**-ot SW1-en és SW2-n.
3. Állíts be **DAI**-t SW1-en és SW2-n.
   - Kapcsold be az összes **kiegészítő ellenőrzést** (validation check).
   - A **routerek és switchek** felé néző portok legyenek trusted.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. DHCP szerver

```text
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)# ip dhcp pool LAN
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
```

### 2. DHCP snooping (a Day 50 tapasztalatával)

```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 1
SW1(config)# no ip dhcp snooping information option
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# ip dhcp snooping trust

SW2(config)# ip dhcp snooping
SW2(config)# ip dhcp snooping vlan 1
SW2(config)# no ip dhcp snooping information option
SW2(config)# interface g0/1
SW2(config-if)# ip dhcp snooping trust
```

A PC-k kérjenek címet (`ipconfig /renew`), hogy létrejöjjön a **binding tábla**: a DAI ebből dolgozik.

### 3. DAI

```text
SW1(config)# ip arp inspection vlan 1
SW1(config)# ip arp inspection validate src-mac dst-mac ip
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# ip arp inspection trust

SW2(config)# ip arp inspection vlan 1
SW2(config)# ip arp inspection validate src-mac dst-mac ip
SW2(config)# interface g0/1
SW2(config-if)# ip arp inspection trust
```

> A `validate` parancs **egy sorban** add meg mindhármat: egy újabb `validate` felülírja az előzőt.

| Ellenőrzés | Mit vizsgál |
|---|---|
| **src-mac** | Az Ethernet forrás-MAC = az ARP üzenet sender MAC mezője |
| **dst-mac** | Az Ethernet cél-MAC = az ARP válasz target MAC mezője |
| **ip** | Érvénytelen IP-címek (0.0.0.0, 255.255.255.255, multicast) kiszűrése |

### Teszt

```text
PC1> ping 8.8.8.8          ← működik (az ARP egyezik a binding táblával)
```

Ezután állíts be PC2-n **kézzel** egy statikus IP-t (pl. 192.168.1.50), és pingeld R1-et: az ARP kérését a DAI **eldobja**, mert nincs hozzá DHCP snooping bejegyzés.

```text
SW2# show ip arp inspection statistics
  Vlan  Forwarded  Dropped  DHCP Drops  ACL Drops
     1          x        y           y          0
```

> A statikus IP-s eszközökhöz **ARP ACL** készíthető (`arp access-list`, `ip arp inspection filter`).

</details>

---

## Ellenőrzés

```text
SW1# show ip arp inspection
SW2# show ip arp inspection interfaces
SW2# show ip dhcp snooping binding
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| A PC-k nem érik el egymást/R1-et | Van binding bejegyzésük? A switchek közti link trusted? |
| A DHCP sem működik | Option 82 (lásd Day 50) |

---

## Mit tanultam?

- A **DAI** az untrusted portokon érkező ARP üzeneteket a **DHCP snooping binding tábla** alapján ellenőrzi: véd az **ARP poisoning** (MITM) ellen.
- Trusted: switchek és routerek felé néző portok.
- `ip arp inspection validate src-mac dst-mac ip` – egy sorban.
- Rate limit: untrusted porton alapból 15 pps, túllépésnél err-disable.

> **Saját jegyzet:** hány ARP csomagot dobott el SW2 a statikus IP-s teszt után?

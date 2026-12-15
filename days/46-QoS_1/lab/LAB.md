# Day 46 Lab – Voice VLANs (hang VLAN)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 46 – QoS (Part 1)](../README.md) |
| **Lab fájl** | [`Day46_Lab_Voice_VLANs.pkt`](Day46_Lab_Voice_VLANs.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Data és **voice VLAN** beállítása az IP telefonok portjain, ROAS a router felé, majd a címkézett (tagged) és címkézetlen forgalom vizsgálata szimulációs módban. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day46_Lab_Voice_VLANs.pkt`.
3. A **telefonos beállítások** (CME, telephony-service, DHCP pool a telefonoknak) R1-en **előre konfigurálva** vannak, ezek nem CCNA-anyag. A PC-k a telefonok PC-portjára csatlakoznak.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.10.11"] --- PH1["PH1<br/>(2010)"]
    PC2["PC2<br/>192.168.10.12"] --- PH2["PH2<br/>(2020)"]
    PH1 -- "G1/0/2" --- SW1["SW1<br/>(3650)"]
    PH2 -- "G1/0/3" --- SW1
    SW1 -- "G1/0/1 ↔ F0/0<br/>trunk" --- R1["R1 (2811)<br/>VLAN10 .1 / VLAN20 .1"]
```

| VLAN | Szerep | Alhálózat | Gateway |
|---|---|---|---|
| 10 | Data (PC-k) | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Voice (telefonok) | 192.168.20.0/24 | 192.168.20.1 |

---

## Feladat

1. Tedd SW1 interfészeit a megfelelő VLAN-okba.
2. Állíts be **ROAS**-t (router on a stick) SW1 és R1 között.
3. Szimulációs módban pingeld PC2-t PC1-ről. Kap a forgalom VLAN-címkét?
4. Szimulációs módban hívd fel PH1-et PH2-ről. Kap a forgalom VLAN-címkét? (Hogy hogyan kell telefonálni, azt a videó mutatja meg.)

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. SW1 interfészek

```text
SW1(config)# vlan 10
SW1(config-vlan)# name DATA
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name VOICE

SW1(config)# interface range g1/0/2 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# switchport voice vlan 20

SW1(config)# interface g1/0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
```

> A **voice VLAN**-os port továbbra is **access** port: a PC forgalma címkézetlen (VLAN 10), a telefoné **802.1Q-címkés** (VLAN 20). A switch **CDP**-vel közli a telefonnal a voice VLAN számát.
> A 3650-24**PS** PoE-s, így áramot ad a telefonoknak.

```text
SW1# show interfaces g1/0/2 switchport
  Administrative Mode: static access
  Access Mode VLAN: 10 (DATA)
  Voice VLAN: 20 (VOICE)
```

### 2. ROAS R1-en

```text
R1(config)# interface f0/0
R1(config-if)# no shutdown
R1(config-if)# interface f0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# interface f0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```

Ezután a telefonok DHCP-vel IP-t kapnak (R1 VOICE pool), regisztrálnak a CME-be, és megkapják a hívószámukat (2010, 2020). Ez fél-egy percig is eltarthat.

### 3. PC1 → PC2 ping

PC1 és PC2 **ugyanabban a VLAN-ban** (10) van, a forgalom nem megy a routerhez. A frame-ek SW1 és a telefonok között **címkézetlenek**: a data VLAN az access VLAN.

### 4. PH2 → PH1 hívás

PH2-re kattintva: *GUI* fül → kagyló felemelése (vagy a hangszóró gomb) → tárcsázd a **2010**-et; PH1-en vedd fel.

A telefonok közötti **RTP/SCCP** forgalom SW1 és a telefonok között **802.1Q-címkés, VLAN 20** (és a router felé is VLAN 20 címkével megy a trunkön). A címkében lévő **PCP/CoS** mező jelzi a forgalom prioritását.

</details>

---

## Ellenőrzés

```text
SW1# show interfaces status
SW1# show interfaces g1/0/2 switchport
SW1# show interfaces trunk
R1# show ip interface brief
R1# show ip dhcp binding
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| A telefon nem kap számot | Van IP-je (DHCP binding R1-en)? Működik a VLAN 20 subinterfész? |
| A PC nem éri el a gatewayt | Access VLAN 10, a trunk engedi a VLAN 10-et? |

---

## Mit tanultam?

- `switchport voice vlan X`: egy access porton két VLAN, a data címkézetlen, a voice címkézett.
- A telefon beépített 3 portos switch, a PC a telefonon keresztül csatlakozik.
- A **PoE** áramot ad a telefonnak; a **CDP** közli vele a voice VLAN-t.
- A 802.1Q címke **PCP (CoS)** mezője L2 QoS jelölés.

> **Saját jegyzet:** mit láttál a frame-ek 802.1Q fejlécében a hívás közben?

# Day 22 Lab – Rapid STP

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 22 – Rapid Spanning Tree Protocol](../README.md) · [Day 20 – STP (Part 1)](../../20-Spanning_Tree_Protocol_1/README.md) |
| **Lab fájl** | [`Day22_Lab_Rapid_STP.pkt`](Day22_Lab_Rapid_STP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Rapid PVST+ hálózatban a root bridge és a port szerepek (root, designated, alternate, **backup**) meghatározása – hubokkal is –, majd az RSTP link típusok (edge, point-to-point, shared) kézi beállítása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day22_Lab_Rapid_STP.pkt`.
3. Minden switch már `spanning-tree mode rapid-pvst` módban fut.
4. Az 1–2. feladatot először **papíron** oldd meg, utána ellenőrizd a CLI-ben.

---

## Topológia

```mermaid
flowchart TB
    SW1["SW1<br/>MAC 0005.5E4E.714B"]
    SW2["SW2<br/>MAC 00D0.5882.4834"]
    SW3["SW3<br/>MAC 000C.8519.6EBA"]
    SW4["SW4<br/>MAC 00E0.A381.AD46"]
    HUB0(("Hub0"))
    HUB1(("Hub1"))
    SW1 -- "F0/1 ↔ F0/1" --- SW2
    SW1 -- "F0/2" --- HUB1
    SW1 -- "F0/3" --- HUB1
    HUB1 -- "F0/2" --- SW3
    SW1 -- "F0/24" --- HUB0
    HUB0 --- PCS["PC1, PC2"]
    SW2 -- "G0/1 ↔ G0/1" --- SW3
    SW2 -- "F0/2 ↔ F0/2" --- SW4
    SW3 -- "F0/1 ↔ F0/1" --- SW4
    SW2 -- "F0/23, F0/24" --- P45["PC4, PC5"]
    SW3 -- "F0/24" --- PC3["PC3"]
    SW4 -- "F0/24" --- PC6["PC6"]
```

Minden switch priority-je **32769**. STP költségek (rövid): FastEthernet **19**, GigabitEthernet **4**.

> A MAC-címek a lab készítésekor feljegyzett értékek; a CLI-ben (`show spanning-tree`) ellenőrizd, hogy nálad is ugyanaz-e a sorrend.

---

## Feladat

1. Melyik switch a **root bridge**? Vizsgáld meg a CLI-ben a root portjainak szerepét/állapotát. Mi tér el attól, amit a root bridge-ről tanultál? Mi az oka?
2. CLI **nélkül** határozd meg a többi switchinterfész szerepét/állapotát, majd ellenőrizd a CLI-ben.
3. Állítsd be kézzel minden interfészen a megfelelő **RSTP link típust**. Szerinted melyik a helyes link típus SW1 **F0/24**-én?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Root bridge

**SW1** – egyenlő priority mellett a **legkisebb MAC** (0005.5E4E.714B).

| SW1 port | Szerep | Állapot |
|---|---|---|
| F0/1 | Designated | Forwarding |
| F0/2 | Designated | Forwarding |
| F0/3 | **Backup** | **Discarding** |
| F0/24 | Designated | Forwarding |

**Ami eltér:** azt tanultuk, hogy a root bridge **minden portja designated**. Itt az F0/3 **backup** port. **Oka:** az F0/2 és az F0/3 ugyanarra a **hubra** (ugyanarra a shared szegmensre) csatlakozik, így az F0/3 a **saját switch** F0/2-jétől kap superior BPDU-t (a kisebb port ID nyer). Egy szegmensen csak egy designated port lehet.

### 2. A többi switch

| Switch | Root port és költség | Többi port |
|---|---|---|
| **SW2** | **F0/1** (19) | G0/1: SW2 és SW3 root costja egyaránt 19 → kisebb Bridge ID nyer: **SW3** (000C…) → SW2 G0/1 **alternate (discarding)** · F0/2: SW2 (19) < SW4 (38) → **designated** · F0/23, F0/24: **designated** |
| **SW3** | **F0/2** (Hub1-en át, 19) – a G0/1-en SW2-n át 4 + 19 = 23 lenne | G0/1: **designated** · F0/1: SW3 (19) < SW4 (38) → **designated** · F0/24: **designated** |
| **SW4** | F0/1 (SW3-on át 19 + 19 = 38) és F0/2 (SW2-n át 38) egyenlő → kisebb szomszéd Bridge ID: SW3 → **F0/1** | F0/2: **alternate (discarding)** · F0/24: **designated** |

### 3. Link típusok

```text
! Point-to-point: switch–switch full duplex linkek
SW1(config)# interface f0/1
SW1(config-if)# spanning-tree link-type point-to-point
SW2(config)# interface range f0/1 - 2 , g0/1
SW2(config-if-range)# spanning-tree link-type point-to-point
SW3(config)# interface range f0/1 , g0/1
SW3(config-if-range)# spanning-tree link-type point-to-point
SW4(config)# interface range f0/1 - 2
SW4(config-if-range)# spanning-tree link-type point-to-point

! Shared: hubra csatlakozó portok
SW1(config)# interface range f0/2 - 3
SW1(config-if-range)# spanning-tree link-type shared
SW3(config)# interface f0/2
SW3(config-if)# spanning-tree link-type shared

! Edge: végeszközök
SW2(config)# interface range f0/23 - 24
SW2(config-if-range)# spanning-tree portfast
SW3(config)# interface f0/24
SW3(config-if)# spanning-tree portfast
SW4(config)# interface f0/24
SW4(config-if)# spanning-tree portfast
```

**SW1 F0/24:** egy hubra csatlakozik (half duplex → **shared**), de a hub mögött **csak végeszközök** vannak, ezért **edge** portként is kezelhető. Mindkettő egyszerre beállítható:

```text
SW1(config)# interface f0/24
SW1(config-if)# spanning-tree link-type shared
SW1(config-if)# spanning-tree portfast
```

A `show spanning-tree` Type oszlopa ilyenkor: **Shr Edge**.

</details>

---

## Ellenőrzés

```text
SW1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol rstp
  Root ID    ...
             This bridge is the root
...
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Desg FWD 19        128.1    P2p
Fa0/2            Desg FWD 19        128.2    Shr
Fa0/3            Back BLK 19        128.3    Shr
Fa0/24           Desg FWD 19        128.24   Shr Edge
```

---

## Mit tanultam?

- RSTP-ben a non-designated portok **alternate** (másik switch BPDU-ja) vagy **backup** (saját switch másik portja, shared szegmens) szerepet kapnak.
- Hubos szegmensen még a root bridge-nek is lehet nem designated portja.
- Link típusok: **point-to-point** (full duplex switch–switch), **shared** (half duplex, hub), **edge** (PortFast, végeszköz).

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

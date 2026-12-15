# Day 20 Lab – Analyzing STP (Az STP elemzése)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 20 – Spanning Tree Protocol (Part 1)](../README.md) |
| **Lab fájl** | [`Day20_Lab_Analyzing_STP.pkt`](Day20_Lab_Analyzing_STP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–30 perc |
| **Cél** | Papíron meghatározni a root bridge-et és minden switchport STP-szerepét (root / designated / non-designated), majd a CLI-ben ellenőrizni. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day20_Lab_Analyzing_STP.pkt`.
3. **Kapcsold ki a link lámpákat**, különben elárulják a megoldást: *Options → Preferences → Show Link Lights* (pipa ki).
4. Először **papíron** oldd meg, utána ellenőrizd a CLI-ben (`show spanning-tree`).

---

## Topológia

```mermaid
flowchart TB
    SW1["SW1<br/>Pri 32769<br/>MAC 0001.4338.79D8"]
    SW2["SW2<br/>Pri 28673<br/>MAC 0002.16D6.D0B8"]
    SW3["SW3<br/>Pri 24577<br/>MAC 00E0.F9E6.44A5"]
    SW4["SW4<br/>Pri 32769<br/>MAC 0090.0C01.9587"]
    SW1 -- "F0/1 ↔ F0/1" --- SW2
    SW1 -- "F0/2 ↔ F0/2" --- SW2
    SW1 -- "F0/4 ↔ F0/1" --- SW3
    SW1 -- "F0/3 ↔ F0/2" --- SW3
    SW2 -- "F0/3 ↔ F0/3" --- SW3
    SW2 -- "G0/1 ↔ G0/1" --- SW4
    SW4 -- "G0/2 ↔ G0/1" --- SW3
```

> A diagramon lévő MAC-címek a lab készítésekor feljegyzett értékek; a Packet Tracer megnyitáskor más MAC-et adhat, ezért a CLI-ben a `show spanning-tree` a mérvadó. A döntésben itt a **priority** dönt, így a MAC nem számít.

STP költségek: **FastEthernet = 19**, **GigabitEthernet = 4**.

---

## Feladat

1. Melyik switch a **root bridge**?
2. Határozd meg minden port szerepét (**root / designated / non-designated**):
   - SW1: F0/1, F0/2, F0/3, F0/4
   - SW2: F0/1, F0/2, F0/3, G0/1
   - SW3: F0/1, F0/2, F0/3, G0/1
   - SW4: G0/1, G0/2
3. Ellenőrizd a válaszaidat a CLI-ben.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Root bridge

**SW3** – a legkisebb priority (24577 = 24576 + VLAN 1).

### 2. Root portok (root cost)

| Switch | Lehetséges utak | Root port |
|---|---|---|
| **SW4** | G0/2 → SW3: **4** · G0/1 → SW2 → … több | **G0/2** |
| **SW2** | F0/3 → SW3: 19 · **G0/1 → SW4 → SW3: 4 + 4 = 8** · SW1-en át: 38 | **G0/1** |
| **SW1** | F0/4 → SW3: **19** · F0/3 → SW3: **19** · SW2-n át: 19 + 8 = 27 | Döntetlen (19) → azonos szomszéd (SW3) → **szomszéd port ID**: SW3 F0/1 (128.1) < F0/2 (128.2) → **F0/4** (ez csatlakozik SW3 F0/1-hez) |

### 3. Designated / non-designated

| Szegmens | Döntés |
|---|---|
| SW3 minden portja | **Designated** (root bridge) |
| SW4 G0/1 – SW2 G0/1 | SW2 G0/1 root port → **SW4 G0/1 designated** |
| SW2 F0/3 – SW3 F0/3 | SW3 designated → **SW2 F0/3 non-designated** |
| SW1 F0/3 – SW3 F0/2 | SW3 designated → **SW1 F0/3 non-designated** |
| SW1 F0/1, F0/2 – SW2 F0/1, F0/2 | Root cost: SW2 (8) < SW1 (19) → **SW2 F0/1, F0/2 designated**, **SW1 F0/1, F0/2 non-designated** |

### Összesítés

| Switch | Port | Szerep | Állapot |
|---|---|---|---|
| SW1 | F0/1 | Non-designated | Blocking |
| SW1 | F0/2 | Non-designated | Blocking |
| SW1 | F0/3 | Non-designated | Blocking |
| SW1 | F0/4 | **Root** | Forwarding |
| SW2 | F0/1 | Designated | Forwarding |
| SW2 | F0/2 | Designated | Forwarding |
| SW2 | F0/3 | Non-designated | Blocking |
| SW2 | G0/1 | **Root** | Forwarding |
| SW3 | F0/1, F0/2, F0/3, G0/1 | Designated | Forwarding |
| SW4 | G0/1 | Designated | Forwarding |
| SW4 | G0/2 | **Root** | Forwarding |

> Érdekesség: SW1 négy portjából **három blokkol** – a közvetlen FastEthernet linkek közül csak egy kell.

</details>

---

## Ellenőrzés

```text
SW1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    24577
             ...
             Cost        19
             Port        4(FastEthernet0/4)
...
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Fa0/1            Altn BLK 19        128.1    P2p
Fa0/2            Altn BLK 19        128.2    P2p
Fa0/3            Altn BLK 19        128.3    P2p
Fa0/4            Root FWD 19        128.4    P2p
```

> A Packet Tracer a non-designated (blocking) portot **Altn BLK**-ként mutatja.

---

## Mit tanultam?

- Root bridge: **legkisebb priority**, csak egyenlőségnél számít a MAC.
- A **legközvetlenebb** út nem mindig a legolcsóbb (SW2: 2 GigabitEthernet hop olcsóbb, mint 1 FastEthernet).
- Döntetlen root costnál: szomszéd Bridge ID, majd **szomszéd** port ID.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

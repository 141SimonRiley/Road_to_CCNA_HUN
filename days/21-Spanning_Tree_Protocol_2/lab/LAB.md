# Day 21 Lab – Configuring Spanning Tree (STP konfigurálása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 21 – Spanning Tree Protocol (Part 2) + STP Toolkit](../README.md) · [Day 20 – STP (Part 1)](../../20-Spanning_Tree_Protocol_1/README.md) |
| **Lab fájl** | [`Day21_Lab_Configuring_Spanning_Tree.pkt`](Day21_Lab_Configuring_Spanning_Tree.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | Az STP-topológia vizsgálata, VLAN-onkénti root bridge (primary/secondary) beállítása terheléselosztáshoz, a port cost és port priority hatásának kipróbálása, valamint PortFast és BPDU Guard konfigurálása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day21_Lab_Configuring_Spanning_Tree.pkt`.
3. A switchek közötti linkek már **trunkök**; SW3 F0/3 a VLAN 1-ben, SW4 F0/3 a VLAN 2-ben van.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart TB
    SW1["SW1"] -- "F0/3 ↔ F0/3" --- SW2["SW2"]
    SW1 -- "F0/1 ↔ F0/1" --- SW3["SW3"]
    SW1 -- "F0/2 ↔ F0/2" --- SW4["SW4"]
    SW2 -- "F0/2 ↔ F0/2" --- SW3
    SW2 -- "F0/1 ↔ F0/1" --- SW4
    SW3 -- "F0/3" --- PC1["PC1 – VLAN1<br/>172.16.0.0/25"]
    SW4 -- "F0/3" --- PC2["PC2 – VLAN2<br/>172.16.0.128/25"]
```

Minden link FastEthernet (STP cost **19**).

---

## Feladat

1. Vizsgáld meg a CLI-ben a jelenlegi STP-topológiát. Melyik a **root bridge**? Mi az egyes portok szerepe/állapota?
2. Állítsd be **SW1**-et a **VLAN 1 primary** és a **VLAN 2 secondary** rootjának, **SW2**-t a **VLAN 2 primary** és a **VLAN 1 secondary** rootjának. Mi lett a portok szerepe/állapota?
3. Növeld SW4 **F0/2** interfészének **VLAN 1 költségét 100**-ra. Választ SW4 másik root portot? Miért?
4. Növeld SW1 **F0/1** interfészének **VLAN 1 port priority**-jét **240**-re. Választ SW3 másik root portot? Miért?
5. Konfigurálj **PortFast**-ot és **BPDU Guard**-ot SW3 és SW4 **F0/3** interfészén.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Kiinduló állapot

Minden switch priority-je alapértelmezett (32769 a VLAN 1-ben), így a **legkisebb MAC-című** switch a root – ez a Packet Tracerben megnyitáskor dől el, nézd meg: `show spanning-tree vlan 1` (*This bridge is the root*).

### 2. Root bridge-ek VLAN-onként

> A VLAN 2 STP-példánya csak azokon a switcheken fut, ahol a VLAN 2 **létezik**. Kezdetben csak SW4-en van (az access port miatt), ezért hozd létre a többin is.

```text
SW1(config)# vlan 2
SW1(config-vlan)# exit
SW1(config)# spanning-tree vlan 1 root primary
SW1(config)# spanning-tree vlan 2 root secondary

SW2(config)# vlan 2
SW2(config-vlan)# exit
SW2(config)# spanning-tree vlan 2 root primary
SW2(config)# spanning-tree vlan 1 root secondary

SW3(config)# vlan 2
```

**VLAN 1 (root: SW1, secondary: SW2):**

| Switch | Root port | Designated | Blocking (alternate) |
|---|---|---|---|
| SW1 | – | F0/1, F0/2, F0/3 | – |
| SW2 | F0/3 | F0/1, F0/2 | – |
| SW3 | F0/1 | (F0/3) | **F0/2** – SW2 és SW3 root costja egyaránt 19, a kisebb Bridge ID (SW2, secondary) nyer |
| SW4 | F0/2 | (F0/3) | **F0/1** – ugyanígy |

**VLAN 2 (root: SW2, secondary: SW1):** tükörkép – SW1 root portja F0/3; SW3 root portja F0/2, **F0/1 blokkol**; SW4 root portja F0/1, **F0/2 blokkol**.

→ A VLAN 1 forgalma SW3/SW4-ről SW1 felé, a VLAN 2-é SW2 felé megy: **terheléselosztás**.

### 3. SW4 F0/2 cost 100 (VLAN 1)

```text
SW4(config)# interface f0/2
SW4(config-if)# spanning-tree vlan 1 cost 100
```

**Igen**, SW4 új root portot választ: F0/2-n át 100, F0/1-en (SW2-n) át 19 + 19 = **38** → az új root port **F0/1**, az F0/2 blokkol (a túloldal, SW1 a root, designated).

### 4. SW1 F0/1 port priority 240 (VLAN 1)

```text
SW1(config)# interface f0/1
SW1(config-if)# spanning-tree vlan 1 port-priority 240
```

**Nem**, SW3 továbbra is F0/1-et használja. A szomszéd port ID csak **holtversenyben** dönt (azonos root cost és azonos szomszéd Bridge ID esetén). SW3-nak SW1 felé csak egy linkje van: F0/1 root costja 19, F0/2-n (SW2-n) át 38 – a cost már eldönti.

### 5. PortFast + BPDU Guard

```text
SW3(config)# interface f0/3
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable

SW4(config)# interface f0/3
SW4(config-if)# spanning-tree portfast
SW4(config-if)# spanning-tree bpduguard enable
```

</details>

---

## Ellenőrzés

```text
show spanning-tree vlan 1        ← root ID, port szerepek
show spanning-tree vlan 2
show spanning-tree root          ← VLAN-onkénti root
show running-config | include spanning-tree
show spanning-tree interface f0/3 detail   ← PortFast, BPDU Guard
```

| Ha nem megy | Mit nézz meg? |
|---|---|
| A VLAN 2 nem látszik a `show spanning-tree`-ben | Létezik a VLAN 2 az adott switchen? |
| A root nem változik | `spanning-tree vlan X root primary` a megfelelő switchen? |

---

## Mit tanultam?

- `spanning-tree vlan X root primary/secondary` → VLAN-onkénti root = terheléselosztás.
- A **cost** a saját root port választást befolyásolja, a **port priority** csak holtversenynél, a **szomszéd** döntésében számít.
- Végeszköz felé: **PortFast + BPDU Guard**.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

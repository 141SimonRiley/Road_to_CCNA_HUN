# Day 17 Lab – VLANs Part 2 (Trunk és Router on a Stick)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 17 – VLANs (Part 2)](../README.md) · [Day 16 – VLANs (Part 1)](../../16-VLANs_1/README.md) |
| **Lab fájl** | [`Day17_Lab_VLANs_Part_2.pkt`](Day17_Lab_VLANs_Part_2.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | Access portok VLAN-okba sorolása két switchen, 802.1Q trunk a switchek között csak a szükséges VLAN-okkal és nem használt native VLAN-nal, majd inter-VLAN routing **Router on a Stick** módszerrel. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day17_Lab_VLANs_Part_2.pkt`.
3. A kábelezés és a PC-k IP-címei **készen vannak**; a switcheket és R1-et kell konfigurálnod (*CLI* fül).
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart TB
    R1(("R1"))
    SW2["SW2"]
    SW1["SW1"]
    R1 -- "G0/0 ↔ G0/2" --- SW2
    SW1 -- "G0/1 ↔ G0/1" --- SW2
    SW1 -- "F0/1" --- PC1["PC1 .1 (VLAN10)"]
    SW1 -- "F0/2" --- PC2["PC2 .2 (VLAN10)"]
    SW1 -- "F0/3" --- PC3["PC3 .129 (VLAN30)"]
    SW1 -- "F0/4" --- PC4["PC4 .130 (VLAN30)"]
    SW2 -- "F0/1" --- PC5["PC5 .65 (VLAN20)"]
    SW2 -- "F0/2" --- PC6["PC6 .4 (VLAN10)"]
    SW2 -- "F0/3" --- PC7["PC7 .3 (VLAN10)"]
```

| VLAN | Alhálózat | Gateway (R1 subinterface) | PC-k |
|---|---|---|---|
| 10 | 10.0.0.0/26 | 10.0.0.62 | PC1, PC2 (SW1) · PC6, PC7 (SW2) |
| 20 | 10.0.0.64/26 | 10.0.0.126 | PC5 (SW2) |
| 30 | 10.0.0.128/26 | 10.0.0.190 | PC3, PC4 (SW1) |

---

## Feladat

1. Állítsd a PC-k felé néző switchportokat **access** módba, a megfelelő **VLAN**-ba.
2. Állítsd be a SW1–SW2 kapcsolatot **trunk**-ként, és csak a **szükséges VLAN-okat** engedd át. A **native VLAN** egy **nem használt** VLAN legyen. Ügyelj rá, hogy minden szükséges VLAN **létezzen** mindkét switchen.
3. Konfiguráld a SW2–R1 kapcsolatot **Router on a Stick** módszerrel. R1 subinterface-ei kapják az alhálózatok **utolsó használható** címét.
4. **Pingelj** a PC-k között: mindenki elérjen mindenkit.

> **Gondold végig előre:** melyik VLAN-oknak kell átmenniük a SW1–SW2 trunkön, és melyeknek a SW2–R1 trunkön?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–2. SW1

SW1-en csak VLAN 10 és 30 van, ezért a trunkön is csak ez a kettő kell (VLAN 20 csak SW2-n van).

```text
SW1(config)# vlan 10
SW1(config-vlan)# vlan 30
SW1(config-vlan)# vlan 1001
SW1(config-vlan)# exit
SW1(config)# interface range f0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# interface range f0/3 - 4
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,30
SW1(config-if)# switchport trunk native vlan 1001
```

### 1–2. SW2

```text
SW2(config)# vlan 10
SW2(config-vlan)# vlan 20
SW2(config-vlan)# vlan 30
SW2(config-vlan)# vlan 1001
SW2(config-vlan)# exit
SW2(config)# interface f0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# interface range f0/2 - 3
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 10
SW2(config-if-range)# interface g0/1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,30
SW2(config-if)# switchport trunk native vlan 1001
SW2(config-if)# interface g0/2
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
SW2(config-if)# switchport trunk native vlan 1001
```

> A 2960-as switch csak 802.1Q-t ismer, ezért itt **nem kell** (és nem is lehet) `switchport trunk encapsulation dot1q`.

### 3. R1 – Router on a Stick

```text
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 10.0.0.62 255.255.255.192
R1(config-subif)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 10.0.0.126 255.255.255.192
R1(config-subif)# interface g0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 10.0.0.190 255.255.255.192
```

### 4. Teszt

PC1 → PC6 (VLAN 10, másik switch): a trunkön át, router nélkül. PC1 → PC5 (VLAN 10 → 20): SW1 → SW2 → R1 → SW2 → PC5.

</details>

---

## Ellenőrzés

```text
SW1# show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1001

Port        Vlans allowed on trunk
Gig0/1      10,30

R1# show ip interface brief       ← G0/0.10, .20, .30 up/up
SW2# show vlan brief              ← F0/1 VLAN20, F0/2-3 VLAN10
```

| Ha nem megy | Mit nézz meg? |
|---|---|
| VLAN-on belül sem megy switchek között | A VLAN létezik mindkét switchen? Engedélyezett a trunkön? |
| Csak a VLAN 20 nem éri el a többit | SW2 G0/2 allowed listájában ott van a 20? |
| Senki nem éri el a gatewayt | R1 G0/0 `no shutdown`? `encapsulation dot1Q` szám helyes? |
| Native VLAN mismatch üzenet | A két trunk-végen ugyanaz a native VLAN? |

---

## Mit tanultam?

- A **trunk** egy linken több VLAN-t visz; csak a szükséges VLAN-okat engedd át (`allowed vlan`).
- A **native VLAN** legyen nem használt VLAN, és a két végen egyezzen.
- A VLAN-nak **léteznie kell** a switchen, különben nem továbbítja a forgalmát.
- **ROAS:** egy fizikai routerinterfész, VLAN-onként egy subinterface (`encapsulation dot1Q`).

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

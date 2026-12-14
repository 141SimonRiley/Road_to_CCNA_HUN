# Day 16 Lab – VLANs Part 1 (VLAN-ok konfigurálása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 16 – VLANs (Part 1)](../README.md) · [Day 13 – Subnetting (Part 1)](../../13-Subnetting_1/README.md) |
| **Lab fájl** | [`Day16_Lab_VLANs_Part_1.pkt`](Day16_Lab_VLANs_Part_1.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 35–45 perc |
| **Cél** | Három VLAN (Engineering, HR, Sales) kialakítása egy switchen, a PC-k címzése, routerinterfész VLAN-onként (inter-VLAN routing), majd a broadcast domainek vizsgálata Simulation módban. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day16_Lab_VLANs_Part_1.pkt`.
3. **Kábelezés:** lent a *Connections* (villám ikon) → *Copper Straight-Through* → kattints R1-re, válaszd a portot, majd SW1-re és a portot.
4. **Router / switch:** *CLI* fül. **PC:** *Desktop* → *IP Configuration*.
5. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart TB
    R1(("R1"))
    R1 -. "G0/0 ↔ G0/1 (VLAN 10)" .- SW1["SW1"]
    R1 -. "G0/1 ↔ G1/1 (VLAN 20)" .- SW1
    R1 -. "G0/2 ↔ G2/1 (VLAN 30)" .- SW1
    SW1 -- "F3/1" --- PC1["PC1 .1"]
    SW1 -- "F4/1" --- PC2["PC2 .2"]
    SW1 -- "F5/1" --- PC3["PC3 .65"]
    SW1 -- "F6/1" --- PC4["PC4 .66"]
    SW1 -- "F7/1" --- PC5["PC5 .129"]
    SW1 -- "F8/1" --- PC6["PC6 .130"]
```

A szaggatott vonalak a **neked kell bekötnöd** linkek.

| VLAN | Név | Alhálózat | PC-k (SW1 port) |
|---|---|---|---|
| 10 | Engineering | 10.0.0.0/26 | PC1 .1 (F3/1), PC2 .2 (F4/1) |
| 20 | HR | 10.0.0.64/26 | PC3 .65 (F5/1), PC4 .66 (F6/1) |
| 30 | Sales | 10.0.0.128/26 | PC5 .129 (F7/1), PC6 .130 (F8/1) |

---

## Feladat

1. Állítsd be a megfelelő **IP-címet és maszkot** minden PC-n. A gateway legyen az alhálózat **utolsó használható** címe.
2. Hozz létre **három kapcsolatot** R1 és SW1 között. R1-en **VLAN-onként egy interfészt** konfigurálj; az IP-címek a PC-ken beállított gateway-címek legyenek.
3. Tedd SW1 interfészeit a megfelelő **VLAN-okba**. Ne feledkezz meg az **R1 felé** néző portokról! Nevezd el a VLAN-okat (Engineering, HR, Sales).
4. **Pingelj** a PC-k között. Küldj **broadcast pinget** egy PC-ről (az alhálózat broadcast címére), és nézd meg *Simulation* módban, mely eszközök kapják meg.

> **Gondold végig előre:** mi a /26 maszkja, és mi az utolsó használható cím a három alhálózatban?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Címterv

| VLAN | Alhálózat | Maszk | Gateway (utolsó) | Broadcast |
|---|---|---|---|---|
| 10 | 10.0.0.0/26 | 255.255.255.192 | **10.0.0.62** | 10.0.0.63 |
| 20 | 10.0.0.64/26 | 255.255.255.192 | **10.0.0.126** | 10.0.0.127 |
| 30 | 10.0.0.128/26 | 255.255.255.192 | **10.0.0.190** | 10.0.0.191 |

### 1. PC-k

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 10.0.0.1 | 255.255.255.192 | 10.0.0.62 |
| PC2 | 10.0.0.2 | 255.255.255.192 | 10.0.0.62 |
| PC3 | 10.0.0.65 | 255.255.255.192 | 10.0.0.126 |
| PC4 | 10.0.0.66 | 255.255.255.192 | 10.0.0.126 |
| PC5 | 10.0.0.129 | 255.255.255.192 | 10.0.0.190 |
| PC6 | 10.0.0.130 | 255.255.255.192 | 10.0.0.190 |

### 2. Kábelezés és R1

Kábelek: **R1 G0/0 ↔ SW1 G0/1**, **R1 G0/1 ↔ SW1 G1/1**, **R1 G0/2 ↔ SW1 G2/1** (copper straight-through).

```text
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# description ## to SW1 (VLAN10 Engineering) ##
R1(config-if)# ip address 10.0.0.62 255.255.255.192
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# description ## to SW1 (VLAN20 HR) ##
R1(config-if)# ip address 10.0.0.126 255.255.255.192
R1(config-if)# no shutdown
R1(config-if)# interface g0/2
R1(config-if)# description ## to SW1 (VLAN30 Sales) ##
R1(config-if)# ip address 10.0.0.190 255.255.255.192
R1(config-if)# no shutdown
```

### 3. SW1 – VLAN-ok

```text
SW1(config)# vlan 10
SW1(config-vlan)# name Engineering
SW1(config-vlan)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# vlan 30
SW1(config-vlan)# name Sales
SW1(config-vlan)# exit

SW1(config)# interface range f3/1 , f4/1 , g0/1
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# interface range f5/1 , f6/1 , g1/1
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 20
SW1(config-if-range)# interface range f7/1 , f8/1 , g2/1
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 30
SW1(config-if-range)# end
SW1# write memory
```

> Ha a Packet Tracer nem fogadja el a vesszős `interface range` formát ezen a moduláris switchen, konfiguráld a portokat egyenként.

### Ellenőrzés

```text
SW1# show vlan brief
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa9/1
10   Engineering                      active    Gig0/1, Fa3/1, Fa4/1
20   HR                               active    Gig1/1, Fa5/1, Fa6/1
30   Sales                            active    Gig2/1, Fa7/1, Fa8/1
...
```

### 4. Broadcast ping

PC1-ről: `ping 10.0.0.63` (a VLAN 10 broadcast címe). Simulation módban látszik, hogy a frame-et **csak PC2 és R1 G0/0** kapja meg, a HR és Sales PC-k **nem**: a VLAN 10 egy **külön broadcast domain**.

Ugyanakkor PC1 → PC3 (`ping 10.0.0.65`) **sikeres**, mert a forgalom R1-en keresztül halad (inter-VLAN routing). Simulation módban jól látszik, hogy a csomag felmegy R1-re, és egy másik interfészen jön vissza SW1-re.

</details>

---

## Ellenőrzés

- `show vlan brief`: a VLAN-ok nevei helyesek, minden port a megfelelő VLAN-ban (az R1 felé nézők is).
- `show ip interface brief` R1-en: G0/0–G0/2 **up / up**, .62 / .126 / .190.
- Minden PC pingeli a többit (VLAN-on belül és VLAN-ok között is).
- Broadcast ping: csak az **azonos VLAN** eszközei kapják meg.

| Ha nem megy | Mit nézz meg? |
|---|---|
| VLAN-on belül megy, VLAN-ok között nem | Az R1 felé néző SW1 port rossz VLAN-ban van? PC gateway? |
| Egy PC a gatewayjét sem éri el | A PC portja a megfelelő VLAN-ban van-e (`show vlan brief`) |
| R1 interfész down | Kábel bekötve? `no shutdown`? |

---

## Mit tanultam?

- A **VLAN** egy switchen belül külön **broadcast domaineket** hoz létre.
- Az R1 felé néző switchportokat is a megfelelő VLAN-ba kell tenni.
- VLAN-ok közötti forgalomhoz **router** kell; itt VLAN-onként egy fizikai interfésszel (Day 17-ben trunkkal, egy linken).
- `show vlan brief` = gyors ellenőrzés: VLAN-név és portok.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

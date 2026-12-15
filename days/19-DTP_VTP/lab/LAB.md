# Day 19 Lab – DTP / VTP

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 19 – DTP / VTP](../README.md) · [Day 17 – VLANs (Part 2)](../../17-VLANs_2/README.md) |
| **Lab fájl** | [`Day19_Lab_DTP_VTP.pkt`](Day19_Lab_DTP_VTP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Trunkök kézi beállítása és a DTP letiltása, majd a VTP server, transparent és client módok viselkedésének kipróbálása (VLAN-ok szinkronizálása, VLAN létrehozása transparent és client módban). |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day19_Lab_DTP_VTP.pkt`.
3. A kábelezés és a PC-k IP-címei készen vannak, a switchek alapállapotban.
4. **Oldd meg a feladatot önállóan**, és válaszolj a kérdésekre; a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart LR
    SW1["SW1"] -- "G0/1 ↔ G0/1" --- SW2["SW2"]
    SW2 -- "G0/2 ↔ G0/1" --- SW3["SW3"]
    SW1 --- A["PC1 .1, PC2 .2 (VLAN10)<br/>PC8 .65 (VLAN20)"]
    SW2 --- B["PC3 .193, PC4 .194 (VLAN40)"]
    SW3 --- C["PC5 .3 (VLAN10), PC6 .129, PC7 .130 (VLAN30)<br/>PC9 .66 (VLAN20)"]
```

| VLAN | Alhálózat | PC-k (switch, port) |
|---|---|---|
| 10 | 10.0.0.0/26 | PC1 (SW1 F0/1), PC2 (SW1 F0/2), PC5 (SW3 F0/1) |
| 20 | 10.0.0.64/26 | PC8 (SW1 F0/3), PC9 (SW3 F0/4) |
| 30 | 10.0.0.128/26 | PC6 (SW3 F0/2), PC7 (SW3 F0/3) |
| 40 | 10.0.0.192/26 | PC3 (SW2 F0/1), PC4 (SW2 F0/2) |

---

## Feladat

1. Állítsd a switcheket összekötő portokat **trunk** módba, és **tiltsd le a DTP-t**. Ellenőrizd az interfészek **administrative** és **operational** módját.
2. Tedd SW1-et a **CCNA** VTP domainbe. Hozd létre SW1-en a **VLAN 10, 20, 30**-at. Megjelentek SW2-n és SW3-on is?
3. Állítsd SW2-t **VTP transparent** módba. Hozd létre rajta a **VLAN 40**-et. Megjelent SW1 / SW3 VLAN-adatbázisában?
4. Állítsd SW3-at **VTP client** módba. Próbáld meg létrehozni rajta a **VLAN 50**-et. Sikerül?
5. Állítsd a hosztok felé néző portokat **kézzel access** módba, a megfelelő VLAN-ba. Fut még a DTP ezeken a portokon?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Trunkök, DTP letiltása

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate

SW2(config)# interface range g0/1 - 2
SW2(config-if-range)# switchport mode trunk
SW2(config-if-range)# switchport nonegotiate

SW3(config)# interface g0/1
SW3(config-if)# switchport mode trunk
SW3(config-if)# switchport nonegotiate
```

```text
SW1# show interfaces g0/1 switchport
Administrative Mode: trunk
Operational Mode: trunk
Administrative Trunking Encapsulation: dot1q
Negotiation of Trunking: Off
```

### 2. VTP domain és VLAN-ok SW1-en

```text
SW1(config)# vtp domain CCNA
SW1(config)# vlan 10
SW1(config-vlan)# vlan 20
SW1(config-vlan)# vlan 30
```

**Válasz:** igen. SW2 és SW3 alapból **VTP server**, **üres (NULL)** domainnel – az első kapott hirdetésből átveszik a **CCNA** domainnevet, és szinkronizálják a VLAN 10, 20, 30-at (magasabb revision number).

### 3. SW2 transparent, VLAN 40

```text
SW2(config)# vtp mode transparent
SW2(config)# vlan 40
```

**Válasz:** nem. A transparent switch **nem hirdeti** a saját VLAN-jait, csak helyben tárolja; SW1 és SW3 nem kapja meg a VLAN 40-et. (A SW1 hirdetéseit viszont továbbítja SW3 felé, mert azonos a domain.)

### 4. SW3 client, VLAN 50

```text
SW3(config)# vtp mode client
SW3(config)# vlan 50
VTP VLAN configuration not allowed when device is in CLIENT mode.
```

**Válasz:** nem lehet – client módban a VLAN-adatbázis nem módosítható.

### 5. Access portok

```text
SW1(config)# interface range f0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# interface f0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20

SW2(config)# interface range f0/1 - 2
SW2(config-if-range)# switchport mode access
SW2(config-if-range)# switchport access vlan 40

SW3(config)# interface f0/1
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 10
SW3(config-if)# interface range f0/2 - 3
SW3(config-if-range)# switchport mode access
SW3(config-if-range)# switchport access vlan 30
SW3(config-if-range)# interface f0/4
SW3(config-if)# switchport mode access
SW3(config-if)# switchport access vlan 20
```

**Válasz:** a `switchport mode access` letiltja a DTP-t: `show interfaces f0/1 switchport` → **Negotiation of Trunking: Off**.

> A VLAN 40 forgalma csak SW2-n belül működik (PC3 ↔ PC4), mert SW1-en és SW3-on nem létezik. A VLAN-ok közötti forgalomhoz ebben a labban nincs router.

</details>

---

## Ellenőrzés

```text
show vtp status                       ← domain, mód, Configuration Revision
show vlan brief                       ← mely VLAN-ok léteznek
show interfaces trunk                 ← trunkök, Mode: on
show interfaces <if> switchport       ← Administrative / Operational Mode, Negotiation
```

| Ha nem megy | Mit nézz meg? |
|---|---|
| A VLAN-ok nem jelennek meg SW3-on | Trunk működik? Azonos a domain? SW3 revisionje nem nagyobb? |
| PC5 nem éri el PC1-et | VLAN 10 létezik SW3-on? Az SW2 trunkjei engedik? |

---

## Mit tanultam?

- `switchport mode trunk` + `switchport nonegotiate` = trunk DTP nélkül; `switchport mode access` is kikapcsolja a DTP-t.
- A NULL domainű switch átveszi az első kapott VTP domainnevet.
- A **transparent** switch nem hirdeti a saját VLAN-jait, de továbbítja a többiekét.
- **Client** módban nem lehet VLAN-t létrehozni.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

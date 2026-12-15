# Day 29 Lab – HSRP Configuration (HSRP beállítása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 29 – First Hop Redundancy Protocols](../README.md) |
| **Lab fájl** | [`Day29_Lab_HSRP_Configuration.pkt`](Day29_Lab_HSRP_Configuration.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | HSRPv2 beállítása két router között (priority, preemption), a virtuális IP használata default gatewayként, majd a failover és a preemption kipróbálása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day29_Lab_HSRP_Configuration.pkt`.
3. Az IP-címek, az OSPF és a default route-ok **előre be vannak állítva**, neked csak az HSRP-t kell megcsinálnod.

---

## Topológia

```mermaid
flowchart TB
    R3["R3<br/>Lo0 8.8.8.8"]
    R1["R1<br/>G0/0 10.0.1.253"] -- "G0/1 ↔ G0/0<br/>203.0.113.0/30" --- R3
    R2["R2<br/>G0/0 10.0.1.252"] -- "G0/1 ↔ G0/1<br/>203.0.113.4/30" --- R3
    R1 --- SW1["SW1"]
    R2 --- SW2["SW2"]
    SW1 --- SW2
    SW1 --- SW3["SW3"]
    SW1 --- SW4["SW4"]
    SW2 --- SW3
    SW2 --- SW4
    SW3 --- PC1["PC1<br/>10.0.1.1"]
    SW4 --- PC2["PC2<br/>10.0.1.2"]
```

| Eszköz | Interfész | IP |
|---|---|---|
| R1 | G0/0 / G0/1 | 10.0.1.253/24 / 203.0.113.1/30 |
| R2 | G0/0 / G0/1 | 10.0.1.252/24 / 203.0.113.5/30 |
| R3 | G0/0 / G0/1 / Lo0 | 203.0.113.2/30 / 203.0.113.6/30 / 8.8.8.8/32 |
| PC1 / PC2 | F0 | 10.0.1.1/24 / 10.0.1.2/24 (gateway kezdetben: 10.0.1.253) |
| **Virtuális IP (VIP)** | – | **10.0.1.254** |

---

## Feladat

1. Pingeld a **8.8.8.8** külső szervert PC1-ről és PC2-ről. Mi a beállított default gateway?
2. Állíts be **HSRPv2**-t R1-en és R2-n.
   - R1 priority legyen az alapértelmezett (100) **fölött**, R2-é **alatta**.
   - Engedélyezd a **preemption**-t.
3. Állítsd be a **VIP**-t default gatewayként PC1-en és PC2-n. Pingeld a 8.8.8.8-at, és nézd meg a PC-k ARP tábláját. Milyen MAC-cím tartozik a VIP-hez?
4. Kapcsold ki R1-et (**előtte mentsd a konfigot!**). Pingelj újra PC1-ről. R2 lesz a default gateway?
5. Kapcsold vissza R1-et. Újra ő lesz az active router?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Kiinduló állapot

```text
PC1> ipconfig
   Default Gateway: 10.0.1.253
PC1> ping 8.8.8.8
```

A ping működik, de mindkét PC **közvetlenül R1-et** (10.0.1.253) használja gatewayként. Ha R1 kiesik, a PC-k elvesztik a kapcsolatot a külvilággal: ez a **single point of failure**, amit az FHRP megold.

### 2. HSRPv2

```text
R1(config)# interface g0/0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 10.0.1.254
R1(config-if)# standby 1 priority 200
R1(config-if)# standby 1 preempt

R2(config)# interface g0/0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 10.0.1.254
R2(config-if)# standby 1 priority 50
R2(config-if)# standby 1 preempt
```

```text
R1# show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gi0/0       1    200 P Active   local           10.0.1.252      10.0.1.254
```

> A **version** és a **group szám** a két routeren egyezzen. A priority 0–255, alapértelmezés 100; a nagyobb nyer.

### 3. VIP mint gateway

PC1/PC2: *Desktop → IP Configuration → Default Gateway:* `10.0.1.254`

```text
PC1> ping 8.8.8.8
PC1> arp -a
  Internet Address      Physical Address      Type
  10.0.1.254            0000.0c9f.f001        dynamic
```

A VIP-hez a **virtuális MAC** tartozik: HSRPv2 esetén **0000.0c9f.fXXX**, ahol XXX a group szám hexában (group 1 → `0000.0c9f.f001`). HSRPv1-nél `0000.0c07.acXX` lenne.

### 4. R1 kikapcsolása

```text
R1# copy running-config startup-config
```

Ezután a Physical fülön kapcsold ki R1-et. Pár másodperc után R2 átveszi az active szerepet:

```text
R2# show standby brief
Gi0/0       1    50  P Active   local           unknown         10.0.1.254
```

PC1 pingje az átállás alatt pár csomagot elveszíthet, utána **R2-n keresztül** megy, a PC-n semmit nem kellett módosítani (a VIP és a virtuális MAC ugyanaz maradt).

### 5. R1 visszakapcsolása

Mivel R1-en **preempt** van és nagyobb a priority-je, visszaveszi az **active** szerepet, R2 újra **standby** lesz. Preempt nélkül R2 maradna active.

</details>

---

## Ellenőrzés

```text
R1# show standby
R1# show standby brief
PC1> arp -a
PC1> tracert 8.8.8.8
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Mindkét router Active | A két router nem látja egymás hello-it: `show standby`, eltérő group/version? |
| R1 visszatérés után nem lesz active | Hiányzik a `standby 1 preempt` |
| PC nem ér ki | A PC gatewayje a VIP-re mutat? `ipconfig` |

---

## Mit tanultam?

- Az FHRP egy **virtuális IP + virtuális MAC** párost ad a hostoknak gatewayként.
- HSRP: **active/standby**; HSRPv2 virtuális MAC: `0000.0c9f.fXXX`.
- **Priority** dönti el, ki legyen active; **preempt** kell ahhoz, hogy a jobb router visszavegye a szerepet.
- Failoverkor a hostokon nincs teendő.

> **Saját jegyzet:** ide írd, mennyi ping veszett el a failover alatt.

# Day 26 Lab – OSPF Part 1

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 26 – OSPF (Part 1)](../README.md) |
| **Lab fájl** | [`Day26_Lab_OSPF_Part_1.pkt`](Day26_Lab_OSPF_Part_1.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 35–45 perc |
| **Cél** | Single-area OSPF beállítása `network` parancsokkal, passive interfészek, valamint R1 beállítása **ASBR**-ként, amely default route-ot hirdet az OSPF tartományba. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day26_Lab_OSPF_Part_1.pkt`.
3. A topológia ugyanaz, mint a [Day 25 labban](../../25-RIP_EIGRP/lab/LAB.md), plusz R1 **G3/0** internetkapcsolat az ISPR1 felé. ISPR1-et nem kell beállítani.

---

## Topológia

```mermaid
flowchart LR
    ISP["ISPR1<br/>203.0.113.2"] -- "203.0.113.0/30" --- R1
    R1["R1<br/>Lo0 1.1.1.1/32<br/>G3/0 .1"] -- "G0/0 ↔ G0/0<br/>10.0.12.0/30" --- R2["R2<br/>Lo0 2.2.2.2/32"]
    R1 -- "F1/0 ↔ F1/0<br/>10.0.13.0/30" --- R3["R3<br/>Lo0 3.3.3.3/32"]
    R2 -- "F1/0 ↔ F1/0<br/>10.0.24.0/30" --- R4["R4<br/>Lo0 4.4.4.4/32"]
    R3 -- "F2/0 ↔ F2/0<br/>10.0.34.0/30" --- R4
    R4 -- "G0/0 .254" --- PC1["PC1<br/>192.168.4.0/24"]
```

Címzés: a linkeken az alacsonyabb sorszámú router kapja a **.1**-et, a magasabb a **.2**-t (mint Day 25-ben). OSPF area 0.

---

## Feladat

1. Állítsd be a **hostname**-eket és **IP-címeket**, kapcsold be az interfészeket.
2. Hozz létre **loopback** interfészt minden routeren (1.1.1.1/32, 2.2.2.2/32, …).
3. Állítsd be az **OSPF**-et minden routeren:
   - minden interfészen (loopbackeken is), **kivéve R1 internet linkjét**,
   - passive interfészek, ahol indokolt (loopbackek is).
4. Állítsd be R1-et **ASBR**-ként, hogy default route-ot hirdessen az OSPF tartományba.
5. Nézd meg R2, R3, R4 routing tábláját. Milyen default route(ok) kerültek be?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–2. Alapkonfiguráció

Ugyanúgy, mint Day 25-ben, plusz R1-en:

```text
R1(config)# interface g3/0
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# no shutdown
```

### 3. OSPF

```text
R1(config)# router ospf 1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 10.0.13.0 0.0.0.3 area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0
R1(config-router)# passive-interface loopback0

R2(config)# router ospf 1
R2(config-router)# network 10.0.12.0 0.0.0.3 area 0
R2(config-router)# network 10.0.24.0 0.0.0.3 area 0
R2(config-router)# network 2.2.2.2 0.0.0.0 area 0
R2(config-router)# passive-interface loopback0

R3(config)# router ospf 1
R3(config-router)# network 10.0.13.0 0.0.0.3 area 0
R3(config-router)# network 10.0.34.0 0.0.0.3 area 0
R3(config-router)# network 3.3.3.3 0.0.0.0 area 0
R3(config-router)# passive-interface loopback0

R4(config)# router ospf 1
R4(config-router)# network 10.0.24.0 0.0.0.3 area 0
R4(config-router)# network 10.0.34.0 0.0.0.3 area 0
R4(config-router)# network 192.168.4.0 0.0.0.255 area 0
R4(config-router)# network 4.4.4.4 0.0.0.0 area 0
R4(config-router)# passive-interface loopback0
R4(config-router)# passive-interface g0/0
```

> A 203.0.113.0/30 hálózatra **nincs** `network` parancs R1-en – az internet felé nem akarunk OSPF-et.
> A process ID (1) csak helyi jelentőségű, de az **area** számnak egyeznie kell.

### 4. ASBR – default route hirdetése

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# router ospf 1
R1(config-router)# default-information originate
```

> A `default-information originate` csak akkor hirdet, ha R1-nek **van** default route-ja a routing táblában.

### 5. Default route-ok

- **R2** és **R3:** egy-egy `O*E2 0.0.0.0/0 [110/1] via R1`.
- **R4:** **két** `O*E2` route (ECMP) – R2-n és R3-on át is, mert alapértelmezett reference bandwidth (100 Mbps) mellett a FastEthernet és a GigabitEthernet költsége is **1**, így a két út költsége egyenlő.

```text
R4# show ip route ospf
O*E2 0.0.0.0/0 [110/1] via 10.0.24.1, FastEthernet1/0
               [110/1] via 10.0.34.1, FastEthernet2/0
```

> Az **E2** (External Type 2) route metrikája az ASBR-nél beállított érték (alapból 1), nem nő a belső költséggel.

</details>

---

## Ellenőrzés

```text
R1# show ip ospf neighbor
R1# show ip protocols
R4# show ip route
PC1> ping 1.1.1.1
PC1> ping 203.0.113.2
```

| Ha nem megy… | Valószínű ok |
|---|---|
| Nincs szomszéd | Eltérő area, rossz wildcard, interfész down, vagy passive a routerek közti interfészen |
| Nem jelenik meg az O*E2 | R1-en hiányzik a statikus default route vagy a `default-information originate` |
| R4-en csak egy default route van | A költségek nem egyenlők – ellenőrizd a `show ip ospf interface brief` kimenetét |

---

## Mit tanultam?

- `router ospf <process-id>`, `network <cím> <wildcard> area <n>`, `passive-interface`.
- **ASBR:** külső route-ot (pl. default) hirdet az OSPF-be – `default-information originate`.
- Alapértelmezett reference bandwidth (100 Mbps) mellett Fa és Gi költsége is 1 → ECMP.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

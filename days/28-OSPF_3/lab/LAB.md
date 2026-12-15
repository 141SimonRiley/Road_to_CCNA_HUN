# Day 28 Lab – OSPF Part 3 (hibaelhárítás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 28 – OSPF (Part 3)](../README.md) |
| **Lab fájl** | [`Day28_Lab_OSPF_Part_3.pkt`](Day28_Lab_OSPF_Part_3.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 35–50 perc |
| **Cél** | Serial link és OSPF beállítása, majd **troubleshooting**: network type eltérés, Hello/Dead timer eltérés, hiányzó default route az ASBR-en; végül az LSDB LSA-típusainak vizsgálata. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day28_Lab_OSPF_Part_3.pkt`.
3. A hálózat **előre konfigurált** (IP-címek, OSPF), de **hibák** vannak benne. Először mindig **diagnosztizálj** (`show` parancsok), csak utána javíts.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>10.0.1.1"] --- R1["R1<br/>G0/0 10.0.1.254"]
    R1 -- "S0/0/0 ↔ S0/0/0<br/>192.168.12.0/30" --- R2
    R2["R2<br/>.1"] --- SW3(["SW3<br/>192.168.245.0/29"])
    R4["R4<br/>.2"] --- SW3
    R5["R5<br/>.3"] --- SW3
    R4 -- "G0/1 ↔ G0/1<br/>192.168.34.0/30" --- R3["R3<br/>G0/0 10.0.2.254"]
    R3 --- PC2["PC2<br/>10.0.2.1"]
    R5 -- "G0/0/0<br/>203.0.113.0/30" --- ISP["ISPR1<br/>8.8.8.8"]
```

| Eszköz | Interfész | IP |
|---|---|---|
| R1 | G0/0 / S0/0/0 | 10.0.1.254/24 / 192.168.12.1/30 |
| R2 | S0/0/0 / G0/0 | 192.168.12.2/30 / 192.168.245.1/29 |
| R4 | G0/0 / G0/1 | 192.168.245.2/29 / 192.168.34.2/30 |
| R5 | G0/0 / G0/0/0 | 192.168.245.3/29 / 203.0.113.1/30 |
| R3 | G0/1 / G0/0 | 192.168.34.1/30 / 10.0.2.254/24 |
| ISPR1 | G0/0/0 / Lo0 | 203.0.113.2/30 / 8.8.8.8/32 |

---

## Feladat

1. Az R1–R2 kapcsolat új.
   - Állítsd be a **serial** kapcsolatot R1 és R2 között (**clock rate 128000**).
   - Állítsd be az **OSPF**-et R1-en és R2-n.
2. Csak R3-nak van route-ja a **10.0.2.0/24** felé. Miért? Javítsd.
3. R2 és R4 nem lesz OSPF szomszéd **R5**-tel. Miért? Javítsd.
4. PC1 és PC2 nem éri el a **8.8.8.8** külső szervert. Miért? Javítsd.
5. Vizsgáld meg az **LSDB**-t. Milyen LSA-k vannak benne?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Serial link és OSPF

A **clock rate** a **DCE** oldalon kell. Hogy melyik oldal az, kiderül:

```text
R1# show controllers s0/0/0
Interface Serial0/0/0
Hardware is PowerQUICC MPC860
DCE V.35, clock rate 2000000
```

```text
R1(config)# interface s0/0/0
R1(config-if)# ip address 192.168.12.1 255.255.255.252
R1(config-if)# clock rate 128000        ! csak ha R1 a DCE oldal
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# network 10.0.1.254 0.0.0.0 area 0
R1(config-router)# network 192.168.12.1 0.0.0.0 area 0
R1(config-router)# passive-interface g0/0

R2(config)# interface s0/0/0
R2(config-if)# ip address 192.168.12.2 255.255.255.252
R2(config-if)# clock rate 128000        ! csak ha R2 a DCE oldal
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# router ospf 1
R2(config-router)# network 192.168.12.2 0.0.0.0 area 0
```

> A serial link alapértelmezett OSPF network type-ja **point-to-point** – nincs DR/BDR választás.

### 2. Csak R3 látja a 10.0.2.0/24-et

**Ok:** **network type eltérés** az R3–R4 linken.

```text
R3# show ip ospf interface g0/1
  Network Type POINT_TO_POINT, Cost: 1
R4# show ip ospf interface g0/1
  Network Type BROADCAST, Cost: 1
```

R3 G0/1-en `ip ospf network point-to-point` van, R4 G0/1-en az alapértelmezett broadcast. A szomszédság felépülhet, de az LSA-k inkonzisztensek (R4 DR-re/Type 2 LSA-ra számít, R3 nem), így a route-ok nem számolódnak ki.

```text
R3(config)# interface g0/1
R3(config-if)# no ip ospf network point-to-point
```

> Alternatíva: mindkét oldalon `ip ospf network point-to-point` – ez egy két routeres Ethernet linken jobb is (nincs DR/BDR, gyorsabb). A lényeg: **egyezzen**.

### 3. R5 nem szomszéd

**Ok:** **Hello/Dead timer eltérés**. R5 G0/0: hello 5, dead 20; R2 és R4: alapértelmezett 10/40.

```text
R5# show ip ospf interface g0/0
  Timer intervals configured, Hello 5, Dead 20, Wait 20, Retransmit 5
```

```text
R5(config)# interface g0/0
R5(config-if)# no ip ospf hello-interval
R5(config-if)# no ip ospf dead-interval
```

### 4. Nincs internet

**Ok:** R5-ön van `default-information originate`, de **nincs default route** a routing táblájában, így nem hirdet semmit.

```text
R5(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

Ezután a többi routeren megjelenik az `O*E2 0.0.0.0/0` route, és PC1/PC2 eléri a 8.8.8.8-at (ISPR1-en van visszaút: default route R5 felé).

### 5. LSDB

```text
R2# show ip ospf database
```

| LSA típus | Ki generálja | Itt |
|---|---|---|
| **Type 1 – Router LSA** | Minden router | R1, R2, R3, R4, R5 (5 db) |
| **Type 2 – Network LSA** | A DR, multi-access szegmensen | 192.168.245.0/29 szegmens, és (a broadcast javítás után) az R3–R4 link |
| **Type 5 – AS External LSA** | ASBR | R5 default route-ja (0.0.0.0/0) |

> A serial (point-to-point) linken nincs DR, ezért ahhoz nincs Type 2 LSA.

</details>

---

## Ellenőrzés

```text
R2# show ip ospf neighbor
R4# show ip route ospf
R1# show ip route
PC1> ping 10.0.2.1
PC1> ping 8.8.8.8
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Serial link down | `show ip interface brief`, `show controllers s0/0/0` (DCE/clock rate) |
| Szomszédság nem jön létre | `show ip ospf interface` – area, hello/dead, network type, mask |
| Nincs default route | `show ip route` az ASBR-en (van-e S* route?) |

---

## Mit tanultam?

- Serial linknél a **DCE** oldal adja a clock rate-et.
- Szomszédsághoz egyeznie kell: **area, subnet/mask, hello/dead timer, authentication, (network type)**, és a router ID-k legyenek egyediek.
- `default-information originate` csak meglévő default route-tal működik (vagy `always` kulcsszóval).
- LSA típusok: Type 1 (router), Type 2 (network/DR), Type 5 (external).

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

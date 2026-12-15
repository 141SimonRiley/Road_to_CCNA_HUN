# Day 25 Lab – EIGRP Configuration

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 25 – RIP & EIGRP](../README.md) |
| **Lab fájl** | [`Day25_Lab_EIGRP_Configuration.pkt`](Day25_Lab_EIGRP_Configuration.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 35–45 perc |
| **Cél** | Négy routeres hálózat alapkonfigurációja (hostname, IP, loopback), EIGRP (AS 100) beállítása passive interfészekkel, majd **unequal-cost load-balancing** a `variance` paranccsal. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day25_Lab_EIGRP_Configuration.pkt`.
3. A routerek **üresek** (hostname `Router`, interfészek leállítva) – mindent neked kell beállítanod.
4. PC1 IP-címét (192.168.4.1/24, GW 192.168.4.254) ellenőrizd, és ha kell, állítsd be.

---

## Topológia

```mermaid
flowchart LR
    R1["R1<br/>Lo0 1.1.1.1/32"] -- "G0/0 ↔ G0/0<br/>10.0.12.0/30" --- R2["R2<br/>Lo0 2.2.2.2/32"]
    R1 -- "F1/0 ↔ F1/0<br/>10.0.13.0/30" --- R3["R3<br/>Lo0 3.3.3.3/32"]
    R2 -- "F1/0 ↔ F1/0<br/>10.0.24.0/30" --- R4["R4<br/>Lo0 4.4.4.4/32"]
    R3 -- "F2/0 ↔ F2/0<br/>10.0.34.0/30" --- R4
    R4 -- "G0/0<br/>.254" --- SW1["SW1"] --- PC1["PC1<br/>192.168.4.1/24"]
```

| Link | Alacsonyabb sorszámú router | Magasabb sorszámú router |
|---|---|---|
| R1 G0/0 – R2 G0/0 (10.0.12.0/30) | R1 .1 | R2 .2 |
| R1 F1/0 – R3 F1/0 (10.0.13.0/30) | R1 .1 | R3 .2 |
| R2 F1/0 – R4 F1/0 (10.0.24.0/30) | R2 .1 | R4 .2 |
| R3 F2/0 – R4 F2/0 (10.0.34.0/30) | R3 .1 | R4 .2 |
| R4 G0/0 – LAN (192.168.4.0/24) | R4 .254 | – |

---

## Feladat

1. Állítsd be a **hostname**-eket és az **IP-címeket**, kapcsold be az interfészeket.
2. Hozz létre **loopback** interfészt minden routeren (R1: 1.1.1.1/32, R2: 2.2.2.2/32, …).
3. Állítsd be az **EIGRP**-t (AS 100) minden routeren:
   - kapcsold ki az **auto-summary**-t,
   - engedélyezd az EIGRP-t minden interfészen (a loopbackeken is),
   - állíts be **passive interface**-t, ahol indokolt (a loopbackeken is).
4. Állítsd be R1-en az **unequal-cost load-balancing**-ot a 192.168.4.0/24 felé.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–2. Alapkonfiguráció (R1 példa, a többi ugyanígy)

```text
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# interface f1/0
R1(config-if)# ip address 10.0.13.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# interface loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

R4-en a LAN interfész: `interface g0/0` → `ip address 192.168.4.254 255.255.255.0` → `no shutdown`.

### 3. EIGRP

```text
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.12.0 0.0.0.3
R1(config-router)# network 10.0.13.0 0.0.0.3
R1(config-router)# network 1.1.1.1 0.0.0.0
R1(config-router)# passive-interface loopback0

R2(config)# router eigrp 100
R2(config-router)# no auto-summary
R2(config-router)# network 10.0.12.0 0.0.0.3
R2(config-router)# network 10.0.24.0 0.0.0.3
R2(config-router)# network 2.2.2.2 0.0.0.0
R2(config-router)# passive-interface loopback0

R3(config)# router eigrp 100
R3(config-router)# no auto-summary
R3(config-router)# network 10.0.13.0 0.0.0.3
R3(config-router)# network 10.0.34.0 0.0.0.3
R3(config-router)# network 3.3.3.3 0.0.0.0
R3(config-router)# passive-interface loopback0

R4(config)# router eigrp 100
R4(config-router)# no auto-summary
R4(config-router)# network 10.0.24.0 0.0.0.3
R4(config-router)# network 10.0.34.0 0.0.0.3
R4(config-router)# network 192.168.4.0 0.0.0.255
R4(config-router)# network 4.4.4.4 0.0.0.0
R4(config-router)# passive-interface loopback0
R4(config-router)# passive-interface g0/0
```

> Az AS számnak **minden routeren egyeznie kell** (100), különben nem lesznek szomszédok. R4 G0/0 passive, mert a LAN-on nincs EIGRP-szomszéd.

### 4. Unequal-cost load-balancing

Nézd meg R1 topológiatábláját:

```text
R1# show ip eigrp topology
P 192.168.4.0/24, 1 successors, FD is 28672
        via 10.0.12.2 (28672/28416), GigabitEthernet0/0
        via 10.0.13.2 (30976/28416), FastEthernet1/0
```

- **Successor:** R2-n át (FD **28672**).
- R3-on át: metrika **30976**, **Reported Distance 28416 < FD 28672** → teljesül a feasibility condition, tehát **feasible successor**.
- Alapból csak a successor kerül a routing táblába (variance 1).

```text
R1(config)# router eigrp 100
R1(config-router)# variance 2
```

A `variance 2` azt jelenti: a FS metrikája legfeljebb a FD **2-szerese** lehet (30976 < 2 × 28672 = 57344). Ezután mindkét route bekerül a táblába, a metrikával arányos forgalommegosztással.

> A konkrét metrika-értékek PT-verziótól függően kicsit eltérhetnek – a lényeg, hogy RD < FD, és a variance × FD nagyobb legyen, mint a FS metrikája.

</details>

---

## Ellenőrzés

```text
R1# show ip eigrp neighbors
R1# show ip protocols
R1# show ip route eigrp
D    192.168.4.0/24 [90/28672] via 10.0.12.2, GigabitEthernet0/0
                    [90/30976] via 10.0.13.2, FastEthernet1/0
PC1> ping 1.1.1.1
```

| Ha nem megy… | Valószínű ok |
|---|---|
| Nincs szomszéd | Eltérő AS szám, rossz wildcard, interfész `shutdown`, vagy passive a routerek közti interfészen |
| A loopbackek nem látszanak | Kimaradt a loopback `network` parancsa |
| `variance` után sincs két route | A második út nem feasible successor (RD ≥ FD), vagy túl kicsi a variance |

---

## Mit tanultam?

- `router eigrp <AS>`, `no auto-summary`, `network <cím> <wildcard>`, `passive-interface`.
- **Feasibility condition:** a szomszéd RD-je kisebb legyen a successor FD-jénél → feasible successor (loop-mentes tartalék).
- **variance N:** unequal-cost load-balancing csak feasible successorokkal.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

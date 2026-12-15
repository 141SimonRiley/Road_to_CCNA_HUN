# Day 53 Lab – GRE Tunnels (GRE alagút)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 53 – WAN Architectures](../README.md) |
| **Lab fájl** | [`Day53_Lab_GRE_Tunnels.pkt`](Day53_Lab_GRE_Tunnels.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Két telephely összekötése egy szolgáltatói hálózaton át **GRE tunnellel**, és **OSPF** futtatása a tunnelen keresztül. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day53_Lab_GRE_Tunnels.pkt`.
3. A szolgáltatói routerek (SPR1, SPR2) be vannak állítva (EIGRP), ezekhez **nincs hozzáférésed** (enable secret). Neked csak R1-et és R2-t kell konfigurálnod. Nézd meg a videót a megoldáshoz.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>10.0.1.100"] --- SW1["SW1"] -- "10.0.1.0/24" --- R1["R1<br/>G0/0 .1"]
    R1 -- "G0/0/0 .2 ↔ .1<br/>100.0.0.0/30" --- SPR1["SPR1"]
    SPR1 -- "10.0.0.0/24" --- SPR2["SPR2"]
    SPR2 -- "G0/0/0 .1 ↔ .2<br/>200.0.0.0/30" --- R2["R2<br/>G0/0 .1"]
    R2 -- "10.0.2.0/24" --- SW2["SW2"] --- PC2["PC2<br/>10.0.2.100"]
    R1 <-. "GRE Tunnel0<br/>192.168.1.0/30 (.1 ↔ .2)" .-> R2
```

---

## Feladat

1. Állíts be egy **GRE tunnelt** R1 és R2 között.
2. Állíts be **OSPF**-et R1 és R2 tunnel interfészein, hogy PC1 és PC2 kommunikálni tudjon.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 0. Elérhetőség a szolgáltatói hálózaton át

A tunnel végpontjainak (100.0.0.2 és 200.0.0.2) el kell érniük egymást. Mivel a szolgáltató hálózatához nincs hozzáférésünk, mindkét routeren **default route** kell a szolgáltató felé:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 100.0.0.1
R2(config)# ip route 0.0.0.0 0.0.0.0 200.0.0.1
R1# ping 200.0.0.2
```

> A privát 10.0.x.0/24 LAN-okat a szolgáltató nem routolja: ezért kell a tunnel.

### 1. GRE tunnel

```text
R1(config)# interface tunnel 0
R1(config-if)# ip address 192.168.1.1 255.255.255.252
R1(config-if)# tunnel source g0/0/0
R1(config-if)# tunnel destination 200.0.0.2

R2(config)# interface tunnel 0
R2(config-if)# ip address 192.168.1.2 255.255.255.252
R2(config-if)# tunnel source g0/0/0
R2(config-if)# tunnel destination 100.0.0.2
```

> Az alapértelmezett tunnel mode **GRE IP** (`tunnel mode gre ip`), ezt nem kell megadni.

```text
R1# show interfaces tunnel 0
Tunnel0 is up, line protocol is up
R1# ping 192.168.1.2
```

### 2. OSPF a tunnelen

```text
R1(config)# router ospf 1
R1(config-router)# network 192.168.1.0 0.0.0.3 area 0
R1(config-router)# network 10.0.1.0 0.0.0.255 area 0
R1(config-router)# passive-interface g0/0

R2(config)# router ospf 1
R2(config-router)# network 192.168.1.0 0.0.0.3 area 0
R2(config-router)# network 10.0.2.0 0.0.0.255 area 0
R2(config-router)# passive-interface g0/0
```

> Az internet felé néző interfészeket **ne** vedd fel az OSPF-be. Ha a tunnel destination címét a tunnelen át tanulná meg a router (**recursive routing**), a tunnel leállna.

```text
R1# show ip ospf neighbor          ← szomszéd a Tunnel0-n
R1# show ip route ospf
O  10.0.2.0/24 [110/1001] via 192.168.1.2, Tunnel0
PC1> ping 10.0.2.100
PC1> tracert 10.0.2.100            ← a szolgáltatói hopok nem látszanak, csak a tunnel túlsó vége
```

</details>

---

## Ellenőrzés

```text
R1# show interfaces tunnel 0
R1# show ip ospf neighbor
R1# show ip route
PC1> tracert 10.0.2.100
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Tunnel0 down | Van route a tunnel destination felé? Jó a `tunnel source` / `destination`? |
| Nincs OSPF szomszéd | A tunnel subnet benne van az OSPF-ben mindkét oldalon? |
| A tunnel fel-le ugrál | Recursive routing: a destinationt a tunnelen át tanulta meg |

---

## Mit tanultam?

- A **GRE** bármilyen L3 forgalmat (multicast, routing protokollok is) becsomagol egy új IP fejlécbe; **nem titkosít**.
- Titkosításhoz **GRE over IPsec** kell (site-to-site VPN).
- Tunnel interfész: `tunnel source` + `tunnel destination` + IP-cím.
- A szolgáltatói hálózat a tunnelen belülről **egyetlen hopnak** látszik.

> **Saját jegyzet:** mit mutatott a tracert a tunnelen át?

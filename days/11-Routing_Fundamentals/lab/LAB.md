# Day 11 Labs – Static Routes (Statikus útvonalak konfigurálása és hibakeresése)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 11 – Routing Fundamentals & Static Routing](../README.md) |
| **Lab fájlok** | **Lab 1:** [`Day11_Lab1_Configuring_Static_Routes.pkt`](Day11_Lab1_Configuring_Static_Routes.pkt) · **Lab 2:** [`Day11_Lab2_Troubleshooting_Static_Routes.pkt`](Day11_Lab2_Troubleshooting_Static_Routes.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | Lab 1: 30–40 perc · Lab 2: 15–25 perc |
| **Cél** | Lab 1: routerek és PC-k címzése, statikus útvonalak beállítása PC1 és PC2 között. Lab 2: egy meglévő, hibás konfigurációban routeronként egy hiba megtalálása és javítása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → előbb a Lab 1, utána a Lab 2 `.pkt`.
3. **Router:** *CLI* fül. **PC:** *Desktop* → *IP Configuration* / *Command Prompt*.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.
5. **Mentsd el** a megoldásodat külön néven.

---

## Topológia (mindkét labban azonos)

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.1"] -- "F0/1" --- SW1["SW1"]
    SW1 -- "G0/1 ↔ G0/1" --- R1(("R1"))
    R1 -- "G0/0 .1 ↔ G0/0 .2<br/>192.168.12.0/24" --- R2(("R2"))
    R2 -- "G0/1 .2 ↔ G0/0 .3<br/>192.168.13.0/24" --- R3(("R3"))
    R3 -- "G0/1 ↔ G0/1" --- SW2["SW2"]
    SW2 -- "F0/1" --- PC2["PC2<br/>192.168.3.1"]
```

| Eszköz | Interfész | IP-cím | Hálózat |
|---|---|---|---|
| PC1 | F0 | 192.168.1.1 | 192.168.1.0/24 |
| R1 | G0/1 | 192.168.1.254 | 192.168.1.0/24 |
| R1 | G0/0 | 192.168.12.1 | 192.168.12.0/24 |
| R2 | G0/0 | 192.168.12.2 | 192.168.12.0/24 |
| R2 | G0/1 | 192.168.13.2 | 192.168.13.0/24 |
| R3 | G0/0 | 192.168.13.3 | 192.168.13.0/24 |
| R3 | G0/1 | 192.168.3.254 | 192.168.3.0/24 |
| PC2 | F0 | 192.168.3.1 | 192.168.3.0/24 |

---

# Lab 1 – Configuring Static Routes

## Feladat

Egyik eszközön sincs előzetes konfiguráció.

1. Konfiguráld a **PC-ket és a routereket** a topológia szerint (hostname, IP-címek stb.). Ne felejtsd el a PC-ken a **default gatewayt**! (A switcheket nem kell konfigurálni.)
2. Állíts be **statikus útvonalakat** a routereken úgy, hogy **PC1 sikeresen pingelje PC2-t**.

> **Gondold végig előre:** melyik router melyik távoli hálózatot nem ismeri? Ne felejtsd el a **visszautat**!

## Megoldás – Lab 1

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Hiányzó útvonalak

| Router | Közvetlenül ismeri | Kell még | Next hop |
|---|---|---|---|
| R1 | 192.168.1.0, 192.168.12.0 | 192.168.3.0/24 | 192.168.12.2 |
| R2 | 192.168.12.0, 192.168.13.0 | 192.168.1.0/24, 192.168.3.0/24 | 192.168.12.1, 192.168.13.3 |
| R3 | 192.168.13.0, 192.168.3.0 | 192.168.1.0/24 | 192.168.13.2 |

### R1

```text
Router(config)# hostname R1
R1(config)# interface g0/1
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# interface g0/0
R1(config-if)# ip address 192.168.12.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.12.2
```

### R2

```text
Router(config)# hostname R2
R2(config)# interface g0/0
R2(config-if)# ip address 192.168.12.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# interface g0/1
R2(config-if)# ip address 192.168.13.2 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.12.1
R2(config)# ip route 192.168.3.0 255.255.255.0 192.168.13.3
```

### R3

```text
Router(config)# hostname R3
R3(config)# interface g0/0
R3(config-if)# ip address 192.168.13.3 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# interface g0/1
R3(config-if)# ip address 192.168.3.254 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit
R3(config)# ip route 192.168.1.0 255.255.255.0 192.168.13.2
```

### PC-k

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC2 | 192.168.3.1 | 255.255.255.0 | 192.168.3.254 |

### Ellenőrzés

```text
R2# show ip route
...
S    192.168.1.0/24 [1/0] via 192.168.12.1
C    192.168.12.0/24 is directly connected, GigabitEthernet0/0
L    192.168.12.2/32 is directly connected, GigabitEthernet0/0
C    192.168.13.0/24 is directly connected, GigabitEthernet0/1
L    192.168.13.2/32 is directly connected, GigabitEthernet0/1
S    192.168.3.0/24 [1/0] via 192.168.13.3

C:\> ping 192.168.3.1
Reply from 192.168.3.1: bytes=32 time<1ms TTL=125
```

**TTL=125** → 128 − 3 router. Az első 1–2 csomag ARP miatt elveszhet.

> Az R1-et és R3-at egy **default route**-tal is meg lehetne oldani (`ip route 0.0.0.0 0.0.0.0 <next-hop>`), mert mindkettőnek egyetlen kijárata van.

</details>

---

# Lab 2 – Troubleshooting Static Routes

## Feladat

PC1 és PC2 **nem tudják pingelni** egymást. **Mindegyik routeren pontosan egy** hibás beállítás van. Találd meg és javítsd ki őket! A lab akkor kész, ha PC1 és PC2 pingeli egymást.

> **Tipp:** routerenként nézd meg: `show ip interface brief`, `show ip route`, `show running-config`. Vesd össze a topológia-táblázattal.

## Megoldás – Lab 2

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### A három hiba

| Router | Hiba | Miért rossz? | Javítás |
|---|---|---|---|
| **R1** | `ip route 192.168.3.0 255.255.255.0 192.168.12.3` | A next hop **.3**, de R2 címe **192.168.12.2** (.3 nem létezik) | Next hop → 192.168.12.2 |
| **R2** | `ip route 192.168.3.0 255.255.255.0 GigabitEthernet0/0` | Rossz **exit interface**: G0/0 R1 felé néz, a 192.168.3.0 R3 felé (G0/1) van | Next hop → 192.168.13.3 |
| **R3** | G0/0: `ip address 192.168.23.3 255.255.255.0` | Rossz **interfész-IP**: a link 192.168.13.0/24, így R3 nem éri el R2-t | IP → 192.168.13.3 |

### Javítás

```text
R1(config)# no ip route 192.168.3.0 255.255.255.0 192.168.12.3
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.12.2

R2(config)# no ip route 192.168.3.0 255.255.255.0 GigabitEthernet0/0
R2(config)# ip route 192.168.3.0 255.255.255.0 192.168.13.3

R3(config)# interface g0/0
R3(config-if)# ip address 192.168.13.3 255.255.255.0
```

> Az `ip address` parancs **felülírja** a régi címet, a hibás statikus útvonalat viszont **`no ip route …`**-tal törölni kell, különben mindkettő a konfigurációban marad.

### Hogyan lehetett megtalálni?

- R1 `show ip route`: a statikus útvonal ugyan bekerül (a 192.168.12.0/24 elérhető), de a .3-as next hop **nem válaszol ARP-ra**, így a csomag elveszik.
- R2 `show ip route`: `S 192.168.3.0/24 is directly connected, GigabitEthernet0/0` → rossz irány.
- R3 `show ip interface brief`: G0/0 = 192.168.**23**.3 → nem egyezik R2 címével; ráadásul R3 statikus útvonalának next hopja (192.168.13.2) így nem is érhető el, ezért **az útvonal sem kerül be** a routing táblába.

</details>

---

## Ellenőrzés

- Mindhárom routeren `show ip route`: van **S** útvonal a távoli PC-hálózat(ok)ra, a helyes next hoppal.
- PC1 → PC2 és PC2 → PC1 **ping sikeres**.
- `tracert 192.168.3.1` PC1-ről: 192.168.1.254 → 192.168.12.2 → 192.168.13.3 → 192.168.3.1.

| Ha nem megy | Mit nézz meg? |
|---|---|
| Csak egy irányba „menne” | Hiányzik a **visszaút** valamelyik routeren |
| Az S útvonal nem jelenik meg | A next hop nem érhető el (rossz IP vagy down interfész) |
| PC nem éri el a gatewayt | PC IP / maszk / gateway, router port `no shutdown` |

---

## Mit tanultam?

- Statikus routingnál **minden útba eső routeren, mindkét irányra** kell útvonal.
- A next hopnak egy **közvetlenül csatlakozó** hálózatban, **létező** címnek kell lennie.
- Hibakeresés sorrendje: **interfészek → routing tábla → konfiguráció**, routerről routerre.
- Rossz statikus útvonalat `no ip route …`-tal kell törölni.

> **Saját jegyzet:** ide írd, melyik hibát találtad meg utoljára, és miért.

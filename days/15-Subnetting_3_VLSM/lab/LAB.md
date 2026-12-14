# Day 15 Lab – VLSM (Változó hosszúságú alhálózatok a gyakorlatban)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 15 – Subnetting (Part 3 – VLSM)](../README.md) · [Day 11 – Static Routing](../../11-Routing_Fundamentals/README.md) |
| **Lab fájl** | [`Day15_Lab_VLSM.pkt`](Day15_Lab_VLSM.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 40–50 perc |
| **Cél** | A 192.168.5.0/24 hálózat VLSM-mel való felosztása négy LAN-ra és egy point-to-point linkre, a címek beállítása, majd statikus útvonalak, hogy minden PC elérje egymást. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day15_Lab_VLSM.pkt`.
3. **Először papíron** készítsd el a címtervet (VLSM táblázat), csak utána konfigurálj.
4. **Router:** *CLI* fül. **PC:** *Desktop* → *IP Configuration*.
5. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>LAN1: 45 hoszt"] --- SW1["SW1"]
    SW1 -- "G0/0" --- R1(("R1"))
    PC2["PC2<br/>LAN2: 64 hoszt"] --- SW2["SW2"]
    SW2 -- "G0/1" --- R1
    R1 -- "G0/0/0 ↔ G0/0/0<br/>point-to-point (fiber)" --- R2(("R2"))
    R2 -- "G0/0" --- SW3["SW3"]
    SW3 --- PC3["PC3<br/>LAN3: 14 hoszt"]
    R2 -- "G0/1" --- SW4["SW4"]
    SW4 --- PC4["PC4<br/>LAN4: 9 hoszt"]
```

| LAN | Router interfész | Hosztigény |
|---|---|---|
| LAN1 | R1 G0/0 | 45 |
| LAN2 | R1 G0/1 | 64 |
| LAN3 | R2 G0/0 | 14 |
| LAN4 | R2 G0/1 | 9 |
| P2P | R1 G0/0/0 ↔ R2 G0/0/0 | 2 |

---

## Feladat

1. Bontsd fel a **192.168.5.0/24** hálózatot úgy, hogy minden LAN-nak (és az R1–R2 **point-to-point** linknek) elég cím jusson.
2. Minden LAN-ban a **PC** kapja az **első használható** címet.
3. Minden LAN-ban a **router interfésze** kapja az **utolsó használható** címet.
4. Állíts be **statikus útvonalakat** mindkét routeren, hogy **minden PC pingelje egymást**.

> **Gondold végig előre:** a hosztigényhez add hozzá a **router interfészét** is! Elég-e a /26 a 64 hosztnak? És a /28 a 14-nek?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. VLSM terv (legnagyobbtól a legkisebbig)

| LAN | Hoszt + router | Prefix | Használható | Miért? |
|---|---|---|---|---|
| LAN2 | 64 + 1 = 65 | **/25** | 126 | /26 = 62, kevés |
| LAN1 | 45 + 1 = 46 | **/26** | 62 | |
| LAN3 | 14 + 1 = 15 | **/27** | 30 | /28 = 14, kevés! |
| LAN4 | 9 + 1 = 10 | **/28** | 14 | |
| P2P | 2 | **/30** | 2 | |

| LAN | Alhálózat | Maszk | PC (első) | Router (utolsó) | Broadcast |
|---|---|---|---|---|---|
| LAN2 | 192.168.5.0/25 | 255.255.255.128 | 192.168.5.1 | 192.168.5.126 | .127 |
| LAN1 | 192.168.5.128/26 | 255.255.255.192 | 192.168.5.129 | 192.168.5.190 | .191 |
| LAN3 | 192.168.5.192/27 | 255.255.255.224 | 192.168.5.193 | 192.168.5.222 | .223 |
| LAN4 | 192.168.5.224/28 | 255.255.255.240 | 192.168.5.225 | 192.168.5.238 | .239 |
| P2P | 192.168.5.240/30 | 255.255.255.252 | R1: .241 | R2: .242 | .243 |

> A két csapda: a **64 hoszt** és a **14 hoszt** pont 2ⁿ, illetve 2ⁿ − 2 értékű, de a router címével együtt már nem fér bele a kisebb alhálózatba.

### 2. R1

```text
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.5.190 255.255.255.192
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# ip address 192.168.5.126 255.255.255.128
R1(config-if)# no shutdown
R1(config-if)# interface g0/0/0
R1(config-if)# ip address 192.168.5.241 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ip route 192.168.5.192 255.255.255.224 192.168.5.242
R1(config)# ip route 192.168.5.224 255.255.255.240 192.168.5.242
```

### 3. R2

```text
Router(config)# hostname R2
R2(config)# interface g0/0
R2(config-if)# ip address 192.168.5.222 255.255.255.224
R2(config-if)# no shutdown
R2(config-if)# interface g0/1
R2(config-if)# ip address 192.168.5.238 255.255.255.240
R2(config-if)# no shutdown
R2(config-if)# interface g0/0/0
R2(config-if)# ip address 192.168.5.242 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 192.168.5.0 255.255.255.128 192.168.5.241
R2(config)# ip route 192.168.5.128 255.255.255.192 192.168.5.241
```

> Alternatíva: R2-n a két R1 mögötti hálózat egy összevont útvonallal is lefedhető (`ip route 192.168.5.0 255.255.255.0 192.168.5.241`), mert a longest prefix match miatt a saját, specifikusabb connected hálózatai továbbra is elsőbbséget kapnak. Vagy mindkét routeren default route.

### 4. PC-k

| PC | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC1 | 192.168.5.129 | 255.255.255.192 | 192.168.5.190 |
| PC2 | 192.168.5.1 | 255.255.255.128 | 192.168.5.126 |
| PC3 | 192.168.5.193 | 255.255.255.224 | 192.168.5.222 |
| PC4 | 192.168.5.225 | 255.255.255.240 | 192.168.5.238 |

</details>

---

## Ellenőrzés

- `show ip interface brief` mindkét routeren: minden használt interfész **up / up**, helyes IP-vel.
- `show ip route`: R1-en 2 db **S** útvonal (LAN3, LAN4), R2-n 2 db **S** (LAN1, LAN2), plusz a connected /25, /26, /27, /28, /30 hálózatok.
- Minden PC-ről **sikeres ping** a többi három PC-re.

| Ha nem megy | Mit nézz meg? |
|---|---|
| Egy PC a saját gatewayjét sem éri el | Maszk egyezik-e a routerével? Első/utolsó cím helyes? |
| Csak a saját routere mögötti PC-ket éri el | Statikus útvonal (és a túloldali visszaút) |
| A P2P link down | G0/0/0 `no shutdown` mindkét oldalon |

---

## Mit tanultam?

- VLSM: **legnagyobbtól a legkisebbig**, mindig a következő szabad címtől.
- A hosztigényhez a **router interfészét is hozzá kell adni**: 64 hoszt → /25, 14 hoszt → /27.
- Az eltérő maszkokat pontosan kell beírni: a PC és a router maszkja **egyezzen**.
- Statikus útvonalaknál a cél-hálózatot a **saját maszkjával** kell megadni.

> **Saját jegyzet:** ide írd, melyik alhálózatot számoltad el elsőre.

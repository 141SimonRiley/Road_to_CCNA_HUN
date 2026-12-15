# Day 24 Lab – Floating Static Routes

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 24 – Dynamic Routing](../README.md) |
| **Lab fájl** | [`Day24_Lab_Floating_Static_Routes.pkt`](Day24_Lab_Floating_Static_Routes.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–30 perc |
| **Cél** | A routing tábla értelmezése (dinamikus és statikus route-ok), az Administrative Distance szerepe, valamint **floating static route** beállítása tartalék útvonalként. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day24_Lab_Floating_Static_Routes.pkt`.
3. R1 és R2 már futtat egy dinamikus routing protokollt, és van default route-juk az internet felé.
4. Az 1. feladatnál csak **nézelődj** (`show ip route`), még ne konfigurálj.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>10.0.1.1"] --- R1
    R1["R1<br/>LAN 10.0.1.254"] -- "G0/2/0<br/>10.0.0.0/30<br/>(.1 – .2)" --- R2["R2<br/>LAN 10.0.2.254"]
    R2 --- SRV1["SRV1<br/>10.0.2.1"]
    R1 -- "203.0.113.0/30<br/>R1 .2 – SPR1 .1" --- SPR1["SPR1"]
    R2 -- "203.0.113.4/30<br/>R2 .6 – SPR2 .5" --- SPR2["SPR2"]
    SPR1 --- SP(("Szolgáltatói<br/>WAN"))
    SPR2 --- SP
    R1 -- "default → 203.0.113.9" --- ISP1["ISPBR1"]
    R2 -- "default → 203.0.113.13" --- ISP2["ISPBR2"]
    ISP1 --- NET(("Internet<br/>1.1.1.1"))
    ISP2 --- NET
```

A közvetlen R1–R2 link a fő útvonal; a szolgáltatói WAN (SPR1–SPR2) a **tartalék**.

---

## Feladat

1. Nézd meg R1 és R2 routing tábláját.
   - Milyen **dinamikus routing protokollt** használnak?
   - Milyen route-ot használ R1, ha PC1 csomagot küld **SRV1**-nek (10.0.2.1)?
   - Milyen route-ot használ R1, ha PC1 csomagot küld **1.1.1.1**-re?
2. Állíts be **floating static route**-ot R1-en és R2-n, hogy ha a közvetlen R1–R2 link kiesik, a LAN-ok közti forgalom a szolgáltatói WAN-on (SPR1/SPR2) menjen.
3. Teszteld: állítsd le a közvetlen linket, és nézd meg, mi változik.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Routing tábla

- A protokoll: **OSPF** (a route-ok `O` kóddal, `[110/x]` AD/metrikával jelennek meg).
- PC1 → SRV1 (10.0.2.1): R1 az OSPF route-ot használja: `O 10.0.2.0/24 [110/2] via 10.0.0.2, GigabitEthernet0/2/0`.
- PC1 → 1.1.1.1: nincs specifikus route, ezért a **default route** érvényes: `S* 0.0.0.0/0 [1/0] via 203.0.113.9` (ISPBR1 felé).

### 2. Floating static route

Az OSPF AD-je **110**, ezért a statikus route AD-jét ennél **nagyobbra** kell állítani (pl. 111), különben a statikus (AD 1) kiszorítaná az OSPF route-ot.

```text
R1(config)# ip route 10.0.2.0 255.255.255.0 203.0.113.1 111
R2(config)# ip route 10.0.1.0 255.255.255.0 203.0.113.5 111
```

```text
R1# show ip route static
S*   0.0.0.0/0 [1/0] via 203.0.113.9
```

> A floating static route **nem jelenik meg** a routing táblában, amíg az OSPF route él – a `show running-config`-ban viszont ott van.

### 3. Teszt

```text
R1(config)# interface g0/2/0
R1(config-if)# shutdown
R1# show ip route
S    10.0.2.0/24 [111/0] via 203.0.113.1
```

Az OSPF route eltűnt, a floating static route bekerült (AD **111**). PC1-ről SRV1 továbbra is pingelhető (`tracert 10.0.2.1` a szolgáltatói WAN-on át megy). A `no shutdown` után az OSPF route visszaveszi a helyét.

</details>

---

## Ellenőrzés

```text
R1# show ip route
R1# show running-config | include ip route
PC1> tracert 10.0.2.1
```

| Ha nem megy… | Valószínű ok |
|---|---|
| A statikus route azonnal kiszorítja az OSPF-et | Lemaradt az AD (alapértelmezés 1), vagy 110-nél kisebb |
| A link leállítása után nincs kapcsolat | Csak az egyik routeren van floating route – a visszautat is be kell állítani |
| Rossz next hop | A next hop a **saját** WAN-szomszéd (R1-nél SPR1 203.0.113.1, R2-nél SPR2 203.0.113.5) |

---

## Mit tanultam?

- A routing táblába azonos prefixre a **legkisebb AD**-jű forrás route-ja kerül (OSPF 110, statikus 1).
- Floating static route = statikus route **megnövelt AD-vel**, csak akkor aktív, ha a fő route eltűnik.
- `ip route <hálózat> <maszk> <next-hop> <AD>`.

> **Saját jegyzet:** ide írd, mi okozott hibát elsőre.

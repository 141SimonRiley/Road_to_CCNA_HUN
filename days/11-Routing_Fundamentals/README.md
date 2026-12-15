# Day 11 – Routing Fundamentals & Static Routing (Útválasztási alapok és statikus routing)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 11 (Part 1 + Part 2) |
| **Témakör** | IP Connectivity – Routing Table / Static Routing |
| **Forrás** | [Day 11 Part 1 – Routing Fundamentals](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) · [Day 11 Part 2 – Static Routing](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A routing működésének megértése, a routing tábla (`show ip route`) olvasása, a connected és local route-ok, a **longest prefix match** szerinti útvonalválasztás, a default gateway szerepe, valamint statikus és default route-ok konfigurálása. |

> **Part 1 fejezetei:** What is routing? · R1 Pre-config (IP Addresses) · Routing Table (`show ip route`) · Connected and Local Routes · Route Selection · Route Selection Practice · Summary · Things we covered
>
> **Part 2 fejezetei:** Connected & Local routes · Default Gateway · Routing Packets between PC1 & PC4 · Static Routes: Planning · Static Routes: Configuration · PC1 to PC4 communication · Static Route configuration (exit interface) · Default Route · Things we covered

> 🧪 **Lab:** [Day 11 Labs – Configuring & Troubleshooting Static Routes](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

**1. rész – Routing Fundamentals**

1. [What is routing? – Mi a routing?](#1-what-is-routing--mi-a-routing)
2. [Routing Table – A routing tábla](#2-routing-table--a-routing-tábla)
3. [Connected and Local Routes – Közvetlen és helyi útvonalak](#3-connected-and-local-routes--közvetlen-és-helyi-útvonalak)
4. [Route Selection – Útvonalválasztás (longest prefix match)](#4-route-selection--útvonalválasztás-longest-prefix-match)

**2. rész – Static Routing**

5. [Default Gateway – Alapértelmezett átjáró](#5-default-gateway--alapértelmezett-átjáró)
6. [Static Routes: Planning – Statikus útvonalak tervezése](#6-static-routes-planning--statikus-útvonalak-tervezése)
7. [Static Routes: Configuration – Statikus útvonalak beállítása](#7-static-routes-configuration--statikus-útvonalak-beállítása)
8. [Static Route with exit interface – Kimenő interfész megadása](#8-static-route-with-exit-interface--kimenő-interfész-megadása)
9. [Default Route – Alapértelmezett útvonal](#9-default-route--alapértelmezett-útvonal)
10. [Network Engineer szempont – Mikor statikus routing?](#10-network-engineer-szempont--mikor-statikus-routing)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

# 1. rész – Routing Fundamentals

## 1. What is routing? – Mi a routing?

### Definíció

A **routing** az a folyamat, amely során a router meghatározza, **melyik úton** továbbítsa a csomagot a célja felé. A döntés alapja a csomag **cél IP-címe** és a router **routing táblája**.

A router a routing táblájába kétféleképpen kaphat útvonalat:

| Típus | Működés | Példa |
|---|---|---|
| **Dynamic routing** | A routerek **routing protokollal** osztják meg egymással az útvonalakat, és automatikusan választják ki a legjobbat. | OSPF, EIGRP, RIP (Day 24–28) |
| **Static routing** | Az útvonalakat a hálózati mérnök **kézzel** konfigurálja. | `ip route …` |

> **Fontos szabály:** ha a router olyan csomagot kap, amelynek a céljára **nincs illeszkedő útvonal** a routing táblában, a csomagot **eldobja**. (A switch ezzel szemben az ismeretlen unicastot elárasztja – flood.)

A jegyzet topológiája (mindkét részben ezt használjuk):

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.10/24"] --- R1(("R1"))
    R1 -- "192.168.12.0/30" --- R2(("R2"))
    R1 -- "192.168.13.0/30" --- R3(("R3"))
    R2 -- "192.168.24.0/30" --- R4(("R4"))
    R3 -- "192.168.34.0/30" --- R4
    R4 --- PC4["PC4<br/>192.168.4.10/24"]
```

| Router | Interfész | IP-cím | Kapcsolat |
|---|---|---|---|
| R1 | G0/0 | 192.168.12.1/30 | R2 felé |
| R1 | G0/1 | 192.168.13.1/30 | R3 felé |
| R1 | G0/2 | 192.168.1.254/24 | PC1 LAN |
| R2 | G0/0 | 192.168.12.2/30 | R1 felé |
| R2 | G0/1 | 192.168.24.1/30 | R4 felé |
| R4 | G0/1 | 192.168.24.2/30 | R2 felé |
| R4 | G0/0 | 192.168.34.2/30 | R3 felé |
| R4 | G0/2 | 192.168.4.254/24 | PC4 LAN |

---

## 2. Routing Table – A routing tábla

```text
R1# show ip route
Codes: L - local, C - connected, S - static, R - RIP, M - mobile, B - BGP
       D - EIGRP, EX - EIGRP external, O - OSPF, IA - OSPF inter area
       ...
Gateway of last resort is not set

      192.168.1.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.1.0/24 is directly connected, GigabitEthernet0/2
L        192.168.1.254/32 is directly connected, GigabitEthernet0/2
      192.168.12.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.12.0/30 is directly connected, GigabitEthernet0/0
L        192.168.12.1/32 is directly connected, GigabitEthernet0/0
      192.168.13.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.13.0/30 is directly connected, GigabitEthernet0/1
L        192.168.13.1/32 is directly connected, GigabitEthernet0/1
```

| Elem | Jelentés |
|---|---|
| **Codes** | A betűkód jelzi, honnan származik az útvonal (C, L, S, O, D…) |
| **Gateway of last resort** | Default route (lásd 9. fejezet); itt még nincs beállítva |
| `is variably subnetted` | Az adott (classful) hálózaton belül többféle prefixhosszú útvonal van |

> **Fontos:** a routing táblában csak olyan interfész útvonalai jelennek meg, amelyik **up/up** állapotban van és van IP-címe.

---

## 3. Connected and Local Routes – Közvetlen és helyi útvonalak

Amikor egy interfésznek IP-címet adsz és bekapcsolod, a router **automatikusan két** útvonalat vesz fel:

| Kód | Típus | Mire mutat? | Példa |
|---|---|---|---|
| **C** | **Connected** | Az interfészhez kapcsolódó **hálózatra** (network route) | `192.168.1.0/24` |
| **L** | **Local** | Magára az interfész **saját IP-címére** (host route, **/32**) | `192.168.1.254/32` |

```text
  ip address 192.168.1.254 255.255.255.0  →  C 192.168.1.0/24     (a hálózat)
                                           →  L 192.168.1.254/32   (a saját cím)
```

| Útvonal | Mit csinál a router a rá illeszkedő csomaggal? |
|---|---|
| **Connected** | Továbbítja a közvetlenül csatlakozó hálózatba (a célhoszt felé) |
| **Local** | **Saját magának** szól, nem továbbítja, hanem feldolgozza (pl. ping a routerre) |

> **Network Engineer szempont:** a **/32 host route** pontosan egy címre illeszkedik. A **/24 network route** egy 256 címből álló tartományra. Ugyanez a logika érvényes később a statikus és dinamikus útvonalakra is.

---

## 4. Route Selection – Útvonalválasztás (longest prefix match)

### Definíció

Ha a csomag cél IP-címére **több útvonal is illeszkedik**, a router a **legspecifikusabbat** választja, azaz azt, amelyiknek a **leghosszabb a prefixe**. Ez a **longest prefix match** elve.

Példa: a router a **192.168.1.254** címre kap csomagot.

| Útvonal | Illeszkedik? | Prefix |
|---|---|---|
| `192.168.1.0/24` (C) | Igen (192.168.1.0–255) | 24 |
| `192.168.1.254/32` (L) | Igen (pontosan ez a cím) | **32** ← nyer |

A router tehát a **local** útvonalat használja: a csomag neki szól.

### Route Selection Practice – Gyakorlás

Tegyük fel, hogy R1 routing táblájában ezek az útvonalak vannak:

```text
C   192.168.1.0/24    → G0/2
L   192.168.1.254/32  → G0/2
C   192.168.12.0/30   → G0/0
L   192.168.12.1/32   → G0/0
C   192.168.13.0/30   → G0/1
L   192.168.13.1/32   → G0/1
```

| Cél IP | Illeszkedő útvonal(ak) | Választott | Művelet |
|---|---|---|---|
| 192.168.1.10 | 192.168.1.0/24 | /24 | Továbbítás G0/2-n (PC1) |
| 192.168.1.254 | /24 és /32 | **/32** | Saját cím, feldolgozza |
| 192.168.12.2 | 192.168.12.0/30 | /30 | Továbbítás G0/0-n (R2) |
| 192.168.13.3 | 192.168.13.0/30 | /30 | Továbbítás G0/1-en (broadcast cím) |
| 192.168.4.10 | **nincs** | – | **Eldobja** |

> **CCNA vizsgafókusz:** a **longest prefix match** az egyik legfontosabb routing-szabály. Vizsgán gyakran adnak egy routing táblát és egy cél IP-t, és meg kell mondani, melyik útvonalat használja a router. Mindig a **leghosszabb illeszkedő prefix** nyer, függetlenül a sorrendtől.

### Összefoglalás (Part 1)

- A router a **cél IP** alapján, a **routing tábla** segítségével dönt.
- Interfész-konfigurálás után automatikusan létrejön egy **C** (hálózat) és egy **L** (/32 saját cím) útvonal.
- Több találat esetén a **leghosszabb prefix** nyer; ha nincs találat, a csomag **eldobásra** kerül.

---

# 2. rész – Static Routing

## 5. Default Gateway – Alapértelmezett átjáró

### Definíció

A végpontok (PC-k) is rendelkeznek egyszerű routing logikával: ha a cél **a saját hálózatukon kívül** van, a csomagot a **default gateway**nek küldik. Ez a helyi hálózat routerének az interfészcíme.

| PC | IP-cím | Default gateway |
|---|---|---|
| PC1 | 192.168.1.10/24 | 192.168.1.254 (R1 G0/2) |
| PC4 | 192.168.4.10/24 | 192.168.4.254 (R4 G0/2) |

A PC valójában egy **default route**-ot használ (`0.0.0.0/0`), amelynek a next hopja a gateway:

```text
C:\> route print
Network Destination   Netmask          Gateway          Interface
0.0.0.0               0.0.0.0          192.168.1.254    192.168.1.10
```

```mermaid
flowchart LR
    PC1["PC1"] -- "Cél: 192.168.4.10<br/>nem a saját hálózatom → gateway" --> R1(("R1<br/>192.168.1.254"))
```

> **Gyakorlati felhasználás:** ha egy PC a saját hálózatán belül eléri a gépeket, de kifelé nem, az egyik első gyanúsított a **rossz vagy hiányzó default gateway**.

---

## 6. Static Routes: Planning – Statikus útvonalak tervezése

Alapállapotban R1 csak a saját közvetlen hálózatait ismeri, így a **192.168.4.0/24** felé tartó csomagot **eldobja**. Minden útba eső routernek tudnia kell, merre van a cél, **mindkét irányban**!

Útvonal: **PC1 → R1 → R2 → R4 → PC4** (és vissza).

| Router | Ismeri (connected) | Hiányzó útvonal | Next hop |
|---|---|---|---|
| R1 | 192.168.1.0/24 | **192.168.4.0/24** | 192.168.12.2 (R2) |
| R2 | 192.168.12.0/30, 192.168.24.0/30 | **192.168.1.0/24** és **192.168.4.0/24** | 192.168.12.1 (R1) ill. 192.168.24.2 (R4) |
| R4 | 192.168.4.0/24 | **192.168.1.0/24** | 192.168.24.1 (R2) |

> **CCNA vizsgafókusz:** a csomagnak **oda és vissza** is kell útvonal. Tipikus hiba, hogy csak az egyik irányt konfigurálják: a ping ilyenkor sikertelen, mert a válasz nem talál haza.

---

## 7. Static Routes: Configuration – Statikus útvonalak beállítása

### Szintaxis

```text
R(config)# ip route <cél-hálózat> <netmask> <next-hop IP>
```

```text
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.12.2

R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.12.1
R2(config)# ip route 192.168.4.0 255.255.255.0 192.168.24.2

R4(config)# ip route 192.168.1.0 255.255.255.0 192.168.24.1
```

Ellenőrzés:

```text
R1# show ip route
...
S     192.168.4.0/24 [1/0] via 192.168.12.2
```

| Elem | Jelentés |
|---|---|
| **S** | Static route |
| **[1/0]** | [**Administrative Distance** / **Metric**]. A statikus útvonal AD-je **1** (Day 24-ben részletesen). |
| `via 192.168.12.2` | Next hop cím |

### PC1 to PC4 communication

```text
C:\> ping 192.168.4.10
Reply from 192.168.4.10: bytes=32 time<1ms TTL=125
```

A **TTL=125** is árulkodó: a PC4 128-cal indította (Windows), és **3 router** (R4, R2, R1) csökkentette a válasz útján (Day 10).

> **Gyakorlati felhasználás:** a next-hop címnek egy **közvetlenül csatlakozó** hálózatban kell lennie, különben a router nem tudja, hogyan érje el. (A recursive lookup technikailag megoldható, de ez CCNA-n túlmutat.)

---

## 8. Static Route with exit interface – Kimenő interfész megadása

A next-hop helyett (vagy mellett) **kimenő interfész** is megadható.

| Forma | Parancs (R2 példa) | Routing táblában |
|---|---|---|
| Next hop | `ip route 192.168.1.0 255.255.255.0 192.168.12.1` | `S 192.168.1.0/24 [1/0] via 192.168.12.1` |
| Exit interface | `ip route 192.168.1.0 255.255.255.0 g0/0` | `S 192.168.1.0/24 is directly connected, GigabitEthernet0/0` |
| Mindkettő | `ip route 192.168.1.0 255.255.255.0 g0/0 192.168.12.1` | `S 192.168.1.0/24 [1/0] via 192.168.12.1, GigabitEthernet0/0` |

> **Megjegyzés:** az csak exit interface-szel megadott statikus útvonal a táblában „directly connected”-ként jelenik meg, de **nem connected route**, hanem statikus (AD = 1). Ethernet linken a csak exit interface-es forma kerülendő, mert a router proxy ARP-ra támaszkodik. A **next hop** vagy a **mindkettő** forma a javasolt.

---

## 9. Default Route – Alapértelmezett útvonal

### Definíció

A **default route** a **legkevésbé specifikus** útvonal: **0.0.0.0/0**, minden címre illeszkedik. Akkor használja a router, ha **nincs specifikusabb találat** (a longest prefix match szerint mindig ez az utolsó lehetőség).

Tipikus felhasználás: a vállalati router minden ismeretlen forgalmat az **internet (ISP)** felé küld.

```mermaid
flowchart LR
    LAN["Belső hálózatok<br/>(specifikus útvonalak)"] --- R1(("R1"))
    R1 -- "0.0.0.0/0<br/>minden más" --> ISP(("ISP / Internet"))
```

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

```text
R1# show ip route
...
Gateway of last resort is 203.0.113.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 203.0.113.1
```

| Elem | Jelentés |
|---|---|
| **S\*** | Static, és a `*` jelzi: **candidate default** route |
| **Gateway of last resort** | A default route next hopja |
| `0.0.0.0 0.0.0.0` | Hálózat és maszk: 0 bit egyezés szükséges → minden illeszkedik |

> **CCNA vizsgafókusz:** a default route parancsát (`ip route 0.0.0.0 0.0.0.0 <next-hop>`), az `S*` jelölést és a *Gateway of last resort* sort tudni kell.

---

## 10. Network Engineer szempont – Mikor statikus routing?

| Előny | Hátrány |
|---|---|
| Egyszerű, kiszámítható | Nem skálázódik (sok router = sok kézi útvonal) |
| Nincs protokoll-overhead | Nem alkalmazkodik automatikusan link-kieséshez |
| Biztonságos (nem hirdet semmit) | Elírás → routing hiba vagy hurok |

Tipikus valós felhasználás:

- **Default route az ISP felé** egy kis telephelyen.
- **Stub hálózat** (egyetlen kijárat) felé.
- **Floating static route** tartalék útként (magasabb AD-vel, Day 24).

Hibakeresés:

```text
show ip route                 ← van-e útvonal a célra (mindkét irányban!)
show ip route 192.168.4.10    ← melyik útvonalat használja erre a címre
ping / traceroute             ← hol akad el a csomag
show ip interface brief       ← up/up-e a kimenő interfész
```

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Routing | Továbbítási döntés a **cél IP** és a routing tábla alapján |
| Nincs találat | A router **eldobja** a csomagot |
| `show ip route` | A routing tábla megjelenítése |
| C – Connected | Az interfész **hálózata** |
| L – Local | Az interfész **saját címe**, /32 |
| Longest prefix match | Több találatból a **leghosszabb prefix** nyer |
| Default gateway | A PC a saját hálózatán kívüli forgalmat ide küldi |
| Static route | `ip route <hálózat> <maszk> <next-hop \| exit-if>` |
| S | Static route, AD = 1 |
| [AD/metric] | pl. `[1/0]` |
| Default route | `ip route 0.0.0.0 0.0.0.0 <next-hop>` → `S*` |
| Gateway of last resort | A default route next hopja |
| Kétirányúság | Oda és vissza is kell útvonal |

### Legfontosabb megjegyzendő ismeretek

- A router **ismeretlen célú csomagot eldob**, nem floodol.
- Minden konfigurált, up/up interfész létrehoz egy **C** (hálózat) és egy **L** (/32 saját cím) útvonalat.
- A **longest prefix match** dönt: a legspecifikusabb illeszkedő útvonal nyer, a default route (/0) a legkevésbé specifikus.
- Statikus útvonalnál **minden útba eső routeren, mindkét irányra** kell útvonal.
- A **default route** `0.0.0.0/0`, a táblában `S*`, és a *Gateway of last resort* mutatja.

> **Kapcsolódó későbbi tananyag:** Day 12 – Life of a Packet · Day 13–15 – Subnetting · Day 24 – Dynamic Routing (AD, metric, floating static) · Day 26–28 – OSPF · Day 29 – FHRP (redundáns default gateway).

---

## Quiz – Ellenőrző kérdések

**1.** Két route illeszkedik a célra: 10.0.0.0/8 és 10.1.1.0/24. Melyiket választja a router?
- A) 10.0.0.0/8
- B) 10.1.1.0/24
- C) Mindkettőn terheléselosztással
- D) A régebbit

<details><summary>Megoldás</summary>

**B) 10.1.1.0/24** – **Longest prefix match:** a leghosszabb (legspecifikusabb) prefix nyer.

</details>

**2.** Milyen kód jelöli a routing táblában a **local** route-ot?
- A) C
- B) L
- C) S
- D) S*

<details><summary>Megoldás</summary>

**B) L** – **L** = local (/32 a saját interfészcímre), **C** = connected, **S** = static, **S*** = default static.

</details>

**3.** Melyik egy helyes statikus route parancs?
- A) `ip route 192.168.2.0/24 10.0.0.2`
- B) `ip route 192.168.2.0 255.255.255.0 10.0.0.2`
- C) `route add 192.168.2.0 10.0.0.2`
- D) `static 192.168.2.0 255.255.255.0`

<details><summary>Megoldás</summary>

**B) `ip route 192.168.2.0 255.255.255.0 10.0.0.2`** – Formátum: `ip route <hálózat> <maszk> <next-hop | kimenő interfész>`.

</details>

**4.** Mi a default route?
- A) 0.0.0.0/0, a legkevésbé specifikus útvonal, ha semmi más nem illeszkedik
- B) 255.255.255.255/32
- C) A connected route-ok összessége
- D) A loopback cím

<details><summary>Megoldás</summary>

**B) 255.255.255.255/32** – **0.0.0.0/0** – „gateway of last resort”.

</details>

**5.** Mi történik, ha a router nem talál illeszkedő route-ot (és nincs default route)?
- A) Floodolja a csomagot
- B) Eldobja
- C) Visszaküldi a forrásnak változatlanul
- D) Broadcastként küldi

<details><summary>Megoldás</summary>

**B) Eldobja** – A router **eldobja** a csomagot (a switchekkel ellentétben nem floodol).

</details>

> 🧪 **Gyakorold:** [Day 11 Labs – Configuring & Troubleshooting Static Routes](lab/LAB.md)

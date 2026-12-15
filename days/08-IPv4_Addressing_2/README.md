# Day 8 – IPv4 Addressing, Part 2 (IPv4-címzés, 2. rész)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 8 |
| **Témakör** | Network Fundamentals – IP Addressing / Device Configuration |
| **Forrás** | [Day 8 – IPv4 Addressing (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Egy hálózat maximális hosztszámának, az első és utolsó használható címnek a kiszámítása, valamint IPv4-cím és interfészleírás konfigurálása Cisco routeren, és az eredmény ellenőrzése `show` parancsokkal. |

> **Videó fejezetei:** IPv4 Address Classes review · Maximum hosts per network · First and Last Usable Address · `show ip interface brief` · IPv4 Address configuration · `show interfaces` · `show interfaces description` · Configuring interface descriptions · Topics we covered

> 🧪 **Lab:** [Day 8 Lab – IPv4 Addresses](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [IPv4 Address Classes review – Címosztályok ismétlés](#1-ipv4-address-classes-review--címosztályok-ismétlés)
2. [Maximum hosts per network – Maximális hosztszám](#2-maximum-hosts-per-network--maximális-hosztszám)
3. [First and Last Usable Address – Első és utolsó használható cím](#3-first-and-last-usable-address--első-és-utolsó-használható-cím)
4. [show ip interface brief](#4-show-ip-interface-brief)
5. [IPv4 Address configuration – IP-cím beállítása](#5-ipv4-address-configuration--ip-cím-beállítása)
6. [show interfaces](#6-show-interfaces)
7. [Interface descriptions – Interfészleírások](#7-interface-descriptions--interfészleírások)
8. [Gyakorlati példa – Router interfészek konfigurálása](#8-gyakorlati-példa--router-interfészek-konfigurálása)
9. [Network Engineer szempont – Interfész-dokumentáció és ellenőrzés](#9-network-engineer-szempont--interfész-dokumentáció-és-ellenőrzés)
10. [Összefoglalás – CCNA vizsgafókusz](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. IPv4 Address Classes review – Címosztályok ismétlés

| Osztály | Első oktett | Prefix | Netmask | Hálózatok száma |
|---|---|---|---|---|
| **A** | 0 – 127 | /8 | 255.0.0.0 | 2⁷ = 128 |
| **B** | 128 – 191 | /16 | 255.255.0.0 | 2¹⁴ = 16 384 |
| **C** | 192 – 223 | /24 | 255.255.255.0 | 2²¹ = 2 097 152 |
| **D** | 224 – 239 | – | – | Multicast |
| **E** | 240 – 255 | – | – | Fenntartott |

A hálózatok számát a hálózati rész **szabadon változó** bitjei adják: A-nál 8 bitből 1 rögzített (`0`), így 2⁷; B-nél 16-ból 2 (`10`), így 2¹⁴; C-nél 24-ből 3 (`110`), így 2²¹.

---

## 2. Maximum hosts per network – Maximális hosztszám

### Képlet

```text
  Használható hosztok száma = 2ⁿ − 2
  n = a hoszt bitek száma (32 − prefix)
```

A **−2** a **hálózati cím** (csupa 0) és a **broadcast cím** (csupa 1) miatt van, ezek nem adhatók ki.

| Prefix | Hoszt bitek | Számítás | Használható hosztok |
|---|---|---|---|
| /24 (C) | 8 | 2⁸ − 2 | **254** |
| /16 (B) | 16 | 2¹⁶ − 2 | **65 534** |
| /8 (A) | 24 | 2²⁴ − 2 | **16 777 214** |

Hasznos 2-hatványok:

| n | 2ⁿ |
|---|---|
| 1 | 2 |
| 2 | 4 |
| 3 | 8 |
| 4 | 16 |
| 5 | 32 |
| 6 | 64 |
| 7 | 128 |
| 8 | 256 |

> **CCNA vizsgafókusz:** a **2ⁿ − 2** képletet biztosan kérdezik, főleg a subnettingnél (Day 13–15).

---

## 3. First and Last Usable Address – Első és utolsó használható cím

```text
  Hálózati cím  + 1  =  első használható cím
  Broadcast cím − 1  =  utolsó használható cím
```

```mermaid
flowchart LR
    N["Hálózati cím<br/>192.168.1.0"] --> F["Első használható<br/>192.168.1.1"]
    F --> M["…"]
    M --> L["Utolsó használható<br/>192.168.1.254"]
    L --> B["Broadcast<br/>192.168.1.255"]
```

| Hálózat | Hálózati cím | Első használható | Utolsó használható | Broadcast |
|---|---|---|---|---|
| 192.168.1.0/24 | 192.168.1.0 | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 |
| 172.16.0.0/16 | 172.16.0.0 | 172.16.0.1 | 172.16.255.254 | 172.16.255.255 |
| 10.0.0.0/8 | 10.0.0.0 | 10.0.0.1 | 10.255.255.254 | 10.255.255.255 |

Binárisan (/24 példa, csak a hoszt oktett):

```text
  Hálózati cím:     00000000  = .0
  Első használható: 00000001  = .1
  Utolsó haszn.:    11111110  = .254
  Broadcast:        11111111  = .255
```

> **Network Engineer szempont:** a **default gateway** (router) címének gyakran az **első** (pl. .1) vagy az **utolsó** (pl. .254) használható címet választják. A lényeg, hogy egy cégen belül **következetes** legyen.

---

## 4. show ip interface brief

Az egyik **leggyakrabban használt** parancs: gyors áttekintés az interfészekről.

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  administratively down down
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
```

| Oszlop | Jelentés |
|---|---|
| Interface | Interfész neve |
| IP-Address | Beállított IP-cím (vagy `unassigned`) |
| OK? | Érvényes-e a cím (jellemzően mindig YES) |
| Method | Hogyan kapta a címet: `manual`, `DHCP`, `unset` |
| **Status** | **Layer 1** állapot |
| **Protocol** | **Layer 2** állapot |

### Status / Protocol értékek

| Status | Protocol | Jelentés |
|---|---|---|
| **up** | **up** | Működik |
| down | down | Nincs fizikai kapcsolat (kábel, túloldal) |
| up | down | L1 rendben, L2 probléma (pl. encapsulation-eltérés) |
| **administratively down** | down | Kézzel letiltva (`shutdown`) |

> **CCNA vizsgafókusz:** a **router** interfészei alapértelmezetten **administratively down** (shutdown) állapotban vannak, a **switch** interfészei alapértelmezetten **bekapcsoltak**. A Status oszlop az L1-et, a Protocol oszlop az L2-t mutatja.

---

## 5. IPv4 Address configuration – IP-cím beállítása

```text
R1# configure terminal
R1(config)# interface gigabitEthernet0/0
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)#
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
R1(config-if)# exit
```

| Parancs | Mit csinál? |
|---|---|
| `interface g0/0` | Belépés az interfész konfigurációs módba (`config-if`) |
| `ip address <IP> <netmask>` | IP-cím és maszk beállítása (a maszk **dotted decimal**, nem /prefix!) |
| `no shutdown` | Az interfész bekapcsolása |

Rövidítve:

```text
R1(config)# int g0/1
R1(config-if)# ip add 172.16.255.254 255.255.0.0
R1(config-if)# no shut
```

Ellenőrzés config módból:

```text
R1(config-if)# do show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     10.255.255.254  YES manual up                    up
GigabitEthernet0/1     172.16.255.254  YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
```

> **Gyakori hiba:** a Cisco IOS-ben az `ip address` parancsba **netmaskot** kell írni (`255.255.255.0`), nem prefixet (`/24`). Ha a túloldalon nincs eszköz vagy le van tiltva, a Status `down` marad, akkor is, ha `no shutdown`-t adtál ki.

---

## 6. show interfaces

Részletes, interfészenkénti információ (L1/L2 állapot, MAC-cím, IP, MTU, sebesség, duplex, számlálók):

```text
R1# show interfaces gigabitEthernet0/0
GigabitEthernet0/0 is up, line protocol is up
  Hardware is iGbE, address is 0c1b.67b6.b000 (bia 0c1b.67b6.b000)
  Internet address is 10.255.255.254/8
  MTU 1500 bytes, BW 1000000 Kbit/sec, DLY 10 usec,
  Full Duplex, 1Gbps, media type is RJ45
  ...
     5 minute input rate 0 bits/sec, 0 packets/sec
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 output errors, 0 collisions, 0 interface resets
```

| Sor | Mit mutat? |
|---|---|
| `is up, line protocol is up` | L1 / L2 állapot |
| `address is …` / `bia` | Aktuális MAC és a gyári (Burned-In) MAC |
| `Internet address is …` | IP-cím / prefix |
| `MTU 1500 bytes` | Maximális payload (Day 5) |
| `Full Duplex, 1Gbps` | Duplex és sebesség (Day 2) |
| `CRC`, `input errors` | Hibaszámlálók (Day 5 – FCS) |

---

## 7. Interface descriptions – Interfészleírások

A **description** szöveges megjegyzés egy interfészhez: hova csatlakozik, mire való.

```text
R1(config)# interface g0/0
R1(config-if)# description ## to SW1 ##
R1(config-if)# interface g0/1
R1(config-if)# description ## to SW2 ##
R1(config-if)# interface g0/2
R1(config-if)# description ## not in use ##
```

Megjelenik a `show running-config`-ban és a `show interfaces`-ben is, de a legjobb áttekintés:

```text
R1# show interfaces description
Interface                      Status         Protocol Description
Gi0/0                          up             up       ## to SW1 ##
Gi0/1                          up             up       ## to SW2 ##
Gi0/2                          admin down     down     ## not in use ##
```

> **Megjegyzés:** a `##` jel csak Jeremy szokása az olvashatóságért, nem kötelező.

---

## 8. Gyakorlati példa – Router interfészek konfigurálása

```mermaid
flowchart LR
    SW1["SW1<br/>10.0.0.0/8"] --- G0["G0/0<br/>10.255.255.254"]
    G0 --- R1(("R1"))
    R1 --- G1["G0/1<br/>172.16.255.254"]
    G1 --- SW2["SW2<br/>172.16.0.0/16"]
    R1 --- G2["G0/2<br/>192.168.1.254"]
    G2 --- SW3["SW3<br/>192.168.1.0/24"]
```

```text
R1> enable
R1# configure terminal
R1(config)# interface g0/0
R1(config-if)# description ## to SW1 ##
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# description ## to SW2 ##
R1(config-if)# ip address 172.16.255.254 255.255.0.0
R1(config-if)# no shutdown
R1(config-if)# interface g0/2
R1(config-if)# description ## to SW3 ##
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
R1# show interfaces description
R1# copy running-config startup-config
```

Mindhárom interfész az adott hálózat **utolsó használható** címét kapta (ez lesz a hosztok default gatewayje).

> **Gyakorlati felhasználás:** építsd meg ezt Packet Tracerben, majd adj a PC-knek címet és gatewayt, és pingelj a router interfészeire.

---

## 9. Network Engineer szempont – Interfész-dokumentáció és ellenőrzés

- **Minden** használt interfésznek legyen leírása (pl. `UPLINK to CORE-SW1 Gi1/0/48`). Hibakeresésnél percek múlhatnak rajta.
- A nem használt portokat **tiltsd le** (`shutdown`), és jelöld (`not in use`). Ez biztonsági jó gyakorlat is.
- Konfigurálás után mindig ellenőrizz:

```text
show ip interface brief        ← gyors állapot + IP
show interfaces description    ← mi hova megy
show interfaces <if>           ← részletek, hibaszámlálók
show running-config interface <if>   ← az interfész konfigurációja
```

| Tünet a `show ip int brief`-ben | Teendő |
|---|---|
| `administratively down` | `no shutdown` |
| `down / down` | Kábel, túloldali port, SFP ellenőrzése |
| `up / down` | L2 beállítások egyeztetése a túloldallal |
| `unassigned` | Nincs IP-cím beállítva |

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Használható hosztok | **2ⁿ − 2** (n = hoszt bitek) |
| /24 | 254 hoszt |
| /16 | 65 534 hoszt |
| /8 | 16 777 214 hoszt |
| Első használható | Hálózati cím + 1 |
| Utolsó használható | Broadcast − 1 |
| IP beállítása | `ip address <IP> <netmask>` |
| Interfész bekapcsolása | `no shutdown` |
| Router port alapból | administratively down |
| Switch port alapból | Bekapcsolt |
| Status / Protocol | L1 / L2 állapot |
| Leírás | `description <szöveg>` |
| Áttekintés | `show ip interface brief`, `show interfaces description` |

### Legfontosabb megjegyzendő ismeretek

- A használható hosztok száma **2ⁿ − 2**, mert a hálózati és a broadcast cím nem adható ki.
- **Első használható = hálózati cím + 1, utolsó = broadcast − 1.**
- Az IOS-ben az IP-címet **netmaskkal** adod meg, és a router portot **`no shutdown`**-nal kell bekapcsolni.
- `show ip interface brief`: **Status = L1, Protocol = L2.**
- A **description** nem befolyásolja a működést, de a dokumentáció és a hibakeresés alapja.

> **Kapcsolódó későbbi tananyag:** Day 9 – Switch Interfaces (speed, duplex, hibaszámlálók) · Day 10 – IPv4 Header · Day 11 – Routing Fundamentals · Day 13–15 – Subnetting.

---

## Quiz – Ellenőrző kérdések

**1.** Hány használható hosztcím van egy /24-es hálózatban?
- A) 256
- B) 255
- C) 254
- D) 252

<details><summary>Megoldás</summary>

**C) 254** – 2⁸ − 2 = **254** (hálózati és broadcast cím levonva).

</details>

**2.** Mi az első használható cím a 172.16.0.0/16 hálózatban?
- A) 172.16.0.0
- B) 172.16.0.1
- C) 172.16.1.0
- D) 172.16.255.254

<details><summary>Megoldás</summary>

**B) 172.16.0.1** – Hálózati cím + 1 = **172.16.0.1**.

</details>

**3.** Mit jelent a `show ip interface brief` kimenetében az **administratively down** állapot?
- A) Kábelhiba
- B) Az interfész `shutdown` paranccsal le van tiltva
- C) Duplex hiba
- D) Nincs IP-cím

<details><summary>Megoldás</summary>

**B) Az interfész `shutdown` paranccsal le van tiltva** – A routerinterfészek alapból **shutdown** állapotban vannak → `no shutdown` kell.

</details>

**4.** Melyik paranccsal adsz IP-címet egy routerinterfésznek?
- A) `ip address 10.0.0.1/24`
- B) `ip address 10.0.0.1 255.255.255.0`
- C) `set ip 10.0.0.1`
- D) `ipv4 10.0.0.1 /24`

<details><summary>Megoldás</summary>

**B) `ip address 10.0.0.1 255.255.255.0`** – Cisco IOS-ben a maszkot **pontozott decimális** formában kell megadni.

</details>

**5.** Mire szolgál a `description` parancs egy interfészen?
- A) Bekapcsolja az interfészt
- B) Szöveges leírást ad az interfészhez dokumentációs céllal
- C) Beállítja a sebességet
- D) Elnevezi az eszközt

<details><summary>Megoldás</summary>

**B) Szöveges leírást ad az interfészhez dokumentációs céllal** – A **description** csak dokumentáció (pl. `## to SW1 ##`), látszik a `show interfaces description`-ben.

</details>

> 🧪 **Gyakorold:** [Day 8 Lab – IPv4 Addresses](lab/LAB.md)

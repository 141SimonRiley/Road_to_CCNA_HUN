# Day 9 – Switch Interfaces (Switch interfészek)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 9 |
| **Témakör** | Network Access – Switch Interfaces / Network Fundamentals – Ethernet |
| **Forrás** | [Day 9 – Switch Interfaces](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A switch- és routerinterfészek közti különbségek megértése, a sebesség (speed) és a duplex beállítása, az `interface range` használata, a half/full duplex, a CSMA/CD és a collision domain fogalma, az autonegotiation szabályai, valamint az interfész-hibaszámlálók értelmezése. |

> **Videó fejezetei:** Switch/Router comparison · Network Topology · `show ip interface brief` · Router vs Switch interfaces · `show interfaces status` · Configuring interface speed and duplex · `interface range` · Full/Half Duplex · Ethernet Hubs · CSMA/CD · Collision Domains · Speed/Duplex Autonegotiation · Interface Errors · Things we covered

> 🧪 **Lab:** [Day 9 Lab – Interface Configuration](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Switch/Router comparison – Switch és router összehasonlítása](#1-switchrouter-comparison--switch-és-router-összehasonlítása)
2. [show ip interface brief a switchen](#2-show-ip-interface-brief-a-switchen)
3. [show interfaces status](#3-show-interfaces-status)
4. [Speed and Duplex configuration – Sebesség és duplex beállítása](#4-speed-and-duplex-configuration--sebesség-és-duplex-beállítása)
5. [interface range – Több interfész egyszerre](#5-interface-range--több-interfész-egyszerre)
6. [Full/Half Duplex, Hubs, CSMA/CD – Duplex, hubok, ütközéskezelés](#6-fullhalf-duplex-hubs-csmacd--duplex-hubok-ütközéskezelés)
7. [Collision Domains – Ütközési tartományok](#7-collision-domains--ütközési-tartományok)
8. [Speed/Duplex Autonegotiation – Automatikus egyeztetés](#8-speedduplex-autonegotiation--automatikus-egyeztetés)
9. [Interface Errors – Interfészhibák](#9-interface-errors--interfészhibák)
10. [Network Engineer szempont – Duplex mismatch és porthigiénia](#10-network-engineer-szempont--duplex-mismatch-és-porthigiénia)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Switch/Router comparison – Switch és router összehasonlítása

Day 8-ban routerinterfészeket konfiguráltunk. A switch interfészei sok mindenben **másképp viselkednek**.

| Szempont | Router | Switch (L2) |
|---|---|---|
| Interfész alapállapot | **administratively down** (`shutdown`) | **Bekapcsolt** (`no shutdown`) |
| IP-cím az interfészen | Igen (L3 interfész) | Nem, a fizikai port L2 (switchport) |
| Feladat | Hálózatok közötti továbbítás (IP alapján) | Hálózaton belüli továbbítás (MAC alapján) |
| Tipikus portok | Kevés, nagy sebességű | Sok (24/48 hozzáférési port + uplinkek) |

Jeremy topológiája: egy switch (SW1), amelyre PC-k csatlakoznak FastEthernet portokon, és egy uplink GigabitEthernet porton.

```mermaid
flowchart LR
    PC1["PC1"] --- F1["F0/1"]
    PC2["PC2"] --- F2["F0/2"]
    F1 --- SW1(("SW1"))
    F2 --- SW1
    SW1 --- G1["G0/1"]
    G1 --- SW2(("SW2"))
```

---

## 2. show ip interface brief a switchen

```text
SW1# show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
Vlan1                  unassigned      YES unset  administratively down down
FastEthernet0/1        unassigned      YES unset  up                    up
FastEthernet0/2        unassigned      YES unset  up                    up
FastEthernet0/3        unassigned      YES unset  down                  down
...
FastEthernet0/24       unassigned      YES unset  down                  down
GigabitEthernet0/1     unassigned      YES unset  up                    up
GigabitEthernet0/2     unassigned      YES unset  down                  down
```

| Megfigyelés | Magyarázat |
|---|---|
| A portok **up/up** vagy **down/down** | A switchportok alapból be vannak kapcsolva. Ahol van eszköz → up/up, ahol nincs kábel → down/down. |
| Nincs `administratively down` fizikai porton | A switchportokat nem kell `no shutdown`-nal engedélyezni. |
| **Vlan1** – administratively down | Ez egy **virtuális** interfész (SVI), a switch menedzsment-IP-jéhez. Részletesen: VLAN-ok (Day 16–18). |
| Nincs IP-cím | A switch fizikai portjai L2-es portok, IP-t nem kapnak. |

> **CCNA vizsgafókusz:** router port alapból **shutdown**, switch port alapból **no shutdown**. A `down/down` a switchen általában csak azt jelenti, hogy nincs bedugva kábel.

---

## 3. show interfaces status

A switch-specifikus parancs, amely egy táblázatban mutatja a portok **állapotát, VLAN-ját, duplexét, sebességét és típusát**. Routeren **nem** érhető el.

```text
SW1# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        connected    1          a-full  a-100 10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
Fa0/3                        notconnect   1            auto   auto 10/100BaseTX
...
Gi0/1                        connected    1          a-full a-1000 10/100/1000BaseTX
Gi0/2                        notconnect   1            auto   auto 10/100/1000BaseTX
```

| Oszlop | Jelentés |
|---|---|
| **Port** | Az interfész rövid neve |
| **Name** | Az interfész leírása (`description`) |
| **Status** | `connected` (működik), `notconnect` (nincs kapcsolat), `disabled` (`shutdown`), `err-disabled` (hiba miatt letiltva) |
| **Vlan** | Melyik VLAN-hoz tartozik a port (alapból VLAN 1); trunk portnál `trunk` |
| **Duplex** | `auto`, `full`, `half`; az **`a-`** előtag azt jelenti, hogy az érték **autonegotiation** útján jött létre |
| **Speed** | `auto`, `10`, `100`, `1000`; `a-100` = egyeztetéssel 100 Mbps |
| **Type** | A port típusa, pl. `10/100BaseTX` (10 vagy 100 Mbps-ra képes réz port) |

---

## 4. Speed and Duplex configuration – Sebesség és duplex beállítása

```text
SW1# configure terminal
SW1(config)# interface f0/1
SW1(config-if)# speed ?
  10    Force 10 Mbps operation
  100   Force 100 Mbps operation
  auto  Enable AUTO speed configuration
SW1(config-if)# speed 100
SW1(config-if)# duplex ?
  auto  Enable AUTO duplex configuration
  full  Force full duplex operation
  half  Force half-duplex operation
SW1(config-if)# duplex full
SW1(config-if)# description ## to PC1 ##
SW1(config-if)# interface f0/2
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# description ## to PC2 ##
```

Eredmény:

```text
SW1# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1     ## to PC1 ##       connected    1            full    100 10/100BaseTX
Fa0/2     ## to PC2 ##       connected    1            full    100 10/100BaseTX
```

Az **`a-` előtag eltűnt**, mert az értékeket most kézzel rögzítettük.

| Parancs | Mit csinál? |
|---|---|
| `speed {10 \| 100 \| 1000 \| auto}` | Sebesség rögzítése vagy automatikus egyeztetés |
| `duplex {half \| full \| auto}` | Duplex mód rögzítése vagy automatikus egyeztetés |
| `description <szöveg>` | Leírás (a `show interfaces status` Name oszlopában is látszik) |

---

## 5. interface range – Több interfész egyszerre

Ha sok portra ugyanazt kell beállítani, nem kell egyenként belépni.

```text
SW1(config)# interface range f0/5 - 12
SW1(config-if-range)# description ## not in use ##
SW1(config-if-range)# shutdown
SW1(config-if-range)# exit
SW1(config)# interface range f0/3 - 4 , f0/13 - 24 , g0/2
SW1(config-if-range)# description ## not in use ##
SW1(config-if-range)# shutdown
```

| Szintaxis | Jelentés |
|---|---|
| `interface range f0/5 - 12` | Folytonos tartomány (F0/5 … F0/12) |
| `interface range f0/3 - 4 , f0/13 - 24` | Több tartomány vesszővel elválasztva |
| Prompt: `(config-if-range)#` | Minden parancs az összes kijelölt portra érvényes |

```text
SW1# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/3     ## not in use ##   disabled     1            auto   auto 10/100BaseTX
...
```

> **Network Engineer szempont:** a nem használt portok letiltása (`shutdown`) és jelölése **biztonsági alapkövetelmény**: így senki nem tud egy szabad fali aljzaton keresztül a hálózatra csatlakozni.

---

## 6. Full/Half Duplex, Hubs, CSMA/CD – Duplex, hubok, ütközéskezelés

### Definíció

| Mód | Működés |
|---|---|
| **Half duplex** | Az eszköz **egyszerre csak küldeni VAGY fogadni** tud (mint egy adó-vevő rádió). |
| **Full duplex** | Az eszköz **egyszerre küld ÉS fogad** (mint egy telefonhívás). |

A modern, switchelt hálózatokban **minden link full duplex**. A half duplex a régi **hubok** öröksége.

### Ethernet Hubs

A **hub** egy **Layer 1** eszköz (lényegében „többportos repeater”):

- A beérkező jelet **minden más portján** kiküldi, nem néz MAC-címet.
- Ha két eszköz egyszerre küld, **ütközés (collision)** történik.
- Ezért a hubra kötött eszközöknek **half duplexben** kell működniük.

```mermaid
flowchart TB
    HUB(("HUB (L1)"))
    PC1["PC1"] --- HUB
    PC2["PC2"] --- HUB
    PC3["PC3"] --- HUB
    PC4["PC4"] --- HUB
```

### CSMA/CD – Carrier Sense Multiple Access with Collision Detection

Az ütközések kezelésére szolgáló eljárás half duplex Ethernetben:

1. **Carrier Sense:** küldés előtt az eszköz „belehallgat” a vonalba, és csak akkor küld, ha szabad.
2. **Multiple Access:** több eszköz osztozik ugyanazon a közegen.
3. **Collision Detection:** ha mégis ütközés történik, az eszköz **jam signal**t küld, hogy mindenki értesüljön róla.
4. Minden érintett eszköz **véletlen ideig vár (random backoff)**, majd újra próbálkozik.

```mermaid
flowchart TD
    A["Küldeni akar"] --> B{"Szabad a vonal?"}
    B -- Nem --> B
    B -- Igen --> C["Küldés"]
    C --> D{"Ütközés?"}
    D -- Nem --> E["Kész"]
    D -- Igen --> F["Jam signal"]
    F --> G["Random backoff"]
    G --> B
```

> **CCNA vizsgafókusz:** a CSMA/CD **csak half duplex** esetén használatos. Full duplexnél nincs ütközés, így nincs rá szükség.

---

## 7. Collision Domains – Ütközési tartományok

### Definíció

A **collision domain** a hálózatnak az a része, ahol két eszköz egyidejű küldése ütközést okozhat.

| Eszköz | Collision domain |
|---|---|
| **Hub** | Az **összes** portja **egy** közös collision domain |
| **Switch** | **Minden port külön** collision domain |
| **Router** | Minden port külön collision domain (és külön broadcast domain is) |

```text
  HUB:     [PC1 PC2 PC3 PC4]            → 1 collision domain

  SWITCH:  [PC1] [PC2] [PC3] [PC4]      → 4 collision domain
```

A switch minden portja külön collision domain, és full duplexben a gyakorlatban ütközés egyáltalán **nem fordul elő**.

> **Kapcsolódó:** a **broadcast domain** fogalmát Day 16-ban (VLAN-ok) vesszük részletesen. Egy switch összes portja (VLAN nélkül) **egy** broadcast domain.

---

## 8. Speed/Duplex Autonegotiation – Automatikus egyeztetés

### Definíció

A 10/100 vagy 10/100/1000 Mbps-os portok alapértelmezése `speed auto` és `duplex auto`: a két oldal **egyezteti** a lehető **legnagyobb közös sebességet** és a **full duplexet** (IEEE 802.3u szabvány).

| Eset | Eredmény |
|---|---|
| Mindkét oldalon `auto` | Legnagyobb közös sebesség, **full duplex** |
| Az egyik oldalon le van tiltva az autonegotiation | Lásd lent |

### Ha a túloldal NEM egyeztet (kézzel rögzített)

| Paraméter | Az `auto` oldal viselkedése |
|---|---|
| **Speed** | **Érzékeli** (sense) a túloldal sebességét. Ha nem sikerül: **10 Mbps** (10/100 port) ill. **1000 Mbps** (10/100/1000 port). |
| **Duplex** | Ha a sebesség **10 vagy 100 Mbps** → **half duplex**. Ha **1000 Mbps vagy több** → **full duplex**. |

Példák (PC kézzel beállítva, switch `auto`):

| PC beállítása | Switch eredménye | Probléma? |
|---|---|---|
| 100 Mbps, full | 100 Mbps, **half** | ⚠️ **Duplex mismatch** |
| 100 Mbps, half | 100 Mbps, half | Működik, de lassú |
| 1000 Mbps, full | 1000 Mbps, full | Rendben |

### Duplex mismatch

Ha az egyik oldal full, a másik half duplexben van: a half oldal ütközéseket érzékel, a full oldal **CRC/runt** hibákat lát. A link **„működik”, de lassú és hibás**. Ezt nehéz észrevenni, ezért tipikus hibakeresési feladat.

> **CCNA vizsgafókusz:** jegyezd meg a két szabályt: ha az autonegotiation meghiúsul, a **sebességet érzékeli** (sense), a **duplexet a sebességből vezeti le** (10/100 → half, 1000+ → full). Javaslat: **mindkét oldalon `auto`**, vagy **mindkét oldalon kézzel ugyanaz**.

---

## 9. Interface Errors – Interfészhibák

A `show interfaces` kimenet alja tartalmazza a hibaszámlálókat:

```text
SW1# show interfaces f0/2
FastEthernet0/2 is up, line protocol is up (connected)
  ...
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     0 watchdog, 0 multicast, 0 pause input
     0 input packets with dribble condition detected
     2 packets output, 128 bytes, 0 underruns
     0 output errors, 0 collisions, 1 interface resets
```

| Számláló | Jelentés |
|---|---|
| **Runts** | **64 bájtnál kisebb** frame-ek (Ethernet minimum). Gyakori oka: ütközés. |
| **Giants** | **1518 bájtnál nagyobb** frame-ek (Ethernet maximum). |
| **CRC** | Az **FCS** nem egyezett (a frame sérült). Oka: kábel, zaj, duplex mismatch. |
| **Frames** | Hibás formátumú frame-ek (nem egész bájt hosszú, és CRC hibás). Oka: interferencia. |
| **Input errors** | Az összes bejövő hiba összege (runts, giants, CRC, frame, overrun, ignored…). |
| **Output errors** | Azok a frame-ek, amelyeket az interfész nem tudott sikeresen elküldeni. |
| **Collisions** | Ütközések száma (full duplexnél 0 kell legyen!). |

> **Gyakorlati felhasználás:** ha egy felhasználó „lassú hálózatra” panaszkodik, nézd meg a portját: növekvő **CRC** és **runts** = kábel vagy duplex mismatch gyanúja. A számlálók nullázhatók: `clear counters f0/2`.

---

## 10. Network Engineer szempont – Duplex mismatch és porthigiénia

- **Hozzáférési portokon** (PC-k felé) az `auto` a bevett gyakorlat: a mai eszközök jól egyeztetnek.
- **Infrastruktúra-linkeken** (szolgáltatói átadás, régi eszköz) előfordul a kézi beállítás. Ilyenkor **mindkét oldalt** egyformán kell rögzíteni, és ezt dokumentálni kell.
- Új eszköz bekötése után futtasd: `show interfaces status` (a-full / a-1000 rendben van?) és `show interfaces <if>` (hibaszámlálók).
- A nem használt portok: `interface range …` → `description ## not in use ##` → `shutdown`.

| Tünet | Valószínű ok | Ellenőrzés |
|---|---|---|
| Lassú link, nő a CRC és a runts | Duplex mismatch | `show interfaces status` mindkét oldalon |
| Csak 10 vagy 100 Mbps gigabites porton | Rossz kábel (sérült érpár), auto-sense | Kábelcsere, `show interfaces status` |
| `err-disabled` státusz | Biztonsági funkció tiltotta le (pl. Port Security) | `show interfaces status err-disabled` (Day 49) |
| `notconnect` | Nincs fizikai kapcsolat | Kábel, túloldali eszköz |

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Router port alapból | administratively down |
| Switch port alapból | Bekapcsolt (up/up vagy down/down) |
| `show interfaces status` | Csak switchen: Status, Vlan, Duplex, Speed, Type |
| `a-full`, `a-100` | Autonegotiation útján beállt érték |
| `speed` / `duplex` | Kézi rögzítés interfész módban |
| `interface range` | Több port egyszerre (`f0/5 - 12 , g0/2`) |
| Half duplex | Egyszerre csak küld vagy fogad; hubok világa |
| CSMA/CD | Ütközéskezelés half duplexben (jam signal, random backoff) |
| Hub | L1 eszköz, 1 collision domain |
| Switch | Minden port külön collision domain |
| Autoneg. sikertelen – speed | Érzékeli; ha nem tudja: 10 (10/100) ill. 1000 (10/100/1000) |
| Autoneg. sikertelen – duplex | 10/100 Mbps → half, 1000+ → full |
| Runts / Giants | < 64 bájt / > 1518 bájt |
| CRC | FCS-hiba, sérült frame |

### Legfontosabb megjegyzendő ismeretek

- A switchportok **alapból bekapcsoltak**, a `Vlan1` virtuális interfész viszont alapból `administratively down`.
- A `show interfaces status` gyors képet ad a portokról; az **`a-`** előtag autonegotiationt jelent.
- A **hub egy collision domain**, a **switch minden portja külön collision domain**; a CSMA/CD csak half duplexben kell.
- Ha a túloldal nem egyeztet: a **sebesség érzékelhető**, a **duplex a sebességből adódik** (10/100 → half). Ebből lesz a **duplex mismatch**.
- Hibakeresésnél figyeld a **runts, giants, CRC, input/output errors, collisions** számlálókat.

> **Kapcsolódó későbbi tananyag:** Day 10 – IPv4 Header · Day 16–18 – VLANs (a Vlan oszlop és a Vlan1 SVI) · Day 23 – EtherChannel · Day 49 – Port Security (err-disabled).

---

## Quiz – Ellenőrző kérdések

**1.** Milyen állapotban vannak alapból a Cisco **switch** interfészek?
- A) administratively down
- B) up/up, ha kábel van bennük (nincs shutdown)
- C) err-disabled
- D) down/down mindig

<details><summary>Megoldás</summary>

**B) up/up, ha kábel van bennük (nincs shutdown)** – A switchportok alapból **nincsenek** leállítva (a routerinterfészekkel ellentétben).

</details>

**2.** Melyik parancs állít be egyszerre több interfészt?
- A) `interface all`
- B) `interface range f0/1 - 12`
- C) `interface multiple`
- D) `range interface`

<details><summary>Megoldás</summary>

**B) `interface range f0/1 - 12`** – `interface range` – pl. `interface range f0/5 - 12`.

</details>

**3.** Mi a CSMA/CD szerepe?
- A) Full duplex linkeken a sebesség egyeztetése
- B) Half duplex környezetben az ütközések érzékelése és kezelése
- C) VLAN-ok elválasztása
- D) Hurkok megelőzése

<details><summary>Megoldás</summary>

**B) Half duplex környezetben az ütközések érzékelése és kezelése** – **Half duplex** (hub) esetén ütközés lehet; a CSMA/CD figyeli és jam jel után véletlen ideig vár.

</details>

**4.** Ha egy switch autonegotiation-nel 100 Mbps-os, de autonegotiationt nem használó eszközhöz csatlakozik, milyen duplexet választ?
- A) Full
- B) Half
- C) Auto
- D) Nem jön létre link

<details><summary>Megoldás</summary>

**B) Half** – A sebességet érzékeli, de a duplexet nem: **10/100 Mbps-nál half**, 1000 Mbps felett full – ez okozhat **duplex mismatch**-et.

</details>

**5.** Melyik hiba jellemző a **duplex mismatch**-re a half duplex oldalon?
- A) Giants
- B) Late collisions
- C) Runts
- D) Broadcast storm

<details><summary>Megoldás</summary>

**B) Late collisions** – A **late collision** (512 bit után észlelt ütközés) a duplex mismatch tipikus jele.

</details>

> 🧪 **Gyakorold:** [Day 9 Lab – Interface Configuration](lab/LAB.md)

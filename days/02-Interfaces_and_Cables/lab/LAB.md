# Day 2 Lab – Connecting Devices (Eszközök összekötése)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 2 – Interfaces and Cables](../README.md) |
| **Lab fájl** | [`Day02_Lab_Connecting_Devices.pkt`](Day02_Lab_Connecting_Devices.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 15–20 perc |
| **Cél** | A megfelelő kábeltípus kiválasztása (straight-through, crossover, fiber) az eszközök típusa és a távolság alapján. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert.** Ingyenes, csak egy Cisco Networking Academy (NetAcad) fiók kell hozzá: [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer). Windowsra, macOS-re és Linuxra is van. Első indításkor a NetAcad-fiókoddal kell bejelentkezni.
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day02_Lab_Connecting_Devices.pkt`. Az eszközök már a munkaterületen vannak, a kábelek hiányoznak.
3. **Oldd meg a feladatot önállóan**, a lenti táblázat alapján. A megoldást csak utána nyisd le.
4. **Mentsd el** a saját megoldásodat külön néven (pl. `Day02_Lab_megoldas.pkt`), hogy az eredeti feladat megmaradjon.

### Kábelezés Packet Tracerben

- Bal alul a villám ikon (**Connections**) alatt vannak a kábelek.
- **Copper Straight-Through** – folytonos fekete vonal
- **Copper Cross-Over** – szaggatott fekete vonal
- **Fiber** – narancssárga vonal
- Kattints a kábelre, majd az első eszközre (válassz portot), aztán a második eszközre (válassz portot).
- **Ne** használd a „villám” *Automatically Choose Connection Type* opciót, mert az helyetted dönt.

---

## Topológia

```mermaid
flowchart TB
    R1["R1"] -- "3 km" --- R3["R3"]
    R1 -- "50 m" --- R2["R2"]
    R3 -- "250 m" --- R4["R4"]

    R2 --- SW1["SW1"]
    R2 --- SW2["SW2"]
    SW1 --- SW2
    SW1 --- SW3["SW3"]
    SW2 --- SW4["SW4"]
    SW3 --- PC1["PC1"]
    SW4 --- PC2["PC2"]

    R4 --- SW5["SW5"]
    R4 --- SW6["SW6"]
    SW5 --- SW6
    SW5 --- SW7["SW7"]
    SW6 --- SW8["SW8"]
    SW7 --- PC3["PC3"]
    SW8 --- SRV1["SRV1"]
```

### Elérhető portok

| Eszköz | Portok |
|---|---|
| R1 | 3× FastEthernet (réz), 1× GigabitEthernet (optika) |
| R2 | 3× FastEthernet (réz), 2× GigabitEthernet (optika) |
| R3 | 2× FastEthernet (réz), 2× GigabitEthernet (optika) |
| R4 | 3× FastEthernet (réz), 1× GigabitEthernet (optika) |
| SW1–SW8 | 10× FastEthernet (réz) |
| PC1–PC3, SRV1 | 1× FastEthernet (réz) |

---

## Feladat

Kösd össze az eszközöket a munkaterületen lévő címkék szerint, a **megfelelő kábeltípussal**.

**Szabályok (Jeremy utasítása alapján):**

- Tételezd fel, hogy az **Auto MDI-X ki van kapcsolva**, vagy az eszközök nem támogatják. Tehát neked kell eldöntened, straight-through vagy crossover kábel kell.
- A Packet Tracer **nem különbözteti meg** a single-mode és a multimode optikát (csak egy „Fiber” kábel van), de minden optikai kapcsolatnál **gondold végig, melyik lenne a megfelelő**.

Töltsd ki magadnak ezt a táblázatot, mielőtt kábelezel:

| # | Kapcsolat | Távolság | Kábeltípus? | Ha optika: MMF vagy SMF? |
|---|---|---|---|---|
| 1 | R1 – R2 | 50 m | | |
| 2 | R1 – R3 | 3 km | | |
| 3 | R3 – R4 | 250 m | | |
| 4 | R2 – SW1 | – | | |
| 5 | R2 – SW2 | – | | |
| 6 | SW1 – SW2 | – | | |
| 7 | SW1 – SW3 | – | | |
| 8 | SW2 – SW4 | – | | |
| 9 | SW3 – PC1 | – | | |
| 10 | SW4 – PC2 | – | | |
| 11 | R4 – SW5 | – | | |
| 12 | R4 – SW6 | – | | |
| 13 | SW5 – SW6 | – | | |
| 14 | SW5 – SW7 | – | | |
| 15 | SW6 – SW8 | – | | |
| 16 | SW7 – PC3 | – | | |
| 17 | SW8 – SRV1 | – | | |

> **Tipp:** nézd meg a Day 2 jegyzetben a [straight-through](../README.md#8-straight-through-cable--egyenes-kábel), a [crossover](../README.md#9-crossover-cable--keresztkábel) és az [optikai szabványok](../README.md#14-fiber-optic-standards--optikai-ethernet-szabványok) részt.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Gondolatmenet

1. **Távolság:** a réz Ethernet maximum **100 m**. Ami ennél hosszabb, az csak **optikán** mehet.
2. **Optika típusa:** néhány száz méterig elég a **multimode** (pl. 1000BASE-SX: 220–550 m). Kilométeres távolsághoz **single-mode** kell (pl. 1000BASE-LX: 5 km).
3. **Réz kábeltípus (Auto MDI-X nélkül):**
   - **Eltérő** csoport (MDI ↔ MDI-X, pl. router–switch, PC–switch) → **straight-through**
   - **Azonos** csoport (router–router, switch–switch) → **crossover**

### Kitöltött táblázat

| # | Kapcsolat | Kábeltípus | Indoklás |
|---|---|---|---|
| 1 | R1 – R2 | **Copper Cross-Over** | 50 m < 100 m, így réz is jó. Router–router azonos típus (MDI–MDI). |
| 2 | R1 – R3 | **Fiber – single-mode** | 3 km, rézzel nem megy. Multimode-dal sem (max. néhány száz m). |
| 3 | R3 – R4 | **Fiber – multimode** | 250 m > 100 m, ezért optika kell. Ekkora távra a multimode is elég, és olcsóbb. |
| 4 | R2 – SW1 | Copper Straight-Through | Router (MDI) – switch (MDI-X) |
| 5 | R2 – SW2 | Copper Straight-Through | Router – switch |
| 6 | SW1 – SW2 | **Copper Cross-Over** | Switch – switch (MDI-X–MDI-X) |
| 7 | SW1 – SW3 | **Copper Cross-Over** | Switch – switch |
| 8 | SW2 – SW4 | **Copper Cross-Over** | Switch – switch |
| 9 | SW3 – PC1 | Copper Straight-Through | Switch – PC |
| 10 | SW4 – PC2 | Copper Straight-Through | Switch – PC |
| 11 | R4 – SW5 | Copper Straight-Through | Router – switch |
| 12 | R4 – SW6 | Copper Straight-Through | Router – switch |
| 13 | SW5 – SW6 | **Copper Cross-Over** | Switch – switch |
| 14 | SW5 – SW7 | **Copper Cross-Over** | Switch – switch |
| 15 | SW6 – SW8 | **Copper Cross-Over** | Switch – switch |
| 16 | SW7 – PC3 | Copper Straight-Through | Switch – PC |
| 17 | SW8 – SRV1 | Copper Straight-Through | Switch – szerver |

Összesen: **8 straight-through, 7 crossover, 2 fiber**.

### Portválasztás

- Az optikai kapcsolatokhoz (R1–R3, R3–R4) a routerek **GigabitEthernet** (fiber) portját kell használni. R3-nak pont 2 ilyen portja van, egy R1, egy R4 felé.
- R2 mindhárom FastEthernet portja foglalt lesz (R1, SW1, SW2).
- A többi kapcsolatnál bármelyik szabad FastEthernet port jó.

</details>

---

## Ellenőrzés

1. **Kapcsolatjelzők (link lights):** a kábelek két végén lévő pötty színe:
   - **zöld** – a port működik
   - **narancs** – a switchport éppen indul (STP, kb. 30 másodperc, aztán zöld lesz)
   - **piros** – nincs kapcsolat: rossz kábeltípus, vagy a port le van tiltva
2. **A routerek felőli vég piros lesz, és ez normális!** A router interfészei alapból `shutdown` állapotban vannak (lásd Day 8). Ha zöldet akarsz látni, a router CLI-jében kapcsold be őket:

   ```text
   R1> enable
   R1# configure terminal
   R1(config)# interface fastEthernet0/0
   R1(config-if)# no shutdown
   ```

   A pontos interfészneveket a router CLI-jében a `show ip interface brief` paranccsal látod.
3. **Kábeltípus visszaellenőrzése:** vidd az egeret egy kábel fölé, és a Packet Tracer kiírja a két végpont portját. A vonal stílusából (folytonos vagy szaggatott) látod a típust.
4. **Mentsd el** a megoldást külön fájlba.

> **Hibakeresés:** ha egy switch–switch kapcsolat két vége piros, valószínűleg straight-through kábelt használtál crossover helyett. Töröld a kábelt (*Delete* eszköz vagy `Del` gomb), és húzd be újra.

---

## Mit tanultam?

- A **100 m** a réz Ethernet határa, efölött optika kell.
- **Multimode** néhány száz méterig, **single-mode** kilométeres távolságra.
- Auto MDI-X nélkül: **eltérő eszközcsoport → straight-through, azonos → crossover**.
- A router portjai alapból **le vannak tiltva**, a switch portjai **nem**.
- A valóságban az Auto MDI-X miatt szinte mindenhol straight-through kábelt használnak, de a vizsgán a fenti szabály kell.

> **Saját jegyzet:** ide írd, mi okozott nehézséget, mit rontottál el elsőre.

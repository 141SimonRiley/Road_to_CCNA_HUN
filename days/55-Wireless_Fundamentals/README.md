# Day 55 – Wireless Fundamentals (Vezeték nélküli alapok)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 55 |
| **Témakör** | Network Fundamentals / Network Access – Wi-Fi alapok |
| **Forrás** | [Day 55 – Wireless Fundamentals](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A vezeték nélküli hálózatok sajátosságainak (közös közeg, CSMA/CA, jelterjedési jelenségek) megértése, az RF alapok (amplitúdó, frekvencia, sávok, csatornák), a 802.11 szabványok, a service set-ek (IBSS, BSS, ESS, MBSS), a distribution system és az AP üzemmódok ismerete. |

> **Videó fejezetei:** Introduction · Things we'll cover · Wireless networks intro · Signal absorption · reflection · refraction · diffraction · scattering · Radio Frequency (RF) · RF Bands (2.4 GHz, 5 GHz) · RF Channels · 802.11 standards · Service Sets (IBSS, BSS, ESS, MBSS) · Distribution System · AP Operational Modes · Review · Things we covered · Quiz 1–5

---

## Tartalom

1. [Wireless Networks Intro – A vezeték nélküli hálózatok sajátosságai](#1-wireless-networks-intro--a-vezeték-nélküli-hálózatok-sajátosságai)
2. [Signal Behavior – Elnyelés, visszaverődés, törés, elhajlás, szóródás](#2-signal-behavior--elnyelés-visszaverődés-törés-elhajlás-szóródás)
3. [Radio Frequency (RF) – Rádiófrekvencia](#3-radio-frequency-rf--rádiófrekvencia)
4. [RF Bands & Channels – Sávok és csatornák](#4-rf-bands--channels--sávok-és-csatornák)
5. [802.11 Standards – Wi-Fi szabványok](#5-80211-standards--wi-fi-szabványok)
6. [Service Sets – IBSS, BSS, ESS, MBSS](#6-service-sets--ibss-bss-ess-mbss)
7. [Distribution System – Elosztó rendszer](#7-distribution-system--elosztó-rendszer)
8. [AP Operational Modes – AP üzemmódok](#8-ap-operational-modes--ap-üzemmódok)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Wi-Fi tervezés](#10-network-engineer-szempont--wi-fi-tervezés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Wireless Networks Intro – A vezeték nélküli hálózatok sajátosságai

- A Wi-Fi szabványokat az **IEEE 802.11** írja le; a **Wi-Fi Alliance** teszteli és tanúsítja az eszközök együttműködését (a „Wi-Fi” védjegy az övék).
- A vezeték nélküli közeg **közös** (shared) – minden eszköz ugyanazt a rádiócsatornát használja → **half-duplex**, egyszerre csak egy eszköz adhat.
- Ütközéskezelés: **CSMA/CA** (Collision **Avoidance**) – küldés előtt figyeli a csatornát, ha foglalt, **véletlen ideig vár**; opcionálisan **RTS/CTS** (Request to Send / Clear to Send) üzenetekkel foglal.
  - Vezetékes Ethernetben (hub) CSMA/**CD** volt – Detection.
- További kihívások:
  - **Lefedettség** – a jel gyengül, akadályok csökkentik,
  - **Interferencia** – más eszközök (más Wi-Fi hálózatok, mikrohullámú sütő, Bluetooth),
  - **Szabályozás** – az országok hatóságai szabályozzák a használható frekvenciákat és teljesítményt,
  - **Biztonság** – bárki a hatótávon belül „hallja” a jelet → titkosítás kell (Day 57).

---

## 2. Signal Behavior – Elnyelés, visszaverődés, törés, elhajlás, szóródás

| Jelenség | Leírás | Példa |
|---|---|---|
| **Absorption** (elnyelés) | Az anyag elnyeli a jel energiáját → gyengül | Falak, víz, emberi test |
| **Reflection** (visszaverődés) | A jel visszapattan egy felületről | Fém (lift, fémajtó) |
| **Refraction** (törés) | A jel iránya megváltozik eltérő sűrűségű közegbe lépve | Üveg, víz |
| **Diffraction** (elhajlás) | A jel megkerül egy akadályt → „árnyék” keletkezik mögötte | Oszlop, sarok |
| **Scattering** (szóródás) | Egyenetlen felület/részecskék szétszórják a jelet | Por, köd, egyenetlen fal |

---

## 3. Radio Frequency (RF) – Rádiófrekvencia

- A Wi-Fi **elektromágneses hullámokat** (rádióhullámokat) használ.
- **Amplitúdó:** a hullám maximális erőssége.
- **Frekvencia:** a teljes ciklusok száma másodpercenként – mértékegysége **Hz** (hertz). 1 GHz = 10⁹ Hz.
- **Periódus:** egy ciklus ideje (a frekvencia reciproka).
- A rádióhullámok tartománya kb. 30 Hz – 300 GHz; a Wi-Fi a **2,4 GHz**, **5 GHz** és **6 GHz** sávot használja.

---

## 4. RF Bands & Channels – Sávok és csatornák

| Sáv | Jellemző |
|---|---|
| **2,4 GHz** (2,400–2,4835 GHz) | **Nagyobb hatótáv**, jobban áthatol a falakon; de **zsúfolt**, csak **3 nem átfedő csatorna** |
| **5 GHz** (5,150–5,825 GHz) | **Kisebb hatótáv**, de **sok nem átfedő csatorna**, kevesebb interferencia |
| **6 GHz** (Wi-Fi 6E / 7) | Új sáv, sok csatorna, rövid hatótáv |

**Csatornák a 2,4 GHz-es sávban:**
- A csatornák **5 MHz**-re vannak egymástól, de egy csatorna kb. **22 MHz** széles → **átfedik** egymást.
- Nem átfedő csatornák: **1, 6, 11** (Észak-Amerikában és általában javasolt).
- Egymás melletti AP-k **eltérő** nem átfedő csatornát kapjanak – a „méhsejt” (honeycomb) minta.

```text
  Csatorna:  1    2    3    4    5    6    7    8    9    10   11
             |=========|                                          ← 1
                                 |=========|                      ← 6
                                                     |=========|  ← 11

      [1]  [6]  [11]
        [11]  [1]  [6]          ← méhsejt minta: a szomszédos AP-k nem ugyanazt használják
      [1]  [6]  [11]
```

---

## 5. 802.11 Standards – Wi-Fi szabványok

| Szabvány | Wi-Fi név | Sáv | Max. elméleti sebesség |
|---|---|---|---|
| 802.11 | – | 2,4 GHz | 2 Mbps |
| **802.11b** | – | **2,4 GHz** | 11 Mbps |
| **802.11a** | – | **5 GHz** | 54 Mbps |
| **802.11g** | – | **2,4 GHz** | 54 Mbps |
| **802.11n** | **Wi-Fi 4** | **2,4 / 5 GHz** | 600 Mbps |
| **802.11ac** | **Wi-Fi 5** | **5 GHz** | 6,93 Gbps |
| **802.11ax** | **Wi-Fi 6** (6E: + 6 GHz) | **2,4 / 5 / 6 GHz** | 9,6 Gbps |
| 802.11be | Wi-Fi 7 | 2,4 / 5 / 6 GHz | ~46 Gbps |

> **MIMO** (Multiple Input Multiple Output – több antenna) a 802.11n-től kezdve – ez emeli a sebességet.

---

## 6. Service Sets – IBSS, BSS, ESS, MBSS

A **service set** a vezeték nélküli eszközök egy csoportja. Az **SSID** (Service Set Identifier) a hálózat **ember által olvasható** neve (nem kell egyedinek lennie).

| Típus | Leírás |
|---|---|
| **IBSS** (Independent BSS, **ad hoc**) | Két vagy több vezeték nélküli eszköz **közvetlenül**, AP nélkül kommunikál (pl. fájlküldés). Nem skálázható. |
| **BSS** (Basic Service Set) | A kliensek egy **AP**-hez csatlakoznak, minden forgalom az AP-n megy át. Az AP-t (a rádióját) a **BSSID** azonosítja (= az AP rádiójának **MAC-címe**). A lefedett terület a **BSA** (Basic Service Area). Az AP-hez csatlakozott kliensek = **associated**. |
| **ESS** (Extended Service Set) | **Több AP** ugyanazzal az **SSID**-vel, de mind **saját BSSID**-vel, vezetékes hálózattal összekötve. A kliens **roamingolhat** AP-ról AP-ra. Az AP-k BSA-i **10–15%-ban átfedjenek**, és **eltérő csatornát** használjanak. |
| **MBSS** (Mesh BSS) | Ahol nehéz kábelt húzni minden AP-hoz: az AP-k **vezeték nélkül** kapcsolódnak egymáshoz (két rádió: egy a klienseknek, egy a mesh-nek – **backhaul**). Legalább egy AP (**RAP** – root AP) vezetékes, a többi (**MAP** – mesh AP) rádión éri el. |

```mermaid
flowchart TB
    DS["Distribution System<br/>(vezetékes hálózat)"] --- AP1["AP1<br/>SSID: CORP<br/>BSSID: aa:..:01<br/>ch 1"]
    DS --- AP2["AP2<br/>SSID: CORP<br/>BSSID: aa:..:02<br/>ch 6"]
    AP1 -. "roaming" .- AP2
    AP1 --- C1["Kliens"]
    AP2 --- C2["Kliens"]
```

---

## 7. Distribution System – Elosztó rendszer

- A **DS** (Distribution System) az a **vezetékes** hálózat, amelyhez az AP-k kapcsolódnak – az AP a vezeték nélküli (802.11) és a vezetékes (802.3) hálózat között **híd** (bridge).
- Egy AP **több SSID**-t (WLAN-t) is sugározhat; mindegyik SSID egy **VLAN**-hoz tartozik, és saját **BSSID**-je van (általában a rádió MAC-jéből, kis eltéréssel). Az AP és a switch közötti link ilyenkor **trunk**.

---

## 8. AP Operational Modes – AP üzemmódok

| Mód | Leírás |
|---|---|
| **Repeater** | Kiterjeszti egy másik AP lefedettségét – a jelet újra kisugározza (ugyanazon vagy más csatornán). Csökkenti az áteresztőképességet (minden frame kétszer megy át). |
| **Workgroup Bridge (WGB)** | Az AP **kliensként** csatlakozik egy másik AP-hez, és a hozzá **vezetékkel** kapcsolódó eszközöknek ad hozzáférést (pl. vezetékes eszköz Wi-Fi-re kötése). Universal WGB: bármely gyártó AP-jével (csak egy eszköz), Cisco WGB: több eszköz. |
| **Outdoor Bridge** | **Két távoli hálózat** összekötése vezeték nélkül (pl. két épület), irányított antennákkal. **Point-to-point** vagy **point-to-multipoint**. |

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik közeghozzáférési módszert használja a Wi-Fi, és miért nem a CSMA/CD-t?

<details><summary>Megoldás</summary>

**CSMA/CA** – a vezeték nélküli eszköz adás közben nem tudja érzékelni az ütközést, ezért megpróbálja **elkerülni** (vár, RTS/CTS).

</details>

### Quiz 2

Melyik 3 nem átfedő csatornát használjuk a 2,4 GHz-es sávban?

<details><summary>Megoldás</summary>

**1, 6, 11.**

</details>

### Quiz 3

Melyik szabvány a Wi-Fi 6, és milyen sávokon működik?

<details><summary>Megoldás</summary>

**802.11ax** – 2,4 és 5 GHz (Wi-Fi 6E: + 6 GHz).

</details>

### Quiz 4

Mi a BSSID?

<details><summary>Megoldás</summary>

A BSS (az AP rádiója/WLAN-ja) egyedi azonosítója – az AP rádiójának **MAC-címe**.

</details>

### Quiz 5

Két épületet kell vezeték nélkül összekötni. Melyik AP üzemmódot használod?

<details><summary>Megoldás</summary>

**Outdoor bridge** (point-to-point).

</details>

---

## 10. Network Engineer szempont – Wi-Fi tervezés

- **Site survey** (helyszíni felmérés) nélkül ne telepíts AP-kat – a falak, fémszerkezetek drasztikusan befolyásolják a lefedettséget.
- A 2,4 GHz-et ma inkább csak IoT/régi eszközökhöz tartjuk; a kliensek többsége 5/6 GHz-en jobb.
- Túl sok AP túl nagy teljesítménnyel = **co-channel interference** – néha kevesebb teljesítmény jobb.
- Roamingnál a csatornatervezés és az átfedés (10–15%) kritikus a hanghívásokhoz.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| 802.11 | IEEE szabvány; Wi-Fi Alliance tanúsít |
| Közeghozzáférés | Half-duplex, **CSMA/CA**, RTS/CTS |
| Jelenségek | Absorption, reflection, refraction, diffraction, scattering |
| RF | Amplitúdó, frekvencia (Hz), periódus |
| 2,4 GHz | Nagyobb hatótáv, **1/6/11** nem átfedő csatorna |
| 5 GHz | Kisebb hatótáv, sok nem átfedő csatorna |
| Szabványok | b (2,4), a (5), g (2,4), **n = Wi-Fi 4**, **ac = Wi-Fi 5**, **ax = Wi-Fi 6** |
| Service setek | IBSS (ad hoc), BSS (1 AP, BSSID = MAC), ESS (több AP, azonos SSID, roaming), MBSS (mesh) |
| DS | A vezetékes hálózat; több SSID = több VLAN, trunk az AP felé |
| AP módok | Repeater, workgroup bridge, outdoor bridge |

### Legfontosabb megjegyzendő ismeretek

- **CSMA/CA**, half-duplex.
- **2,4 GHz: 1, 6, 11**; az 5 GHz rövidebb hatótávú, de több csatornás.
- **802.11n/ac/ax = Wi-Fi 4/5/6**.
- **SSID vs BSSID**, BSS / ESS / IBSS / MBSS.

> **Kapcsolódó későbbi tananyag:** Day 56 – Wireless Architectures · Day 57 – Wireless Security · Day 58 – Wireless Configuration.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik ütközéskezelési módszert használja a Wi-Fi?
- A) CSMA/CD
- B) CSMA/CA
- C) Token passing
- D) Full-duplex

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik csatornakészlet nem átfedő a 2,4 GHz-es sávban?
- A) 1, 5, 9
- B) 1, 6, 11
- C) 2, 7, 12
- D) 1, 4, 8, 11

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik szabvány működik **csak** az 5 GHz-es sávban?
- A) 802.11b
- B) 802.11g
- C) 802.11ac
- D) 802.11n

<details><summary>Megoldás</summary>

**C)** (és a 802.11a)

</details>

**4.** Mi jellemző az ESS-re?
- A) Az eszközök AP nélkül, közvetlenül kommunikálnak
- B) Több AP ugyanazzal az SSID-vel, különböző BSSID-vel
- C) Egyetlen AP, egyetlen BSSID
- D) Az AP-k vezeték nélkül kapcsolódnak egymáshoz backhaul rádióval

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik jelenség írja le, amikor a jel megkerül egy akadályt?
- A) Reflection
- B) Refraction
- C) Diffraction
- D) Absorption

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 46 – QoS (Part 1) (Szolgáltatásminőség 1. – Voice VLAN)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 46 |
| **Témakör** | IP Services / Network Access – IP telefonok, Voice VLAN, PoE, QoS alapok |
| **Forrás** | [Day 46 – QoS (Part 1)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az IP telefonok csatlakoztatásának és a Voice VLAN beállításának megértése, a Power over Ethernet (PoE) működése és szabványai, a QoS célja (sávszélesség, késleltetés, jitter, csomagvesztés), a sorban állás (queuing), a TCP global synchronization és a RED/WRED. |

> **Videó fejezetei:** Introduction · Things we'll cover · IP Phones · Voice VLAN configuration · Power over Ethernet (PoE) · QoS intro · Queuing · TCP global synchronization · Random Early Detection (RED) · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 46 Lab – Voice VLANs (hang VLAN)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [IP Phones – IP telefonok](#1-ip-phones--ip-telefonok)
2. [Voice VLAN Configuration – Voice VLAN beállítása](#2-voice-vlan-configuration--voice-vlan-beállítása)
3. [Power over Ethernet (PoE) – Áram az Ethernet kábelen](#3-power-over-ethernet-poe--áram-az-ethernet-kábelen)
4. [QoS Intro – Mi a QoS?](#4-qos-intro--mi-a-qos)
5. [Queuing – Sorban állás](#5-queuing--sorban-állás)
6. [TCP Global Synchronization & RED](#6-tcp-global-synchronization--red)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – Hang a hálózaton](#8-network-engineer-szempont--hang-a-hálózaton)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. IP Phones – IP telefonok

- Régen a telefonhálózat (**PSTN**, analóg/PBX) és az adathálózat **külön** volt. Ma a **VoIP** (Voice over IP) IP telefonokkal a hang az adathálózaton megy → egy hálózat, kevesebb költség.
- Az IP telefon **beépített 3 portos switchet** tartalmaz: egy port a switch felé (uplink), egy a PC felé, egy belső a telefonnak. Így **egy kábellel** csatlakozik a telefon és a mögötte lévő PC.

```mermaid
flowchart LR
    SW["SW1<br/>F0/1"] -- "VLAN 10 (data, untagged)<br/>+ VLAN 11 (voice, tagged)" --- PH["IP telefon<br/>(belső 3 portos switch)"]
    PH --- PC["PC"]
```

- Cél: a hang- és adatforgalom **külön VLAN**-ban legyen (QoS és biztonság miatt). A PC forgalma **untagged** (data/access VLAN), a telefoné **802.1Q taggel** jelölt (voice VLAN).

---

## 2. Voice VLAN Configuration – Voice VLAN beállítása

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10       ! data VLAN (PC)
SW1(config-if)# switchport voice vlan 11        ! voice VLAN (telefon)
```

- A switch **CDP**-vel (vagy LLDP-MED-del) közli a telefonnal a voice VLAN-t, a telefon ezután VLAN 11 taggel küldi a hangot.
- Bár a port két VLAN-t hordoz, **nem trunk** – ez egy access port voice VLAN-nal (Cisco: „multi-VLAN access port”).

```text
SW1# show interfaces g0/1 switchport
Administrative Mode: static access
Operational Mode: static access
Access Mode VLAN: 10 (Data)
Voice VLAN: 11 (Voice)

SW1# show interfaces trunk         ! a g0/1 NEM jelenik meg
```

---

## 3. Power over Ethernet (PoE) – Áram az Ethernet kábelen

- A **PoE** lehetővé teszi, hogy a **PSE** (Power Sourcing Equipment, pl. switch) az UTP kábelen **áramot** adjon a **PD**-nek (Powered Device: IP telefon, AP, kamera) – nincs szükség külön tápra.
- A PSE először **érzékeli** (detection), hogy PoE-eszköz van-e a porton, és **osztályozza** (classification), mennyi áram kell neki, csak utána ad tápot.
- **Power policing:** véd a túlzott fogyasztás ellen.

| Szabvány | Név | Max. teljesítmény (PSE portonként) |
|---|---|---|
| Cisco Inline Power (ILP) | Cisco-saját, régi | 7 W |
| **802.3af** | PoE | **15,4 W** |
| **802.3at** | PoE+ | **30 W** |
| **802.3bt** | UPoE / PoE++ | **60 W** (Type 3), **100 W** (Type 4) |

```text
SW1(config-if)# power inline police                 ! alapértelmezett: túllépéskor err-disable + log
SW1(config-if)# power inline police action log      ! csak log, újraindítja a PoE-t a porton
SW1# show power inline police
```

---

## 4. QoS Intro – Mi a QoS?

A **QoS** (Quality of Service) a hálózati forgalom **priorizálása** és kezelése, hogy a fontos/érzékeny alkalmazások (hang, videó) torlódáskor is jól működjenek.

| Jellemző | Jelentés | Ajánlott határ hanghoz |
|---|---|---|
| **Bandwidth** | Sávszélesség – mennyi adat mehet át | (garantált rész a hangnak) |
| **Delay** (latency) | Egyirányú késleltetés | **≤ 150 ms** |
| **Jitter** | A késleltetés **ingadozása** | **≤ 30 ms** |
| **Loss** | Csomagvesztés | **≤ 1%** |

> Valós idejű hang/videó UDP-n megy – az elveszett csomagot nem küldi újra, ezért a hálózatnak kell minimalizálnia a késleltetést, jittert és vesztést.

---

## 5. Queuing – Sorban állás

- Ha egy interfész nem tudja azonnal továbbítani a csomagot (torlódás), az **kimeneti sorba** (queue) kerül.
- Ha a sor megtelik, az újonnan érkező csomagok **eldobódnak** – ez a **tail drop**.
- A sorban várakozás növeli a **delay**-t és a **jitter**-t; a tail drop **loss**-t okoz.

---

## 6. TCP Global Synchronization & RED

**TCP global synchronization:**
1. A sor megtelik → tail drop → sok TCP kapcsolat csomagjai egyszerre esnek ki.
2. Minden érintett TCP küldő **egyszerre csökkenti** az ablakméretét (window) → a link **alulterhelt** lesz.
3. Majd mind **egyszerre növeli** → újra torlódás → újra tail drop… hullámzó, rossz kihasználtság.

**RED (Random Early Detection):** amikor a sor **telítődni kezd** (egy küszöb felett), a router **véletlenszerűen** dob el néhány csomagot → csak **néhány** TCP kapcsolat lassít, nem mind egyszerre.

**WRED (Weighted RED):** ugyanez, de a csomag **jelölése** (prioritása, Day 47) alapján – az alacsonyabb prioritású forgalmat nagyobb eséllyel dobja.

```text
  Sor telítettsége:  0% ──── küszöb ──────── 100%
  RED:               nincs drop │ növekvő véletlen drop │ tail drop
```

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Az F0/5-ös porton egy IP telefon és mögötte egy PC van. Data VLAN 20, voice VLAN 30. Írd le a konfigurációt!

<details><summary>Megoldás</summary>

```text
interface f0/5
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 30
```

</details>

### Quiz 2

Megjelenik-e a voice VLAN-nal beállított port a `show interfaces trunk` kimenetben?

<details><summary>Megoldás</summary>

**Nem** – access portként működik (a voice forgalom taggelt, de a port nem trunk).

</details>

### Quiz 3

Melyik PoE szabvány ad legfeljebb 30 W-ot?

<details><summary>Megoldás</summary>

**802.3at (PoE+)**.

</details>

### Quiz 4

Mik a hangforgalom ajánlott QoS határai (delay, jitter, loss)?

<details><summary>Megoldás</summary>

Egyirányú késleltetés **≤ 150 ms**, jitter **≤ 30 ms**, csomagvesztés **≤ 1%**.

</details>

### Quiz 5

Mi a TCP global synchronization, és mi előzi meg?

<details><summary>Megoldás</summary>

Tail drop miatt sok TCP kapcsolat egyszerre csökkenti, majd növeli a küldési ablakát → hullámzó kihasználtság. **RED/WRED** előzi meg véletlenszerű korai eldobással.

</details>

---

## 8. Network Engineer szempont – Hang a hálózaton

- Új telephelynél a **PoE budget** (a switch teljes PoE kapacitása) gyakran szűk keresztmetszet: telefonok + AP-k + kamerák együtt.
- Hang és adat külön VLAN: a voice VLAN-ra külön DHCP scope, külön QoS policy, és a telefonok nem látják a PC-ket.
- Rossz hanghívás minőség (szaggatás, visszhang) = gyakran jitter vagy loss → nézd meg az interfész drop számlálóit (`show interfaces`, output drops).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| IP telefon | Beépített 3 portos switch; PC mögötte |
| Voice VLAN | `switchport voice vlan X`; hang taggelt, PC untagged; nem trunk; CDP közli |
| PoE | PSE → PD; detection, classification; 802.3af 15,4 W, at 30 W, bt 60/100 W |
| Power policing | `power inline police` (alap: err-disable) |
| QoS mutatók | Bandwidth, delay (≤150 ms), jitter (≤30 ms), loss (≤1%) |
| Tail drop | Teli sor → új csomagok eldobása |
| Global sync | Sok TCP egyszerre lassul/gyorsul |
| RED / WRED | Véletlen korai eldobás / prioritás szerint súlyozva |

### Legfontosabb megjegyzendő ismeretek

- **`switchport voice vlan`** – a voice VLAN taggelt, a data VLAN untagged.
- PoE szabványok és wattok.
- **Tail drop → TCP global synchronization → RED/WRED** megoldás.

> **Kapcsolódó későbbi tananyag:** Day 47 – QoS Part 2 (osztályozás, jelölés, DSCP, shaping/policing) · Day 36 – CDP/LLDP · Day 16–18 – VLAN-ok.

> 🧪 **Gyakorold:** [Day 46 Lab – Voice VLANs (hang VLAN)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik paranccsal állítod be a Voice VLAN-t egy porton?
- A) `switchport access voice 11`
- B) `switchport voice vlan 11`
- C) `voice-vlan 11`
- D) `switchport trunk voice 11`

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Mekkora a 802.3af PoE maximális teljesítménye portonként?
- A) 7 W
- B) 15,4 W
- C) 30 W
- D) 60 W

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Mi a jitter?
- A) Az elveszett csomagok aránya
- B) Az egyirányú késleltetés
- C) A késleltetés ingadozása
- D) A sávszélesség

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Mi a tail drop?
- A) A sor végén lévő csomagok priorizálása
- B) Teli sor esetén az újonnan érkező csomagok eldobása
- C) Véletlenszerű korai eldobás
- D) Az utolsó TCP szegmens újraküldése

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik mechanizmus dob el csomagokat véletlenszerűen, mielőtt a sor megtelik, a jelölésük alapján súlyozva?
- A) Tail drop
- B) RED
- C) WRED
- D) LLQ

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 56 – Wireless Architectures (Vezeték nélküli architektúrák)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 56 |
| **Témakör** | Network Access – 802.11 keretek, AP architektúrák, WLC telepítések |
| **Forrás** | [Day 56 – Wireless Architectures](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A 802.11 keretformátum és a csatlakozási (association) folyamat, a 802.11 üzenettípusok ismerete; az autonomous, lightweight (split-MAC, CAPWAP) és cloud-based AP architektúrák, a lightweight AP üzemmódok, valamint a WLC telepítési modellek (unified, cloud-based, embedded, Mobility Express) megértése. |

> **Videó fejezetei:** Introduction · Things we'll cover · 802.11 Frame Format · 802.11 Association process · 802.11 Message types · 802.11 Messages review · Autonomous APs · Lightweight APs · Traffic path: Autonomous vs Lightweight · Lightweight AP Operational modes · Cloud-based APs · WLC Deployments · Unified WLC · Cloud-based WLC · Embedded WLC · Cisco Mobility Express WLC · Things we covered · Quiz 1–5

---

## Tartalom

1. [802.11 Frame Format – A 802.11 keret](#1-80211-frame-format--a-80211-keret)
2. [802.11 Association Process – Csatlakozási folyamat](#2-80211-association-process--csatlakozási-folyamat)
3. [802.11 Message Types – Üzenettípusok](#3-80211-message-types--üzenettípusok)
4. [Autonomous APs – Önálló AP-k](#4-autonomous-aps--önálló-ap-k)
5. [Lightweight APs – Split-MAC és CAPWAP](#5-lightweight-aps--split-mac-és-capwap)
6. [Lightweight AP Operational Modes – Lightweight AP üzemmódok](#6-lightweight-ap-operational-modes--lightweight-ap-üzemmódok)
7. [Cloud-based APs – Felhőből menedzselt AP-k](#7-cloud-based-aps--felhőből-menedzselt-ap-k)
8. [WLC Deployments – WLC telepítési modellek](#8-wlc-deployments--wlc-telepítési-modellek)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – Melyik architektúra?](#10-network-engineer-szempont--melyik-architektúra)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. 802.11 Frame Format – A 802.11 keret

```text
  | Frame  | Duration | Addr 1 | Addr 2 | Addr 3 | Sequence | Addr 4 | QoS     | HT      | Body     | FCS |
  | Control| / ID     |        |        |        | Control  |        | Control | Control |          |     |
```

| Mező | Szerep |
|---|---|
| **Frame Control** | Keret típusa (management/control/data), altípus, egyéb jelzők |
| **Duration / ID** | Mennyi ideig foglalja a csatornát (vagy AID) |
| **Address 1–4** | Akár **4 cím**: forrás (SA), cél (DA), adó (TA), vevő (RA), BSSID – a keret típusától függően |
| **Sequence Control** | Sorszám, töredékszám (fragment) |
| **QoS Control** | QoS (802.11e) |
| **HT Control** | High Throughput (802.11n+) |
| **Body** | Adat (payload) |
| **FCS** | Hibaellenőrzés |

> A 802.11 keret **4 címmezőt** is tartalmazhat (az Ethernet csak 2-t) – mert a vezeték nélküli adó/vevő (pl. AP) eltérhet a végső forrástól/céltól.

---

## 2. 802.11 Association Process – Csatlakozási folyamat

A kliens állapotai: **nincs hitelesítve, nincs csatlakozva** → **hitelesítve, nincs csatlakozva** → **hitelesítve és csatlakozva**.

**AP felderítés:**
- **Passive scanning:** a kliens a **beacon** üzeneteket hallgatja (az AP rendszeresen, kb. 100 ms-onként sugározza).
- **Active scanning:** a kliens **probe request**-et küld, az AP **probe response**-szal válaszol.

```mermaid
sequenceDiagram
    participant C as Kliens
    participant AP as AP
    C->>AP: Probe request
    AP->>C: Probe response
    C->>AP: Authentication request
    AP->>C: Authentication response
    C->>AP: Association request
    AP->>C: Association response
    Note over C,AP: Csatlakozva – jöhet a (Day 57) biztonsági kulcscsere és az adat
```

---

## 3. 802.11 Message Types – Üzenettípusok

| Típus | Cél | Példák |
|---|---|---|
| **Management** | BSS-ek felderítése, csatlakozás, kezelés | Beacon, probe req/resp, authentication, association req/resp, **deauthentication**, disassociation |
| **Control** | A közeghozzáférés vezérlése, kézbesítés megerősítése | **RTS**, **CTS**, **ACK** |
| **Data** | Tényleges adat (payload) | Data frame |

---

## 4. Autonomous APs – Önálló AP-k

- **Önállóan** működő AP-k, nincs központi vezérlő – **egyenként** kell konfigurálni (SSID, VLAN, csatorna, teljesítmény, biztonság…).
- Saját menedzsment IP-cím; a switch felé **trunk** (minden WLAN-hoz VLAN).
- Az adatforgalom az AP-ból **közvetlenül** a vezetékes hálózatba megy.
- Kis hálózatban megfelelő; nagyban a VLAN-ok **kiterjesztése** az összes AP-ig (nagy L2 domain) és az egyenkénti konfiguráció nehézkes.
- Működhetnek repeater, outdoor bridge, workgroup bridge módban.

---

## 5. Lightweight APs – Split-MAC és CAPWAP

- A funkciók **meg vannak osztva** az AP és egy központi **WLC** (Wireless LAN Controller) között – **split-MAC** architektúra.

| AP (valós idejű feladatok) | WLC (menedzsment feladatok) |
|---|---|
| Frame-ek küldése/fogadása | RF menedzsment (csatorna, teljesítmény) |
| Beacon, probe response | Biztonság / QoS menedzsment |
| Titkosítás / visszafejtés (frame szinten) | Kliens hitelesítés |
| ACK, frame priorizálás | Kliens csatlakozás, **roaming** kezelése |

- Az AP és a WLC között **CAPWAP** (Control And Provisioning of Wireless Access Points) **tunnelek**:
  - **Control tunnel** – **UDP 5246** – AP konfiguráció, vezérlés; **DTLS-sel titkosított** (alapból).
  - **Data tunnel** – **UDP 5247** – a kliensek forgalma az AP-tól a WLC-ig; alapból **nem** titkosított (opcionálisan DTLS).
- A WLC és az AP **digitális tanúsítványokkal** hitelesítik egymást.
- Az AP-hez csatlakozó switchport **access** port is lehet (a VLAN-ok a WLC-n vannak, a forgalom CAPWAP-ban jön).

```mermaid
flowchart LR
    C["Kliens"] -. "802.11" .- AP["Lightweight AP"]
    AP -- "CAPWAP tunnel<br/>control: UDP 5246 (DTLS)<br/>data: UDP 5247" --- WLC["WLC"]
    WLC --- NET["Vezetékes hálózat"]
```

**Forgalom útja:** autonomous AP-nál a forgalom az AP-ból közvetlenül megy a célhoz; lightweight AP-nál **a WLC-n keresztül** (két kliens között is, akár ugyanazon az AP-n!) – kivéve FlexConnect.

**Előnyök:** központi konfiguráció, skálázhatóság, dinamikus csatorna- és teljesítménybeállítás (**RRM**), egyszerű roaming, kliensek helymeghatározása, biztonság (rogue AP detektálás).

---

## 6. Lightweight AP Operational Modes – Lightweight AP üzemmódok

| Mód | Leírás |
|---|---|
| **Local** | **Alapértelmezett** – BSS-t biztosít, a kliensek forgalma CAPWAP-ban a WLC-hez megy. Szabadidejében más csatornákat is figyel. |
| **FlexConnect** | Mint a local, de ha a WLC-kapcsolat megszakad, a **forgalmat helyben** (az AP-ból közvetlenül) is továbbíthatja – telephelyeken (branch). |
| **Sniffer** | Nem szolgál ki klienseket; **csomagelfogás** (Wireshark felé). |
| **Monitor** | Nem szolgál ki klienseket; **IDS**-ként figyel (rogue AP-k, támadások). |
| **Rogue detector** | Nem használ rádiót; a **vezetékes** hálózatot figyeli rogue eszközök után (MAC-címek összevetése). |
| **SE-Connect** (Spectrum Expert) | Spektrumelemzés – minden csatornán figyeli az RF interferenciát. |
| **Bridge / Mesh** | Mesh hálózat vagy két hálózat összekötése (mint az autonomous outdoor bridge). |
| **Flex+Bridge** | FlexConnect + mesh. |

---

## 7. Cloud-based APs – Felhőből menedzselt AP-k

- Az autonomous és a lightweight közötti megoldás: az AP-k **felhőből** (pl. **Cisco Meraki** dashboard) menedzseltek – központi konfiguráció és felügyelet.
- Az **adatforgalom** az AP-ból **közvetlenül** a vezetékes hálózatba megy (nem a felhőbe) – csak a **menedzsment** forgalom megy a felhőbe.

---

## 8. WLC Deployments – WLC telepítési modellek

| Modell | Hol a WLC | Max. AP (tipikusan) |
|---|---|---|
| **Unified** | **Dedikált hardver** a központban (pl. adatközpontban) | ~**6000** AP / WLC |
| **Cloud-based** | **VM**-ként fut (privát/publikus felhőben vagy adatközpontban) | ~**3000** AP |
| **Embedded** | A **switch**-be integrálva (pl. Catalyst 9000) | ~**200** AP |
| **Mobility Express** | Az **AP**-be integrálva (egy AP vezérli a többit) | ~**100** AP |

> Az AP-k számán túl a döntés függ a hálózat méretétől és a redundanciaigénytől (több WLC).

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi a különbség a passive és az active scanning között?

<details><summary>Megoldás</summary>

**Passive:** a kliens az AP-k **beacon** üzeneteit hallgatja. **Active:** a kliens **probe request**-et küld, az AP probe response-szal válaszol.

</details>

### Quiz 2

Melyik kategóriába tartozik az RTS, CTS és ACK üzenet?

<details><summary>Megoldás</summary>

**Control** üzenetek.

</details>

### Quiz 3

Melyik porton fut a CAPWAP control és data tunnel, és melyik titkosított alapból?

<details><summary>Megoldás</summary>

Control: **UDP 5246** (DTLS-sel titkosított), data: **UDP 5247** (alapból nem titkosított).

</details>

### Quiz 4

Egy fióktelepi AP-nak a WLC-kapcsolat megszakadása esetén is ki kell szolgálnia a helyi klienseket. Melyik módot választod?

<details><summary>Megoldás</summary>

**FlexConnect.**

</details>

### Quiz 5

Melyik WLC telepítési modellben fut a WLC egy Catalyst switchen?

<details><summary>Megoldás</summary>

**Embedded.**

</details>

---

## 10. Network Engineer szempont – Melyik architektúra?

- Kis iroda: **Meraki** (cloud-based) vagy **Mobility Express / EWC** (az AP-ba épített vezérlő).
- Nagyvállalat: **unified** WLC-k (pl. Catalyst 9800) **HA** párban, vagy SD-Access-szel integrálva.
- A CAPWAP portokat (UDP 5246/5247) a tűzfalakon engedni kell az AP-k és a WLC között.
- A **local** módú AP-k forgalma a WLC-n megy át – a WLC uplinkjeit a teljes Wi-Fi forgalomra kell méretezni.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| 802.11 keret | Akár 4 címmező; Frame Control, Duration, Sequence, QoS, HT, Body, FCS |
| Association | Probe → Authentication → Association (beacon = passive scanning) |
| Üzenettípusok | Management (beacon, probe, auth, assoc, deauth), Control (RTS, CTS, ACK), Data |
| Autonomous AP | Egyenként konfigurált, trunk, forgalom közvetlenül |
| Lightweight AP | Split-MAC + **WLC**; **CAPWAP**: control UDP **5246** (DTLS), data UDP **5247** |
| LAP módok | **Local** (alap), **FlexConnect**, sniffer, monitor, rogue detector, SE-Connect, bridge/mesh, flex+bridge |
| Cloud-based | Meraki; menedzsment a felhőben, adat helyben |
| WLC modellek | Unified (~6000), cloud-based VM (~3000), embedded switch (~200), Mobility Express AP (~100) |

### Legfontosabb megjegyzendő ismeretek

- **Split-MAC** feladatmegosztás AP ↔ WLC.
- **CAPWAP** két tunnel, két port.
- **Local** mód az alapértelmezett, **FlexConnect** helyben is switchel.
- WLC telepítési modellek és kapacitásuk.

> **Kapcsolódó későbbi tananyag:** Day 57 – Wireless Security · Day 58 – Wireless Configuration · Day 62 – SDN (Catalyst Center).

---

## Quiz – Ellenőrző kérdések

**1.** Melyik protokoll köti össze a lightweight AP-t és a WLC-t?
- A) LWAPP
- B) CAPWAP
- C) GRE
- D) IPsec

<details><summary>Megoldás</summary>

**B)** (a régebbi LWAPP elődjét váltotta)

</details>

**2.** Melyik a lightweight AP alapértelmezett módja?
- A) FlexConnect
- B) Monitor
- C) Local
- D) Bridge

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** Melyik feladat a **WLC** felelőssége split-MAC architektúrában?
- A) Beacon küldése
- B) ACK küldése
- C) RF menedzsment és kliens hitelesítés
- D) Frame-ek titkosítása

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Melyik 802.11 üzenetet sugározza az AP rendszeresen a hálózat hirdetésére?
- A) Probe request
- B) Beacon
- C) Association response
- D) CTS

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik WLC telepítési modell fut VM-ként?
- A) Unified
- B) Cloud-based
- C) Embedded
- D) Mobility Express

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

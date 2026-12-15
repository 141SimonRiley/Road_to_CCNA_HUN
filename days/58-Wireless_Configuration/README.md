# Day 58 – Wireless Configuration (Vezeték nélküli konfiguráció)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 58 |
| **Témakör** | Network Access – WLC és WLAN beállítása |
| **Forrás** | [Day 58 – Wireless Configuration](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Egy WLC-alapú vezeték nélküli hálózat felépítése: a switch-oldali beállítások (VLAN-ok, trunk/LAG a WLC felé, access port az AP-knak), a WLC kezdeti beállítása, a GUI elérése, a WLC portjai és interfészei, dinamikus interfészek és WLAN-ok létrehozása (biztonság, QoS), valamint a kliensek csatlakoztatása és ellenőrzése. |

> **Videó fejezetei:** Introduction · Things we'll cover · Network Topology · Switch configuration (1) · Switch configuration (2) · WLC Initial Setup (CLI) · Accessing the WLC GUI · WLC Configuration · WLC Ports/Interfaces · WLC Configuration (Interfaces) · WLC Configuration (WLANs) · Connecting clients · Examining further settings/info · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 58 Lab – Wireless LANs (WLC és WLAN beállítása)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Network Topology – A példa hálózat](#1-network-topology--a-példa-hálózat)
2. [Switch Configuration – A switch beállítása](#2-switch-configuration--a-switch-beállítása)
3. [WLC Initial Setup & GUI Access – Kezdeti beállítás](#3-wlc-initial-setup--gui-access--kezdeti-beállítás)
4. [WLC Ports – Fizikai portok](#4-wlc-ports--fizikai-portok)
5. [WLC Interfaces – Logikai interfészek](#5-wlc-interfaces--logikai-interfészek)
6. [WLC Configuration (Interfaces) – Dinamikus interfész létrehozása](#6-wlc-configuration-interfaces--dinamikus-interfész-létrehozása)
7. [WLC Configuration (WLANs) – WLAN létrehozása](#7-wlc-configuration-wlans--wlan-létrehozása)
8. [Connecting Clients & Further Settings – Kliensek és további beállítások](#8-connecting-clients--further-settings--kliensek-és-további-beállítások)
9. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#9-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
10. [Network Engineer szempont – WLC üzemeltetés](#10-network-engineer-szempont--wlc-üzemeltetés)
11. [Összefoglalás – CCNA vizsgafókusz](#11-összefoglalás--ccna-vizsgafókusz)
12. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Network Topology – A példa hálózat

```mermaid
flowchart TB
    R1["R1<br/>(DHCP szerver, gateway)"] -- "trunk" --- SW1["SW1"]
    SW1 -- "LAG (EtherChannel)<br/>trunk: VLAN 10, 100, 200" --- WLC["WLC<br/>mgmt: VLAN 10"]
    SW1 -- "access VLAN 10" --- AP1["LAP1"]
    SW1 -- "access VLAN 10" --- AP2["LAP2"]
    AP1 -. "SSID: Internal (VLAN 100)<br/>SSID: Guest (VLAN 200)" .- CL["Kliensek"]
```

| VLAN | Szerep |
|---|---|
| 10 | **Menedzsment** (WLC, AP-k, CAPWAP) |
| 100 | Belső felhasználók WLAN-ja |
| 200 | Vendég WLAN |

---

## 2. Switch Configuration – A switch beállítása

```text
SW1(config)# vlan 10
SW1(config-vlan)# name Management
SW1(config-vlan)# vlan 100
SW1(config-vlan)# name Internal
SW1(config-vlan)# vlan 200
SW1(config-vlan)# name Guest

! A WLC felé: LAG – a WLC csak statikus EtherChannelt támogat (mode on), LACP/PAgP-t nem!
SW1(config)# interface range g1/0/1 - 2
SW1(config-if-range)# channel-group 1 mode on
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,100,200

! Az AP-k felé: access port a menedzsment VLAN-ban (local mode → CAPWAP-ban jön minden)
SW1(config)# interface range g1/0/5 - 6
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# spanning-tree portfast
```

> **FlexConnect** módú AP-nál a switchport legyen **trunk**, mert ott az AP helyben teszi VLAN-ba a forgalmat.

A routeren a VLAN-okhoz subinterfészek (ROAS) vagy SVI-k, DHCP poolok VLAN-onként (a kliensek és az AP-k is DHCP-vel kapnak címet). Az AP-k a WLC-t pl. **DHCP option 43** vagy DNS (`CISCO-CAPWAP-CONTROLLER`) segítségével találhatják meg, ha más alhálózatban van.

---

## 3. WLC Initial Setup & GUI Access – Kezdeti beállítás

- Első indításkor a **konzolon** a setup varázsló kéri: admin felhasználó/jelszó, a **management interface** IP-címe, maszkja, gateway, VLAN, DHCP szerver, virtuális interfész címe, mobility group, alap SSID, ország, NTP…
- Utána a **GUI** böngészőből érhető el: `https://<management IP>`.

| Hozzáférés | Protokoll |
|---|---|
| CLI | Konzol, Telnet, **SSH** |
| GUI | HTTP, **HTTPS** |

---

## 4. WLC Ports – Fizikai portok

| Port | Szerep |
|---|---|
| **Service port** | **Out-of-band** menedzsment – csak **access** (egy VLAN), saját IP; a WLC indulásakor/helyreállításkor is elérhető |
| **Distribution system port** | A normál forgalom (AP-k, kliensek, menedzsment) – a switch felé **trunk**; több port **LAG**-ba fogható |
| **Console port** | Konzol (RJ45 / USB) |
| **Redundancy port** | Másik WLC-hez (**HA** – high availability, SSO) |

---

## 5. WLC Interfaces – Logikai interfészek

| Interfész | Szerep |
|---|---|
| **Management interface** | In-band menedzsment, **CAPWAP** tunnelek végpontja, RADIUS/NTP/Syslog forgalom |
| **Redundancy management interface** | HA esetén a standby WLC menedzsmentje |
| **Virtual interface** | Kliensek felé – pl. DHCP relay, web-auth (captive portal) oldal; nem routolható cím (pl. 192.0.2.1) |
| **Service port interface** | A service port IP-je |
| **Dynamic interface** | **WLAN ↔ VLAN** összerendelés – minden kliens-VLAN-hoz egy (pl. Internal → VLAN 100) |

---

## 6. WLC Configuration (Interfaces) – Dinamikus interfész létrehozása

GUI: **Controller → Interfaces → New**
- Név: `Internal`, VLAN ID: **100**
- Port: (LAG esetén automatikus), IP-cím a VLAN 100-ban (pl. 10.0.100.5/24), gateway
- **DHCP szerver** címe (a WLC relayként továbbítja a kliensek DHCP kérését)

Ugyanígy: `Guest` → VLAN 200.

---

## 7. WLC Configuration (WLANs) – WLAN létrehozása

GUI: **WLANs → Create New → Go**

| Fül | Beállítás |
|---|---|
| **General** | Profile name, **SSID**, **Status: Enabled**, Interface: `Internal` (dynamic interface → VLAN), broadcast SSID |
| **Security → Layer 2** | **WPA2/WPA3**, titkosítás (CCMP/AES), hitelesítés: **PSK** (jelszó) vagy **802.1X** (RADIUS szerver a **AAA Servers** fülön) |
| **Security → Layer 3** | Pl. **Web policy** – captive portal vendégeknek |
| **QoS** | **Platinum** (hang), **Gold** (videó), **Silver** (best effort – alap), **Bronze** (háttér) |
| **Advanced** | Session timeout, **FlexConnect local switching**, coverage hole detection, AAA override, DHCP addr. assignment required… |

> A WLAN alapból **le van tiltva** létrehozáskor – **Enable**-t ne felejtsd el!

---

## 8. Connecting Clients & Further Settings – Kliensek és további beállítások

- **Monitor → Clients:** csatlakozott kliensek (MAC, IP, AP, WLAN, protokoll, RSSI/SNR…).
- **Wireless → Access Points:** a csatlakozott AP-k, módjuk (local/FlexConnect…), rádiók, csatorna és teljesítmény (RRM automatikusan állítja).
- **Security → AAA:** RADIUS/TACACS+ szerverek.
- **Management:** HTTP/HTTPS, SSH/Telnet, SNMP, Syslog beállítások.

```text
(WLC) > show wlan summary
(WLC) > show ap summary
(WLC) > show client summary
(WLC) > show interface summary
```

---

## 9. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Milyen EtherChannel módot kell használni a switch oldalán, ha a WLC portjait LAG-ba fogod?

<details><summary>Megoldás</summary>

**Statikus** – `channel-group X mode on` (a WLC nem támogat LACP-t/PAgP-t).

</details>

### Quiz 2

Milyen switchport kell egy **local** módú lightweight AP-nak?

<details><summary>Megoldás</summary>

**Access** port (a menedzsment VLAN-ban) – a kliensforgalom CAPWAP-ban megy a WLC-hez.

</details>

### Quiz 3

Melyik WLC interfész köti össze a WLAN-t egy VLAN-nal?

<details><summary>Megoldás</summary>

A **dynamic interface**.

</details>

### Quiz 4

Melyik WLC port használható out-of-band menedzsmentre, és milyen módú?

<details><summary>Megoldás</summary>

A **service port** – csak **access** (nem támogat VLAN taggelést).

</details>

### Quiz 5

Melyik QoS szintet állítod be egy hang (voice) WLAN-ra?

<details><summary>Megoldás</summary>

**Platinum.**

</details>

---

## 10. Network Engineer szempont – WLC üzemeltetés

- A modern Cisco WLC-k (**Catalyst 9800**, IOS-XE) GUI-ja és fogalmai kicsit eltérnek (policy profile, WLAN profile, policy tag), de a CCNA-anyag (AireOS-szerű) fogalmai ugyanazok.
- Mindig készíts **HA**-t (SSO) a WLC-hez – a kiesése az összes local módú AP-t érinti.
- Vendég WLAN: külön VLAN, **csak internet** ACL, rate limit, captive portal; belső: **802.1X**.

---

## 11. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Switch ↔ WLC | Trunk, LAG = **statikus EtherChannel (mode on)** |
| Switch ↔ AP | **Local** mód: access port (mgmt VLAN); **FlexConnect**: trunk |
| WLC portok | Service (OOB, access), distribution system (trunk, LAG), console, redundancy |
| WLC interfészek | Management (CAPWAP), redundancy mgmt, virtual, service port, **dynamic** (WLAN ↔ VLAN) |
| WLAN | SSID + dynamic interface + security (WPA2/3, PSK/802.1X) + QoS; alapból disabled |
| QoS szintek | Platinum (hang), Gold (videó), Silver (alap), Bronze (háttér) |
| Elérés | GUI: HTTPS; CLI: konzol, SSH |

### Legfontosabb megjegyzendő ismeretek

- A WLC **csak statikus LAG**-ot támogat.
- **Dynamic interface** = WLAN ↔ VLAN.
- **Service port** = out-of-band menedzsment.
- QoS profilok: **Platinum > Gold > Silver > Bronze**.

> **Kapcsolódó későbbi tananyag:** Day 59 – Network Automation · Day 62 – SDN (Catalyst Center) · Day 23 – EtherChannel.

> 🧪 **Gyakorold:** [Day 58 Lab – Wireless LANs (WLC és WLAN beállítása)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik EtherChannel módot támogatja a WLC LAG?
- A) LACP active
- B) PAgP desirable
- C) Static (on)
- D) LACP passive

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik WLC interfész a CAPWAP tunnelek végpontja?
- A) Virtual interface
- B) Management interface
- C) Service port interface
- D) Dynamic interface

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik QoS profil az alapértelmezett egy új WLAN-on?
- A) Platinum
- B) Gold
- C) Silver
- D) Bronze

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Melyik WLC port szolgál out-of-band menedzsmentre?
- A) Distribution system port
- B) Service port
- C) Redundancy port
- D) Console port

<details><summary>Megoldás</summary>

**B)** (a konzol is OOB, de a *hálózati* OOB menedzsment a service port)

</details>

**5.** Milyen switchport kell egy FlexConnect módú AP-nak, ha helyben switcheli több WLAN forgalmát?
- A) Access
- B) Trunk
- C) Routed
- D) Voice

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

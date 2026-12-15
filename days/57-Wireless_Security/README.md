# Day 57 – Wireless Security (Vezeték nélküli biztonság)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 57 |
| **Témakör** | Security Fundamentals – Wi-Fi hitelesítés, titkosítás, integritás, WPA |
| **Forrás** | [Day 57 – Wireless Security](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A vezeték nélküli biztonság három pillérének (hitelesítés, titkosítás, integritás) megértése, a hitelesítési módszerek (Open, WEP, 802.1X/EAP: LEAP, EAP-FAST, PEAP, EAP-TLS), a titkosítási/integritási protokollok (TKIP, CCMP, GCMP), valamint a WPA, WPA2 és WPA3 (Personal/Enterprise) ismerete. |

> **Videó fejezetei:** Introduction · Things we'll cover · Wireless Network Security intro · Authentication · Encryption · Integrity · Authentication methods · Open / WEP · EAP, 802.1x overview · LEAP · EAP-FAST · PEAP · EAP-TLS · Encryption/Integrity methods · TKIP · CCMP · GCMP · Wi-Fi Protected Access (WPA) · Things we covered · Quiz 1–5

---

## Tartalom

1. [Wireless Security Intro – Hitelesítés, titkosítás, integritás](#1-wireless-security-intro--hitelesítés-titkosítás-integritás)
2. [Open & WEP Authentication – Nyílt és WEP hitelesítés](#2-open--wep-authentication--nyílt-és-wep-hitelesítés)
3. [EAP & 802.1X – Enterprise hitelesítés](#3-eap--8021x--enterprise-hitelesítés)
4. [EAP Methods – LEAP, EAP-FAST, PEAP, EAP-TLS](#4-eap-methods--leap-eap-fast-peap-eap-tls)
5. [Encryption/Integrity – TKIP, CCMP, GCMP](#5-encryptionintegrity--tkip-ccmp-gcmp)
6. [Wi-Fi Protected Access – WPA, WPA2, WPA3](#6-wi-fi-protected-access--wpa-wpa2-wpa3)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – Biztonságos Wi-Fi](#8-network-engineer-szempont--biztonságos-wi-fi)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Wireless Security Intro – Hitelesítés, titkosítás, integritás

A vezeték nélküli jelet a hatótávon belül **bárki** veheti → a biztonság kritikus.

| Pillér | Cél |
|---|---|
| **Authentication** (hitelesítés) | Csak jogosult **kliensek** csatlakozhassanak; a kliens is ellenőrizhesse, hogy a **valódi** AP-hez csatlakozik (nem rogue AP-hez) |
| **Encryption** (titkosítás) | A forgalmat lehallgatva se lehessen olvasni. Az AP-nek van egy **group key**-e (broadcast/multicast) és minden kliens saját kulcsot kap. |
| **Integrity** (integritás) | A frame-et ne módosíthassák útközben – **MIC** (Message Integrity Check): a küldő kiszámolja és hozzáadja, a fogadó ellenőrzi. |

---

## 2. Open & WEP Authentication – Nyílt és WEP hitelesítés

| Módszer | Működés | Biztonság |
|---|---|---|
| **Open authentication** | A kliens kér, az AP elfogad – **nincs** valódi hitelesítés. Gyakran egy **web portál** (captive portal) követi (kávézó, hotel). | ❌ |
| **WEP** (Wired Equivalent Privacy) | Hitelesítés **és** titkosítás; **RC4** algoritmus, **közös kulcs** (shared key, 40 vagy 104 bit + 24 bites IV). Shared-key hitelesítés: az AP challenge-et küld, a kliens a kulccsal titkosítva válaszol. | ❌ **Feltörhető** – ma nem használható |

---

## 3. EAP & 802.1X – Enterprise hitelesítés

- **EAP** (Extensible Authentication Protocol): hitelesítési **keretrendszer** – sok konkrét módszert (EAP method) definiál.
- **802.1X:** **port-alapú hálózati hozzáférés-vezérlés** – amíg a kliens nem hitelesített, csak az EAP forgalom mehet.

| 802.1X szerep | Ki | Feladat |
|---|---|---|
| **Supplicant** | A **kliens** eszköz | Hitelesítést kér |
| **Authenticator** | Az **AP** vagy a **WLC** (vezetékes: switch) | Közvetít a supplicant és a szerver között |
| **Authentication Server (AS)** | **RADIUS** szerver (pl. Cisco ISE) | Hitelesíti a klienst |

```mermaid
sequenceDiagram
    participant S as Supplicant (kliens)
    participant A as Authenticator (AP/WLC)
    participant AS as Authentication Server (RADIUS)
    S->>A: EAP (802.1X / EAPoL)
    A->>AS: RADIUS (EAP benne)
    AS->>A: Access-Accept / Reject
    A->>S: Hozzáférés engedélyezve / tiltva
```

---

## 4. EAP Methods – LEAP, EAP-FAST, PEAP, EAP-TLS

| Módszer | Működés | Tanúsítvány |
|---|---|---|
| **LEAP** (Lightweight EAP) | Cisco, a WEP gyengeségeire. Felhasználónév/jelszó + **kölcsönös** challenge. Dinamikus WEP kulcsok. ❌ **Sebezhető**, ne használd. | Nincs |
| **EAP-FAST** (Flexible Authentication via Secure Tunneling) | Cisco. A szerver egy **PAC**-ot (Protected Access Credential) ad a kliensnek, ezzel **TLS tunnel** épül, benne hitelesítés (pl. jelszó). | Nem kötelező |
| **PEAP** (Protected EAP) | A **szerver tanúsítványával** TLS tunnel épül (a kliens hitelesíti a szervert), a tunnelben a kliens pl. **MS-CHAPv2** (felhasználónév/jelszó) módszerrel hitelesít. | Csak **szerver** oldalon |
| **EAP-TLS** | **Kölcsönös** tanúsítvány alapú hitelesítés: a **szervernek és minden kliensnek** is tanúsítvány kell. A **legbiztonságosabb**, de a tanúsítványkezelés nehezebb (PKI). | **Szerver + kliens** |

---

## 5. Encryption/Integrity – TKIP, CCMP, GCMP

| Protokoll | Titkosítás | Integritás (MIC) | Használja |
|---|---|---|---|
| **TKIP** (Temporal Key Integrity Protocol) | RC4 (a WEP-re épít, régi hardverre készült), **kulcs keverés**, minden frame-hez más kulcs, sorszám a replay ellen | **MIC (Michael)** + időbélyeg | **WPA** |
| **CCMP** (Counter/CBC-MAC Protocol) | **AES Counter mode** | **CBC-MAC** | **WPA2** |
| **GCMP** (Galois/Counter Mode Protocol) | **AES Counter mode** | **GMAC** | **WPA3** – biztonságosabb **és** hatékonyabb |

---

## 6. Wi-Fi Protected Access – WPA, WPA2, WPA3

A **Wi-Fi Alliance** tanúsítványai:

| | **WPA** | **WPA2** | **WPA3** |
|---|---|---|---|
| Megjelenés | 2003 (átmeneti, WEP helyett) | 2004 (802.11i) | 2018 |
| Titkosítás/integritás | **TKIP** | **CCMP** (AES) | **GCMP** (AES) |
| Personal hitelesítés | PSK | PSK | **SAE** |
| Enterprise hitelesítés | 802.1X | 802.1X | 802.1X |

**Személyes vs vállalati mód:**
- **Personal mód:** **PSK** (Pre-Shared Key) – közös jelszó; a jelszóból a **4-way handshake** során kliensenként egyedi kulcsok keletkeznek. A jelszó **nem** megy át a levegőn, de a handshake elfogásával **offline szótártámadás** lehetséges (WPA/WPA2).
- **Enterprise mód:** **802.1X** + RADIUS szerver + EAP módszer – felhasználónként/eszközönként egyedi hitelesítés.

**WPA3 újdonságai:**
- **SAE** (Simultaneous Authentication of Equals) – a PSK helyett; véd a szótártámadás ellen, **forward secrecy** (a régi forgalom egy későbbi kulcsvisszafejtéssel sem fejthető vissza).
- **PMF** (Protected Management Frames) – kötelező, véd pl. a hamis **deauthentication** ellen.
- WPA3-Enterprise 192 bites módban még erősebb kriptográfia.

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mik a 802.1X három szerepe, és ki tölti be őket egy céges Wi-Fi hálózatban?

<details><summary>Megoldás</summary>

**Supplicant** – kliens; **Authenticator** – AP/WLC; **Authentication server** – RADIUS (pl. ISE).

</details>

### Quiz 2

Melyik EAP módszerhez kell a szervernek **és** a kliensnek is tanúsítvány?

<details><summary>Megoldás</summary>

**EAP-TLS.**

</details>

### Quiz 3

Melyik titkosítási protokollt használja a WPA2 és melyiket a WPA3?

<details><summary>Megoldás</summary>

WPA2: **CCMP** (AES); WPA3: **GCMP** (AES).

</details>

### Quiz 4

Mi váltja a PSK-t WPA3-Personal módban, és mi az előnye?

<details><summary>Megoldás</summary>

**SAE** – véd az offline szótártámadás ellen, és **forward secrecy**-t biztosít.

</details>

### Quiz 5

Melyik EAP módszer használ PAC-ot?

<details><summary>Megoldás</summary>

**EAP-FAST.**

</details>

---

## 8. Network Engineer szempont – Biztonságos Wi-Fi

- Céges hálózat: **WPA2/WPA3-Enterprise** (802.1X + ISE), lehetőleg **EAP-TLS**-sel (tanúsítvány az eszközökön, MDM-mel kiosztva).
- Vendég hálózat: külön SSID és VLAN, captive portal, csak internet-hozzáférés (ACL).
- **WEP, WPA (TKIP)** soha – sok új kliens már csatlakozni sem tud ilyen hálózathoz.
- A WPA3 „transition mode” (WPA2+WPA3 vegyesen) a régi kliensek miatt még gyakori.

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| 3 pillér | Authentication, encryption, integrity (MIC) |
| Open / WEP | Nincs hitelesítés / RC4, feltörhető |
| 802.1X | Supplicant (kliens), authenticator (AP/WLC), AS (RADIUS) |
| LEAP | Cisco, sebezhető |
| EAP-FAST | Cisco, PAC, TLS tunnel |
| PEAP | Szervertanúsítvány, TLS tunnel, benne MS-CHAPv2 |
| EAP-TLS | Kliens + szerver tanúsítvány – legbiztonságosabb |
| TKIP / CCMP / GCMP | WPA / WPA2 / WPA3 (RC4+MIC / AES+CBC-MAC / AES+GMAC) |
| Personal / Enterprise | PSK (WPA3: **SAE**) / 802.1X |
| WPA3 | SAE, forward secrecy, kötelező PMF |

### Legfontosabb megjegyzendő ismeretek

- **WPA → TKIP, WPA2 → CCMP, WPA3 → GCMP**.
- **EAP-TLS** = mindkét oldalon tanúsítvány.
- **802.1X szerepek**.
- WPA3-Personal: **SAE**.

> **Kapcsolódó későbbi tananyag:** Day 58 – Wireless Configuration · Day 48 – Security Fundamentals (AAA, RADIUS) · Day 59–63 – Automatizálás.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik titkosítási protokollt használja a WPA2?
- A) TKIP
- B) CCMP
- C) GCMP
- D) RC4

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik a 802.1X **authenticator** egy lightweight AP-s Wi-Fi hálózatban?
- A) A kliens
- B) A WLC
- C) A RADIUS szerver
- D) A DHCP szerver

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik EAP módszerben építünk TLS tunnelt csak a szerver tanúsítványával, majd a kliens jelszóval hitelesít?
- A) EAP-TLS
- B) LEAP
- C) PEAP
- D) Open

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Melyik hitelesítési módszert használja a WPA3-Personal?
- A) PSK
- B) SAE
- C) EAP-TLS
- D) WEP

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mire szolgál a MIC?
- A) Titkosításra
- B) Hitelesítésre
- C) Az integritás ellenőrzésére
- D) A csatorna kiválasztására

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 48 – Security Fundamentals (Biztonsági alapok)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 48 |
| **Témakör** | Security Fundamentals – Fogalmak, támadások, védekezés |
| **Forrás** | [Day 48 – Security Fundamentals](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A CIA triád és a kulcsfogalmak (vulnerability, exploit, threat, mitigation) ismerete, a gyakori támadástípusok (DoS/DDoS, spoofing, reflection/amplification, MITM, reconnaissance, malware, social engineering, jelszótámadások) felismerése, valamint a védekezési eszközök: MFA, digitális tanúsítványok, AAA és a biztonsági program elemei. |

> **Videó fejezetei:** Introduction · Things we'll cover · Why security? (CIA Triad) · Security concepts · Common attacks · Denial-of-Service attacks · Spoofing attacks · Reflection/Amplification attacks · Man-in-the-middle attacks · Reconnaissance attacks · Malware · Social Engineering attacks · Password attacks · Common attacks review · Multi-factor authentication · Digital certificates · AAA · Security program elements · Things we covered · Quiz 1–5

---

## Tartalom

1. [Why Security? – A CIA triád](#1-why-security--a-cia-triád)
2. [Security Concepts – Alapfogalmak](#2-security-concepts--alapfogalmak)
3. [DoS & DDoS Attacks – Szolgáltatásmegtagadás](#3-dos--ddos-attacks--szolgáltatásmegtagadás)
4. [Spoofing & Reflection/Amplification – Hamisítás és erősítés](#4-spoofing--reflectionamplification--hamisítás-és-erősítés)
5. [Man-in-the-Middle & Reconnaissance – Közbeékelődés és felderítés](#5-man-in-the-middle--reconnaissance--közbeékelődés-és-felderítés)
6. [Malware – Kártevők](#6-malware--kártevők)
7. [Social Engineering – Megtévesztés](#7-social-engineering--megtévesztés)
8. [Password Attacks & MFA – Jelszótámadások és többfaktoros hitelesítés](#8-password-attacks--mfa--jelszótámadások-és-többfaktoros-hitelesítés)
9. [Digital Certificates – Digitális tanúsítványok](#9-digital-certificates--digitális-tanúsítványok)
10. [AAA – Authentication, Authorization, Accounting](#10-aaa--authentication-authorization-accounting)
11. [Security Program Elements – A biztonsági program elemei](#11-security-program-elements--a-biztonsági-program-elemei)
12. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#12-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
13. [Network Engineer szempont – Biztonság a mindennapokban](#13-network-engineer-szempont--biztonság-a-mindennapokban)
14. [Összefoglalás – CCNA vizsgafókusz](#14-összefoglalás--ccna-vizsgafókusz)
15. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Why Security? – A CIA triád

A biztonság célja a **CIA triád** három elvének védelme:

| Elv | Jelentés | Példa támadás |
|---|---|---|
| **Confidentiality** (bizalmasság) | Csak az arra jogosultak férjenek hozzá az adatokhoz | Lehallgatás, adatlopás |
| **Integrity** (sértetlenség) | Az adatot ne lehessen illetéktelenül módosítani | Adatok megváltoztatása átvitel közben |
| **Availability** (rendelkezésre állás) | A rendszer/adat legyen elérhető a jogosultaknak | DoS támadás |

---

## 2. Security Concepts – Alapfogalmak

| Fogalom | Jelentés |
|---|---|
| **Vulnerability** (sérülékenység) | Egy rendszer gyengesége, ami kihasználható |
| **Exploit** | Eszköz/módszer, ami a sérülékenységet kihasználja |
| **Threat** (fenyegetés) | Annak lehetősége, hogy valaki (threat actor) kihasználja a sérülékenységet |
| **Mitigation technique** (enyhítés) | Védekezési módszer a fenyegetés ellen |

> Egyetlen védelem sem tökéletes → **réteges** (defense in depth) védekezés kell.

---

## 3. DoS & DDoS Attacks – Szolgáltatásmegtagadás

A **DoS** (Denial of Service) a rendszer **rendelkezésre állását** támadja.

- **TCP SYN flood:** a támadó rengeteg **SYN**-t küld (gyakran hamis forráscímmel), de nem fejezi be a handshake-et → a szerver félig nyitott kapcsolatokkal telik meg, valódi kliensek nem tudnak csatlakozni.
- **DDoS** (Distributed DoS): sok gépről egyszerre – tipikusan egy **botnet** (fertőzött gépek hálózata) indítja.

```mermaid
sequenceDiagram
    participant A as Támadó
    participant S as Szerver
    A->>S: SYN (hamis forrás 1)
    S-->>A: SYN-ACK (soha nem jön ACK)
    A->>S: SYN (hamis forrás 2)
    A->>S: SYN (hamis forrás 3 … ezrek)
    Note over S: A kapcsolattábla megtelik → valódi kliens nem fér hozzá
```

---

## 4. Spoofing & Reflection/Amplification – Hamisítás és erősítés

**Spoofing:** hamis forráscím (IP vagy MAC) használata.
- **DHCP exhaustion (starvation):** hamis MAC-címekkel rengeteg DHCP Discover → a DHCP pool kifogy (Day 50).

**Reflection:** a támadó az **áldozat** címével (spoofolt forrás) küld kéréseket egy **reflektor** szervernek, amely az áldozatnak válaszol.

**Amplification:** reflection, ahol a válasz **sokkal nagyobb**, mint a kérés (pl. DNS, NTP) → kis támadói sávszélességből hatalmas forgalom.

```mermaid
flowchart LR
    A["Támadó<br/>(forrás = áldozat IP)"] -- "kis kérés" --> R["Reflektor<br/>(pl. DNS szerver)"]
    R -- "nagy válasz" --> V["Áldozat"]
```

---

## 5. Man-in-the-Middle & Reconnaissance – Közbeékelődés és felderítés

**MITM (Man-in-the-Middle):** a támadó a két fél **közé** ékelődik, lehallgatja vagy módosítja a forgalmat.
- **ARP spoofing (ARP poisoning):** a támadó hamis ARP válasszal a saját MAC-címét köti az átjáró IP-jéhez → a forgalom rajta megy át (védekezés: **DAI**, Day 51).

**Reconnaissance (felderítés):** maga nem támadás, hanem **információgyűjtés** a későbbi támadáshoz – pl. `nslookup`, whois, nyilvános adatok, portszkennelés.

---

## 6. Malware – Kártevők

| Típus | Jellemző |
|---|---|
| **Vírus** | Más programot/fájlt **fertőz meg**, a felhasználó terjeszti (fájlmegosztás, letöltés) |
| **Worm** (féreg) | **Önállóan** terjed a hálózaton, nem kell hozzá felhasználói beavatkozás |
| **Trojan** (trójai) | **Hasznos** programnak álcázza magát |

A kártevő **payload**-ja lehet: adatlopás, titkosítás (**ransomware**), backdoor, botnet tagság…

---

## 7. Social Engineering – Megtévesztés

Az **ember** a leggyengébb láncszem – a támadó őt veszi rá, hogy kiadja az adatokat vagy hozzáférést adjon.

| Típus | Leírás |
|---|---|
| **Phishing** | Hamis e-mail/weboldal, ami valódinak tűnik |
| **Spear phishing** | Célzott phishing egy szervezet/személy ellen |
| **Whaling** | Felsővezetők elleni phishing |
| **Vishing** | Telefonos (voice) phishing |
| **Smishing** | SMS-es phishing |
| **Watering hole** | Egy, a célcsoport által gyakran látogatott oldal fertőzése |
| **Tailgating** | Belépés a jogosult személy után (pl. ajtón) |

---

## 8. Password Attacks & MFA – Jelszótámadások és többfaktoros hitelesítés

| Támadás | Működés |
|---|---|
| **Guessing** | Kitalálás (gyakori jelszavak, személyes adatok) |
| **Dictionary attack** | Szótárlista szavainak kipróbálása |
| **Brute force** | Minden lehetséges kombináció kipróbálása |

**Erős jelszó:** hosszú (legalább 8, inkább 12+ karakter), kis- és nagybetű, szám, speciális karakter; rendszeres csere, nem újrahasznosítva.

**MFA (Multi-Factor Authentication):** legalább két **különböző típusú** tényező:

| Tényező | Példa |
|---|---|
| **Something you know** – amit tudsz | Jelszó, PIN |
| **Something you have** – ami nálad van | Telefon (OTP, push), hardver kulcs, kártya |
| **Something you are** – ami vagy | Ujjlenyomat, arc (biometria) |

> Jelszó + PIN = **nem** MFA (mindkettő „tudás”).

---

## 9. Digital Certificates – Digitális tanúsítványok

- Egy weboldal/szerver **személyazonosságát** igazolja.
- A szervezet **CSR**-t (Certificate Signing Request) küld egy **CA**-nak (Certificate Authority), amely ellenőrzi és **aláírja** a tanúsítványt.
- A böngésző a megbízható CA-k listája alapján ellenőrzi a tanúsítványt (HTTPS).

---

## 10. AAA – Authentication, Authorization, Accounting

| Elem | Kérdés | Példa |
|---|---|---|
| **Authentication** (hitelesítés) | **Ki vagy?** | Felhasználónév + jelszó |
| **Authorization** (jogosultság) | **Mit tehetsz?** | Csak `show` parancsok |
| **Accounting** (naplózás) | **Mit csináltál?** | Belépés ideje, kiadott parancsok |

AAA szerver protokollok:

| | **RADIUS** | **TACACS+** |
|---|---|---|
| Szabvány | Nyílt szabvány | Cisco-fejlesztés |
| Port | **UDP 1812** (auth), **1813** (accounting) | **TCP 49** |
| Titkosítás | Csak a jelszó | A **teljes** üzenet |
| AAA | Authentication + authorization **együtt** | **Külön** kezeli a hármat |
| Tipikus használat | Hálózati hozzáférés (802.1X, VPN, Wi-Fi) | **Eszközadminisztráció** (parancsszintű jogosultság) |

> Cisco megoldás: **ISE** (Identity Services Engine) – AAA szerver.

---

## 11. Security Program Elements – A biztonsági program elemei

| Elem | Leírás |
|---|---|
| **User awareness** (tudatosság) | Felhasználók tájékoztatása a fenyegetésekről (pl. teszt phishing e-mailek) |
| **User training** (képzés) | Formális képzés a biztonsági szabályokról |
| **Physical access control** | Fizikai hozzáférés védelme (beléptető kártya, zárak, kamerák) |

---

## 12. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Egy támadó hamis forráscímmel DNS lekérdezéseket küld, és a nagy válaszok az áldozatot terhelik. Melyik támadástípus?

<details><summary>Megoldás</summary>

**Reflection/amplification** támadás (spoofinggal).

</details>

### Quiz 2

Melyik kártevő terjed felhasználói beavatkozás nélkül a hálózaton?

<details><summary>Megoldás</summary>

**Worm** (féreg).

</details>

### Quiz 3

Melyik MFA: (a) jelszó + biztonsági kérdés, (b) jelszó + SMS kód, (c) ujjlenyomat + PIN?

<details><summary>Megoldás</summary>

**(b) és (c)** – két különböző típusú tényező. Az (a) mindkettő „tudás”.

</details>

### Quiz 4

Melyik AAA elem rögzíti, milyen parancsokat adott ki egy admin?

<details><summary>Megoldás</summary>

**Accounting.**

</details>

### Quiz 5

Melyik AAA protokoll titkosítja a teljes üzenetet, és melyik porton fut?

<details><summary>Megoldás</summary>

**TACACS+**, **TCP 49**.

</details>

---

## 13. Network Engineer szempont – Biztonság a mindennapokban

- A hálózati eszközök menedzsment-hozzáférése: SSH, AAA (TACACS+), ACL-lel korlátozva, MFA-val.
- Szoftverfrissítés: a Cisco **PSIRT** bejelentéseit érdemes követni – az ismert sérülékenységekre van javítás.
- A legtöbb sikeres betörés **phishinggel** indul – a technikai védelem mellett a felhasználói képzés legalább olyan fontos.
- A switchek L2 biztonsági funkciói (Day 49–51): **Port Security**, **DHCP Snooping**, **DAI**.

---

## 14. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| CIA | Confidentiality, Integrity, Availability |
| Fogalmak | Vulnerability, exploit, threat, mitigation |
| DoS/DDoS | Elérhetőség ellen; SYN flood; botnet |
| Spoofing | Hamis IP/MAC; DHCP exhaustion |
| Reflection/amplification | Hamis forrás → reflektor → nagyobb válasz az áldozatnak |
| MITM | ARP spoofing |
| Malware | Vírus (fertőz, felhasználó terjeszti), worm (önállóan), trojan (álcázott) |
| Social engineering | Phishing, spear phishing, whaling, vishing, smishing, watering hole, tailgating |
| Jelszó | Guessing, dictionary, brute force; MFA: know / have / are |
| AAA | Authentication, Authorization, Accounting; RADIUS (UDP 1812/1813), TACACS+ (TCP 49) |
| Program | User awareness, training, physical access control |

### Legfontosabb megjegyzendő ismeretek

- **CIA triád** és mely támadás melyik elvet sérti.
- **MFA** = különböző típusú tényezők.
- **RADIUS vs TACACS+** különbségek.

> **Kapcsolódó későbbi tananyag:** Day 49 – Port Security · Day 50 – DHCP Snooping · Day 51 – DAI · Day 57 – Wireless Security.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik CIA elvet sérti egy DDoS támadás?
- A) Confidentiality
- B) Integrity
- C) Availability
- D) Authentication

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik a felsővezetőket célzó phishing neve?
- A) Vishing
- B) Whaling
- C) Smishing
- D) Watering hole

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik támadás próbálja ki az összes lehetséges karakterkombinációt?
- A) Dictionary attack
- B) Brute force
- C) Guessing
- D) Phishing

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik AAA elem határozza meg, hogy a felhasználó milyen parancsokat adhat ki?
- A) Authentication
- B) Authorization
- C) Accounting
- D) Auditing

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik állítás igaz a RADIUS-ra?
- A) Cisco-saját, TCP 49
- B) Nyílt szabvány, UDP 1812/1813, csak a jelszót titkosítja
- C) A teljes üzenetet titkosítja
- D) Külön kezeli az authenticationt és az authorizationt

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

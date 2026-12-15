# Day 30 – TCP & UDP (TCP és UDP)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 30 |
| **Témakör** | Network Fundamentals – TCP vs UDP, Layer 4 |
| **Forrás** | [Day 30 – TCP & UDP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a Layer 4 feladatait, a portszámok és a session multiplexing szerepét, a TCP működését (fejléc, 3-way handshake, 4-way lezárás, sequencing/acknowledgment, flow control), az UDP jellemzőit, a TCP és UDP összehasonlítását, valamint a legfontosabb portszámokat. |

> **Videó fejezetei:** Introduction · Things we'll cover · Basics of Layer 4 · Port Numbers, Session Multiplexing · TCP Overview · TCP Header · Establishing TCP Connections: 3-way Handshake · Terminating TCP Connections: 4-way Handshake · TCP Sequencing/Acknowledgment · Flow Control · UDP · TCP/UDP Comparison · Important Port Numbers · Things we covered · Quiz 1–5

---

## Tartalom

1. [Basics of Layer 4 – A szállítási réteg alapjai](#1-basics-of-layer-4--a-szállítási-réteg-alapjai)
2. [Port Numbers, Session Multiplexing – Portszámok](#2-port-numbers-session-multiplexing--portszámok)
3. [TCP Overview & Header – A TCP és a fejléce](#3-tcp-overview--header--a-tcp-és-a-fejléce)
4. [3-way Handshake – Kapcsolat felépítése](#4-3-way-handshake--kapcsolat-felépítése)
5. [4-way Handshake – Kapcsolat lezárása](#5-4-way-handshake--kapcsolat-lezárása)
6. [TCP Sequencing/Acknowledgment – Sorszámozás és nyugtázás](#6-tcp-sequencingacknowledgment--sorszámozás-és-nyugtázás)
7. [Flow Control – Folyamatvezérlés](#7-flow-control--folyamatvezérlés)
8. [UDP – User Datagram Protocol](#8-udp--user-datagram-protocol)
9. [TCP/UDP Comparison – Összehasonlítás](#9-tcpudp-comparison--összehasonlítás)
10. [Important Port Numbers – Fontos portszámok](#10-important-port-numbers--fontos-portszámok)
11. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#11-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
12. [Network Engineer szempont – L4 a hibakeresésben](#12-network-engineer-szempont--l4-a-hibakeresésben)
13. [Összefoglalás – CCNA vizsgafókusz](#13-összefoglalás--ccna-vizsgafókusz)
14. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Basics of Layer 4 – A szállítási réteg alapjai

A **Transport** réteg (L4) a hosztokon futó **alkalmazások** közötti kommunikációt biztosítja (az L3 a **hosztok** közötti kézbesítést).

| Feladat | Részlet |
|---|---|
| Átlátszó adatátvitel | Az alkalmazásoknak nem kell foglalkozniuk a hálózattal |
| **Hibajavítás** (error recovery) | Elveszett szegmensek újraküldése (TCP) |
| **Adatszegmentálás** | Az adat szegmensekre bontása |
| **Folyamatvezérlés** (flow control) | A küldés sebességének szabályozása (TCP) |
| **Alkalmazásazonosítás** | **Portszámokkal** |

---

## 2. Port Numbers, Session Multiplexing – Portszámok

A **portszám** (16 bit, 0–65535) azonosítja a **küldő és a fogadó alkalmazást**.

| Tartomány | Név | Használat |
|---|---|---|
| **0 – 1023** | **Well-known** | Ismert szerverszolgáltatások (HTTP 80, SSH 22…), IANA jelöli ki |
| **1024 – 49151** | **Registered** | Regisztrált alkalmazások |
| **49152 – 65535** | **Ephemeral / dynamic / private** | A **kliens** véletlenszerűen választja **forrásportként** |

### Session multiplexing

Egy hoszt **egyszerre több** kapcsolatot is fenntarthat (pl. több böngészőfül). Egy **session** egyedileg azonosítható ezzel az ötössel:

```text
  Forrás IP · Forrás port · Cél IP · Cél port · Protokoll (TCP/UDP)

  PC 192.168.1.10:50000  →  szerver 203.0.113.5:443  (TCP)   ← 1. fül
  PC 192.168.1.10:50001  →  szerver 203.0.113.5:443  (TCP)   ← 2. fül
  PC 192.168.1.10:50002  →  DNS 8.8.8.8:53           (UDP)
```

> A szerver válaszában a portok **megfordulnak**: forrás 443, cél 50000.

---

## 3. TCP Overview & Header – A TCP és a fejléce

| TCP jellemző | Részlet |
|---|---|
| **Connection-oriented** | Adatküldés előtt kapcsolatot épít (3-way handshake) |
| **Megbízható** | Minden szegmenst **nyugtáz** (ACK); az elveszetteket újraküldi |
| **Sorrend** | **Sorszámokkal** biztosítja a helyes sorrendet |
| **Flow control** | A **window** méretével szabályozza a küldést |

```text
  TCP fejléc (min. 20 bájt)
  +-------------------------------+-------------------------------+
  |      Source Port (16)         |    Destination Port (16)      |
  +-------------------------------+-------------------------------+
  |                    Sequence Number (32)                       |
  +---------------------------------------------------------------+
  |                 Acknowledgment Number (32)                    |
  +-------+-------+---------------+-------------------------------+
  | Offset| Rsvd  | Flags (ACK,   |        Window Size (16)       |
  |  (4)  |       | SYN, FIN...)  |                               |
  +-------+-------+---------------+-------------------------------+
  |        Checksum (16)          |     Urgent Pointer (16)       |
  +-------------------------------+-------------------------------+
  |                    Options (opcionális)                       |
  +---------------------------------------------------------------+
```

| Mező | Szerep |
|---|---|
| Source / Destination Port | Alkalmazás azonosítása |
| **Sequence Number** | A szegmens sorszáma – sorrendezés |
| **Acknowledgment Number** | A **következő várt** sorszám |
| **Flags** | **SYN** (kapcsolat kezdése), **ACK** (nyugta), **FIN** (lezárás), RST (kapcsolat megszakítása) stb. |
| **Window Size** | Flow control |
| Checksum | Hibaellenőrzés |

---

## 4. 3-way Handshake – Kapcsolat felépítése

```mermaid
sequenceDiagram
    participant C as Kliens
    participant S as Szerver
    C->>S: SYN
    S->>C: SYN, ACK
    C->>S: ACK
    Note over C,S: A kapcsolat létrejött, jöhet az adat
```

---

## 5. 4-way Handshake – Kapcsolat lezárása

```mermaid
sequenceDiagram
    participant C as Kliens
    participant S as Szerver
    C->>S: FIN
    S->>C: ACK
    S->>C: FIN
    C->>S: ACK
    Note over C,S: A kapcsolat lezárult
```

> A lezárást bármelyik fél kezdeményezheti.

---

## 6. TCP Sequencing/Acknowledgment – Sorszámozás és nyugtázás

- Az első sorszám (ISN) **véletlenszerű**.
- A TCP **forward acknowledgment**-et használ: az ACK szám a **következő várt** sorszámot jelzi.
- Ha egy szegmensre nem jön nyugta, a küldő **újraküldi** (retransmission).

```text
  Kliens                                     Szerver
  SYN       Seq=10                    ──►
            ◄──  SYN,ACK  Seq=50  Ack=11
  ACK       Seq=11  Ack=51            ──►
  Adat      Seq=11  (1 szegmens)      ──►
            ◄──  ACK  Ack=12           (a következő várt: 12)
```

> Egyszerűsítés: valójában a sorszám a **bájtokat** számolja – egy 1000 bájtos szegmens után az ACK = Seq + 1000.

---

## 7. Flow Control – Folyamatvezérlés

- Minden szegmens nyugtázása lassú lenne → a TCP **ablakkal** (window) dolgozik: a fogadó a **Window Size** mezőben közli, mennyi adatot küldhet a küldő **nyugta nélkül**.
- **Sliding window** (csúszó ablak): az ablak mérete dinamikusan változik – ha nincs hiba, nő, torlódáskor csökken.

```text
  Window = 3:   Seq 1, 2, 3 ──►    ◄── ACK 4    Seq 4, 5, 6 ──► ...
```

---

## 8. UDP – User Datagram Protocol

| UDP jellemző | Részlet |
|---|---|
| **Connectionless** | Nincs kapcsolatfelépítés, azonnal küld |
| **Nem megbízható** | Nincs nyugtázás és újraküldés |
| **Nincs sorrend** | Nincs sorszámozás |
| **Nincs flow control** | |
| Előny | **Kis overhead**, alacsony késleltetés |

```text
  UDP fejléc (8 bájt)
  +-------------------------------+-------------------------------+
  |      Source Port (16)         |    Destination Port (16)      |
  +-------------------------------+-------------------------------+
  |         Length (16)           |        Checksum (16)          |
  +-------------------------------+-------------------------------+
```

> Az UDP **nem** „rosszabb” a TCP-nél: valós idejű alkalmazásoknál (hang, videó) jobb egy elveszett csomag, mint egy késve újraküldött. Ha kell megbízhatóság, azt az alkalmazás is megoldhatja.

---

## 9. TCP/UDP Comparison – Összehasonlítás

| | **TCP** | **UDP** |
|---|---|---|
| Kapcsolat | Connection-oriented | Connectionless |
| Megbízhatóság | ✅ ACK + újraküldés | ❌ |
| Sorrend | ✅ Sorszámok | ❌ |
| Flow control | ✅ Window | ❌ |
| Fejléc | **20–60 bájt** | **8 bájt** |
| Sebesség / overhead | Lassabb, nagyobb | Gyorsabb, kisebb |
| Tipikus használat | Web, e-mail, fájlátvitel, SSH | Hang (VoIP), videó, DNS-lekérdezés, DHCP, TFTP, SNMP, Syslog |

---

## 10. Important Port Numbers – Fontos portszámok

| Protokoll | Port | TCP / UDP |
|---|---|---|
| FTP data | **20** | TCP |
| FTP control | **21** | TCP |
| SSH | **22** | TCP |
| Telnet | **23** | TCP |
| SMTP | **25** | TCP |
| DNS | **53** | **UDP és TCP** |
| DHCP | **67** (szerver), **68** (kliens) | UDP |
| TFTP | **69** | UDP |
| HTTP | **80** | TCP |
| POP3 | **110** | TCP |
| NTP | **123** | UDP |
| SNMP | **161** (agent), **162** (trap) | UDP |
| HTTPS | **443** | TCP |
| Syslog | **514** | UDP |

> **CCNA vizsgafókusz:** ezt a táblázatot **fejből** kell tudni!

---

## 11. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Egy PC a 203.0.113.5 webszerverhez csatlakozik HTTPS-en, forrásportja 51515. Mi a forrás- és célport a **szerver válaszában**?

<details><summary>Megoldás</summary>

Forrásport **443**, célport **51515**.

</details>

### Quiz 2

Milyen flag(ek) vannak a 3-way handshake második szegmensében?

<details><summary>Megoldás</summary>

**SYN és ACK.**

</details>

### Quiz 3

A kliens 100-as sorszámmal 1 szegmenst küld (egyszerűsített modell). Mi lesz a szerver ACK száma?

<details><summary>Megoldás</summary>

**101** – a következő várt sorszám (forward acknowledgment).

</details>

### Quiz 4

Mekkora a TCP és az UDP fejléc minimális mérete?

<details><summary>Megoldás</summary>

**TCP: 20 bájt**, **UDP: 8 bájt**.

</details>

### Quiz 5

Melyik protokollok használnak UDP-t: SSH, DNS-lekérdezés, TFTP, HTTP, SNMP, Telnet?

<details><summary>Megoldás</summary>

**DNS-lekérdezés (53), TFTP (69), SNMP (161/162)** – az SSH, HTTP, Telnet TCP.

</details>

---

## 12. Network Engineer szempont – L4 a hibakeresésben

- „Pingel, de nem megy a weboldal” → L3 működik, nézd az **L4-et**: tűzfal/ACL blokkolja a portot? Fut a szolgáltatás?
- Windowson `netstat -an`, Linuxon `ss -tuna` mutatja a nyitott portokat és kapcsolatokat.
- Wiresharkban a TCP handshake (SYN, SYN-ACK, ACK) és az **RST** csomagok sokat elárulnak (RST = a szerver elutasítja).
- Az **ACL-ek** (Day 35) és a **NAT/PAT** (Day 44–45) a portszámokkal dolgoznak – a port táblázat ott is kell.

---

## 13. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| L4 feladatai | Alkalmazás-azonosítás (port), hibajavítás, szegmentálás, flow control |
| Port tartományok | 0–1023 well-known · 1024–49151 registered · 49152–65535 ephemeral |
| Session | Forrás/cél IP + forrás/cél port + protokoll |
| TCP | Connection-oriented, megbízható, sorrend, flow control, 20–60 bájt |
| 3-way handshake | SYN → SYN/ACK → ACK |
| 4-way lezárás | FIN → ACK → FIN → ACK |
| ACK szám | A következő várt sorszám |
| Window | Flow control, sliding window |
| UDP | Connectionless, nem megbízható, 8 bájt |
| Portok | 20/21 FTP · 22 SSH · 23 Telnet · 25 SMTP · 53 DNS · 67/68 DHCP · 69 TFTP · 80 HTTP · 110 POP3 · 123 NTP · 161/162 SNMP · 443 HTTPS · 514 Syslog |

### Legfontosabb megjegyzendő ismeretek

- A **TCP** megbízható, a **UDP** gyors – mindkettőnek megvan a helye.
- **3-way handshake** és **4-way lezárás** lépései.
- A **portszám-táblázatot** fejből kell tudni.

> **Kapcsolódó későbbi tananyag:** Day 31–33 – IPv6 · Day 35 – Extended ACLs (portok szűrése) · Day 37–43 – szolgáltatások (NTP, DNS, DHCP, SNMP, Syslog, SSH, FTP/TFTP) · Day 44–45 – NAT/PAT.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik a 3-way handshake helyes sorrendje?
- A) SYN, ACK, SYN-ACK
- B) SYN, SYN-ACK, ACK
- C) ACK, SYN, FIN
- D) SYN, FIN, ACK

<details><summary>Megoldás</summary>

**B) SYN, SYN-ACK, ACK.**

</details>

**2.** Melyik portot használja a TFTP?
- A) TCP 21
- B) UDP 69
- C) TCP 69
- D) UDP 161

<details><summary>Megoldás</summary>

**B) UDP 69.**

</details>

**3.** Melyik tartományból választ a kliens forrásportot (ephemeral)?
- A) 0–1023
- B) 1024–49151
- C) 49152–65535
- D) 1–255

<details><summary>Megoldás</summary>

**C) 49152–65535.**

</details>

**4.** Melyik állítás igaz az UDP-re?
- A) Kapcsolatot épít az adatküldés előtt
- B) Nyugtázza a kapott szegmenseket
- C) 8 bájtos fejléce van, nincs megbízhatóság és sorrendezés
- D) Window mezővel szabályozza a küldést

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik TCP-mező szolgál a flow controlra?
- A) Sequence Number
- B) Checksum
- C) Window Size
- D) Urgent Pointer

<details><summary>Megoldás</summary>

**C) Window Size.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 38 – DNS (Névfeloldás)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 38 |
| **Témakör** | IP Services – Domain Name System |
| **Forrás** | [Day 38 – DNS](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a DNS célját és működését (lekérdezés, rekordtípusok, cache, hosts fájl), ismerni a Windows ellenőrző parancsait (`ipconfig /all`, `nslookup`), valamint beállítani a DNS-t Cisco IOS-en kliensként és DNS szerverként. |

> **Videó fejezetei:** Introduction · Things we'll cover · Purpose of DNS · 'ipconfig /all' (Windows) · 'nslookup' (Windows) · Wireshark capture (nslookup) · DNS Cache · Host file · DNS in Cisco IOS · DNS configuration · DNS demo 1–2 · DNS configuration (cont.) · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 38 Lab – DNS (névfeloldás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Purpose of DNS – Mire való a DNS?](#1-purpose-of-dns--mire-való-a-dns)
2. [ipconfig /all & nslookup – Windows parancsok](#2-ipconfig-all--nslookup--windows-parancsok)
3. [Wireshark Capture – A DNS üzenetek](#3-wireshark-capture--a-dns-üzenetek)
4. [DNS Cache & Hosts File – Gyorsítótár és hosts fájl](#4-dns-cache--hosts-file--gyorsítótár-és-hosts-fájl)
5. [DNS in Cisco IOS – DNS a Cisco eszközökön](#5-dns-in-cisco-ios--dns-a-cisco-eszközökön)
6. [DNS Configuration & Demo – Beállítás](#6-dns-configuration--demo--beállítás)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – „Mindig a DNS a hibás”](#8-network-engineer-szempont--mindig-a-dns-a-hibás)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Purpose of DNS – Mire való a DNS?

A **DNS** (Domain Name System) a **neveket** (pl. `youtube.com`) **IP-címekre** fordítja. Az emberek neveket jegyeznek meg, a gépek IP-címekkel kommunikálnak.

| Jellemző | Részlet |
|---|---|
| Port | **UDP 53** (lekérdezések); **TCP 53**, ha az üzenet túl nagy (>512 bájt) vagy zónaátvitelnél |
| Hierarchia | Root (`.`) → TLD (`.com`, `.hu`) → domain (`google.com`) → host (`www`) |
| Szerver | Egy **DNS szerver** (pl. 8.8.8.8, 1.1.1.1, a szolgáltató vagy a céges DC) válaszol |

**Fontos rekordtípusok:**

| Rekord | Jelentés |
|---|---|
| **A** | Név → **IPv4** cím |
| **AAAA** | Név → **IPv6** cím |
| **CNAME** | Álnév (egy név egy másik névre mutat) |
| MX | Levelezőszerver |
| NS | A zóna névszervere |
| PTR | IP → név (reverse lookup) |

```mermaid
sequenceDiagram
    participant PC as PC
    participant DNS as DNS szerver (8.8.8.8)
    participant WEB as youtube.com
    PC->>DNS: Query (A): youtube.com?
    DNS->>PC: Response: 142.250.180.14
    PC->>WEB: TCP 443 → 142.250.180.14
```

> **Rekurzív lekérdezés:** a kliens a DNS szervertől kéri a **végső** választ; a szerver – ha nem tudja – maga kérdezi végig a hierarchiát (root → TLD → authoritative).

---

## 2. ipconfig /all & nslookup – Windows parancsok

```text
C:\> ipconfig /all
   ...
   IPv4 Address. . . . . . . . . . . : 192.168.0.167
   Default Gateway . . . . . . . . . : 192.168.0.1
   DNS Servers . . . . . . . . . . . : 8.8.8.8
                                       8.8.4.4

C:\> nslookup youtube.com
Server:  dns.google
Address:  8.8.8.8

Non-authoritative answer:
Name:    youtube.com
Addresses:  2a00:1450:400d:80c::200e
          142.250.180.14
```

> **Non-authoritative answer:** a válasz nem a domain saját (authoritative) DNS szerverétől, hanem egy közvetítő szerver (pl. 8.8.8.8) **gyorsítótárából** jött.

---

## 3. Wireshark Capture – A DNS üzenetek

Egy `nslookup` két lekérdezést generál: **A** és **AAAA** (IPv4 és IPv6), mindegyikre válasz jön.

```text
No.  Source          Destination  Protocol  Info
1    192.168.0.167   8.8.8.8      DNS       Standard query 0x0001 A youtube.com
2    8.8.8.8         192.168.0.167 DNS      Standard query response 0x0001 A youtube.com A 142.250.180.14
3    192.168.0.167   8.8.8.8      DNS       Standard query 0x0002 AAAA youtube.com
4    8.8.8.8         192.168.0.167 DNS      Standard query response 0x0002 AAAA youtube.com AAAA 2a00:...
```

- A lekérdezés **UDP**, cél port **53**, a forrásport ephemeral.
- A **Transaction ID** (0x0001) köti össze a kérést a válasszal.

---

## 4. DNS Cache & Hosts File – Gyorsítótár és hosts fájl

**DNS cache:** az eszközök a kapott válaszokat **eltárolják** egy ideig (**TTL** – a rekord élettartama), így nem kell újra kérdezni.

```text
C:\> ipconfig /displaydns       ! a cache tartalma
C:\> ipconfig /flushdns         ! a cache törlése
```

**Hosts fájl:** helyi, kézzel szerkeszthető név–IP lista, a DNS **előtt** veszi figyelembe az OS.
- Windows: `C:\Windows\System32\drivers\etc\hosts`
- Linux/macOS: `/etc/hosts`

```text
192.168.0.10    nas.otthon
```

---

## 5. DNS in Cisco IOS – DNS a Cisco eszközökön

A Cisco router lehet:
- **DNS kliens** – neveket old fel (pl. `ping google.com`),
- **DNS szerver** – a hosztoknak válaszol, **saját táblából** vagy továbbkérdezve (**ip dns server** + `ip name-server`).

```mermaid
flowchart LR
    PC["PC<br/>DNS szerver: R1"] -- "1. query" --> R1["R1<br/>(DNS szerver)"]
    R1 -- "2. ha nincs a saját táblában" --> G["8.8.8.8"]
    G -- "3. válasz" --> R1
    R1 -- "4. válasz (+ cache)" --> PC
```

---

## 6. DNS Configuration & Demo – Beállítás

**R1 mint DNS szerver:**

```text
R1(config)# ip dns server                      ! R1 válaszol a DNS lekérdezésekre
R1(config)# ip host PC1 192.168.0.101          ! helyi host tábla bejegyzések
R1(config)# ip host PC2 192.168.0.102
R1(config)# ip host PC3 192.168.0.103
R1(config)# ip name-server 8.8.8.8             ! ha nem tudja, ezt kérdezi
R1(config)# ip domain lookup                   ! DNS lekérdezés engedélyezése (alapból be)
```

**R1 mint DNS kliens:**

```text
R1(config)# ip name-server 8.8.8.8 1.1.1.1     ! több szerver is megadható
R1(config)# ip domain lookup
R1(config)# ip domain name jeremysitlab.com    ! alapértelmezett domain (pl. „PC1” → „PC1.jeremysitlab.com”)
```

```text
R1# show hosts
Default domain is jeremysitlab.com
Name servers are 8.8.8.8
Host                Port  Flags      Age Type   Address(es)
PC1                 None  (perm, OK)  0   IP    192.168.0.101
youtube.com         None  (temp, OK)  0   IP    142.250.180.14
```

> `perm` = kézzel beállított (`ip host`), `temp` = DNS-ből tanult (cache).

**Parancsösszefoglaló:**

| Parancs | Feladat |
|---|---|
| `ip dns server` | DNS szerver funkció |
| `ip host <név> <IP>` | Helyi név–IP bejegyzés |
| `ip name-server <IP…>` | Felsőbb DNS szerver(ek) |
| `ip domain lookup` | DNS lekérdezés engedélyezése (régi: `ip domain-lookup`) |
| `ip domain name <név>` | Alapértelmezett domain (régi: `ip domain-name`) |
| `show hosts` | Host tábla / cache |

> **Tipp:** laborban sokan `no ip domain lookup`-ot adnak ki, hogy egy elgépelt parancsot (pl. `shw`) ne próbáljon a router DNS-névként feloldani percekig.

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik DNS rekordtípus ad vissza IPv6 címet?

<details><summary>Megoldás</summary>

**AAAA.**

</details>

### Quiz 2

Milyen protokollon és porton megy egy átlagos DNS lekérdezés?

<details><summary>Megoldás</summary>

**UDP 53** (nagy válasznál / zónaátvitelnél TCP 53).

</details>

### Quiz 3

Melyik Windows paranccsal üríted a DNS cache-t?

<details><summary>Megoldás</summary>

`ipconfig /flushdns`

</details>

### Quiz 4

R1-en be akarod állítani, hogy a `SRV1` név a 10.0.0.50-re oldódjon fel, és R1 szolgálja ki a LAN hosztjait DNS-sel. Mely parancsok kellenek?

<details><summary>Megoldás</summary>

```text
ip dns server
ip host SRV1 10.0.0.50
```

(+ `ip name-server …`, ha a többi nevet is fel kell oldania.)

</details>

### Quiz 5

Mit jelent a `show hosts` kimenetben a `temp` jelölés?

<details><summary>Megoldás</summary>

A bejegyzést a router **DNS-ből tanulta** (cache), nem kézzel állították be (`perm`).

</details>

---

## 8. Network Engineer szempont – „Mindig a DNS a hibás”

- Klasszikus hibakeresési lépés: **IP-re** pingel (`ping 8.8.8.8`) ✅, **névre** nem (`ping google.com`) ❌ → **DNS hiba** (rossz DNS szerver, ACL blokkolja az UDP 53-at…).
- Az `nslookup` / `dig` (Linux) megmutatja, melyik szerver válaszolt és mit.
- DHCP-vel (Day 39) a kliensek a DNS szerver címét is megkapják – ha ez rossz, minden kliensnél név­feloldási hiba lesz.
- Belső hálózatokban a DNS-t ált. a **Windows Domain Controller** vagy dedikált szerver adja, nem a router.

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| DNS | Név → IP; **UDP 53** (TCP 53 nagy üzenetnél) |
| Rekordok | **A** (IPv4), **AAAA** (IPv6), CNAME, MX, NS, PTR |
| Windows | `ipconfig /all`, `nslookup`, `ipconfig /displaydns`, `ipconfig /flushdns` |
| Cache / TTL | Válaszok ideiglenes tárolása |
| Hosts fájl | Helyi név–IP lista, DNS előtt |
| IOS szerver | `ip dns server`, `ip host` |
| IOS kliens | `ip name-server`, `ip domain lookup`, `ip domain name` |
| Ellenőrzés | `show hosts` |

### Legfontosabb megjegyzendő ismeretek

- **A = IPv4, AAAA = IPv6.**
- DNS: **UDP 53**.
- Cisco: `ip dns server` (szerver), `ip host` (helyi bejegyzés), `ip name-server` (felsőbb szerver).

> **Kapcsolódó későbbi tananyag:** Day 39 – DHCP (DNS szerver kiosztása) · Day 42 – SSH (`ip domain name` kell az RSA kulcshoz) · Day 35 – Extended ACLs (UDP 53 szűrése).

> 🧪 **Gyakorold:** [Day 38 Lab – DNS (névfeloldás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik rekordtípus rendel IPv4 címet egy névhez?
- A) AAAA
- B) A
- C) CNAME
- D) PTR

<details><summary>Megoldás</summary>

**B) A.**

</details>

**2.** Melyik parancs teszi a Cisco routert DNS szerverré?
- A) `ip name-server`
- B) `ip domain lookup`
- C) `ip dns server`
- D) `ip host`

<details><summary>Megoldás</summary>

**C) `ip dns server`.**

</details>

**3.** Melyik parancs adja meg, hogy a router melyik DNS szervertől kérdezzen?
- A) `ip name-server 8.8.8.8`
- B) `ip dns server 8.8.8.8`
- C) `ip domain name 8.8.8.8`
- D) `dns-server 8.8.8.8`

<details><summary>Megoldás</summary>

**A)**

</details>

**4.** Egy PC eléri a 8.8.8.8-at pinggel, de a `ping google.com` hibát ad. Mi a legvalószínűbb ok?
- A) Rossz default gateway
- B) DNS probléma
- C) Hibás IP-cím
- D) Rossz subnet maszk

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik paranccsal nézhető meg egy Cisco routeren a helyi host tábla és DNS cache?
- A) `show dns`
- B) `show ip dns`
- C) `show hosts`
- D) `show name-server`

<details><summary>Megoldás</summary>

**C) `show hosts`.**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

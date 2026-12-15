# Day 4 – Intro to the CLI (Bevezetés a parancssori felületbe)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 4 |
| **Témakör** | Network Fundamentals / Device Management |
| **Forrás** | [Day 4 – Intro to the CLI](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A Cisco IOS parancssori felületének (CLI) megismerése: csatlakozás konzolon, a CLI-módok közötti navigáció, az alapvető gyorsbillentyűk, jelszavak beállítása, valamint a running-config és startup-config kezelése. |

> **Videó fejezetei:** What is the CLI? · Connecting to a Cisco device (console port, rollover cable) · Terminal emulator settings · User EXEC mode · Privileged EXEC mode · Shortcuts & context-sensitive help · Global configuration mode · enable password · running-config / startup-config · Saving the configuration · service password-encryption · enable secret · Canceling commands (`no`) · Review

> 🧪 **Lab:** [Day 4 Lab – Basic Device Security](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [What is a CLI? – Mi az a parancssori felület?](#1-what-is-a-cli--mi-az-a-parancssori-felület)
2. [Connecting to a Cisco device – Csatlakozás konzolon](#2-connecting-to-a-cisco-device--csatlakozás-konzolon)
3. [Terminal Emulator – Terminálemulátor](#3-terminal-emulator--terminálemulátor)
4. [CLI Modes – A CLI módjai](#4-cli-modes--a-cli-módjai)
5. [User EXEC Mode – Felhasználói EXEC mód](#5-user-exec-mode--felhasználói-exec-mód)
6. [Privileged EXEC Mode – Kiemelt EXEC mód](#6-privileged-exec-mode--kiemelt-exec-mód)
7. [Shortcuts & Help – Gyorsbillentyűk és súgó](#7-shortcuts--help--gyorsbillentyűk-és-súgó)
8. [Global Configuration Mode – Globális konfigurációs mód](#8-global-configuration-mode--globális-konfigurációs-mód)
9. [Enable Password – Jelszó a kiemelt módhoz](#9-enable-password--jelszó-a-kiemelt-módhoz)
10. [Running-config & Startup-config](#10-running-config--startup-config)
11. [Saving the Configuration – Konfiguráció mentése](#11-saving-the-configuration--konfiguráció-mentése)
12. [Service Password-Encryption – Jelszavak titkosítása](#12-service-password-encryption--jelszavak-titkosítása)
13. [Enable Secret – Biztonságosabb jelszó](#13-enable-secret--biztonságosabb-jelszó)
14. [Canceling Commands – Parancsok visszavonása (`no`)](#14-canceling-commands--parancsok-visszavonása-no)
15. [Gyakorlati példa – Alapkonfiguráció lépésről lépésre](#15-gyakorlati-példa--alapkonfiguráció-lépésről-lépésre)
16. [Network Engineer szempont – Konfigurációkezelés](#16-network-engineer-szempont--konfigurációkezelés)
17. [Összefoglalás – CCNA vizsgafókusz](#17-összefoglalás--ccna-vizsgafókusz)
18. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. What is a CLI? – Mi az a parancssori felület?

### Definíció

A **CLI (Command-Line Interface)** szöveges felület, ahol parancsok begépelésével konfiguráljuk, felügyeljük és hibakeressük az eszközt. A Cisco eszközök operációs rendszere az **IOS** (Internetwork Operating System), ennek a CLI-ja a vizsga és a munka alapja.

| Felület | Jellemző |
|---|---|
| **CLI** | Szöveges parancsok, gyors, scriptelhető, minden funkció elérhető |
| **GUI** | Grafikus (webes) felület, kényelmes, de nem minden funkció érhető el |

> **CCNA vizsgafókusz:** a vizsgán és a labokban szinte minden konfiguráció CLI-n történik. A promptból (`>`, `#`, `(config)#`) mindig tudnod kell, melyik módban vagy.

---

## 2. Connecting to a Cisco device – Csatlakozás konzolon

Egy új, még konfigurálatlan eszközt **konzolporton** keresztül érünk el (nincs még IP-címe, így SSH/Telnet nem megy).

| Port | Csatlakozó |
|---|---|
| **RJ-45 console port** | Hagyományos, rollover kábellel |
| **USB Mini-B / USB-C console port** | Újabb eszközökön, USB kábellel |

### Rollover (console) kábel

A **rollover kábel** a két végén **fordított sorrendű** bekötésű: pin 1 → pin 8, pin 2 → pin 7 stb. Egyik vége RJ-45 (eszköz), a másik DB9 (soros port) vagy USB-adapter (PC).

```text
  Rollover kábel – a pinek sorrendje megfordul

  Eszköz oldal (RJ-45)     PC oldal
  1 ───────────────────── 8
  2 ───────────────────── 7
  3 ───────────────────── 6
  4 ───────────────────── 5
  5 ───────────────────── 4
  6 ───────────────────── 3
  7 ───────────────────── 2
  8 ───────────────────── 1
```

```mermaid
flowchart LR
    PC["Laptop<br/>(PuTTY / SecureCRT)"] -- "USB → RJ-45 console kábel<br/>(rollover)" --> CON["Router / Switch<br/>CONSOLE port"]
```

> **Network Engineer szempont:** a mai laptopokon nincs DB9 soros port, ezért egy **USB–RJ-45 console kábel** a hálózati mérnök alapfelszerelése. Windows alatt az Eszközkezelőben látod, melyik **COM-portot** kapta.

---

## 3. Terminal Emulator – Terminálemulátor

A konzolkapcsolathoz egy **terminálemulátor** program kell, pl. **PuTTY**, SecureCRT, Tera Term vagy macOS/Linux alatt `screen`.

### Alapértelmezett konzolbeállítások

| Beállítás | Érték |
|---|---|
| **Speed (baud rate)** | **9600** bps |
| **Data bits** | **8** |
| **Stop bits** | **1** |
| **Parity** | **None** |
| **Flow control** | **None** |

Memo: **9600 8-N-1, flow control nélkül**.

```text
# macOS / Linux példa (az eszköznév gépenként eltér):
screen /dev/ttyUSB0 9600
```

> **CCNA vizsgafókusz:** a **9600 baud, 8 data bit, 1 stop bit, no parity, no flow control** értékeket tudni kell.

---

## 4. CLI Modes – A CLI módjai

```mermaid
flowchart TB
    U["User EXEC<br/>Router>"] -- "enable" --> P["Privileged EXEC<br/>Router#"]
    P -- "disable" --> U
    P -- "configure terminal" --> G["Global Configuration<br/>Router(config)#"]
    G -- "exit / end / Ctrl+Z" --> P
    G -- "interface g0/0" --> I["Interface Config<br/>Router(config-if)#"]
    G -- "line console 0" --> L["Line Config<br/>Router(config-line)#"]
    I -- "exit" --> G
    L -- "exit" --> G
    I -- "end / Ctrl+Z" --> P
```

| Mód | Prompt | Belépés | Mire való? |
|---|---|---|---|
| User EXEC | `Router>` | Bejelentkezés | Korlátozott megtekintés |
| Privileged EXEC | `Router#` | `enable` | Minden `show`, mentés, újraindítás |
| Global Configuration | `Router(config)#` | `configure terminal` | Eszközszintű beállítások |
| Interface Configuration | `Router(config-if)#` | `interface ...` | Egy interfész beállítása |
| Line Configuration | `Router(config-line)#` | `line console 0` / `line vty 0 15` | Konzol / távoli elérés |

---

## 5. User EXEC Mode – Felhasználói EXEC mód

Belépéskor ide érkezünk. A prompt végén **`>`** áll.

```text
Router>
```

- Csak **korlátozott** parancsok érhetők el (néhány `show`, `ping`, `traceroute`).
- Konfigurációt **nem** lehet módosítani.

```text
Router> ping 192.168.1.1
Router> show version
Router> enable
Router#
```

---

## 6. Privileged EXEC Mode – Kiemelt EXEC mód

Az `enable` paranccsal lépünk be, a prompt végén **`#`** áll.

```text
Router> enable
Router#
Router# disable
Router>
```

- Az **összes** `show` parancs elérhető (pl. `show running-config`).
- Innen lehet menteni, újraindítani (`reload`), és belépni a konfigurációs módba.

> **CCNA vizsgafókusz:** `>` = User EXEC, `#` (zárójel nélkül) = Privileged EXEC.

---

## 7. Shortcuts & Help – Gyorsbillentyűk és súgó

### Context-sensitive help (`?`)

```text
Router# ?              ← az összes elérhető parancs ebben a módban
Router# sh?            ← "sh"-val kezdődő parancsok
show
Router# show ?         ← a show parancs lehetséges folytatásai
Router# show ip ?      ← a "show ip" lehetséges folytatásai
```

Ha a listában **`<cr>`** (carriage return) szerepel, a parancs az adott formában már Enterrel végrehajtható.

### Rövidítés és Tab

A parancsok **rövidíthetők**, amíg egyértelműek:

```text
Router# conf t         = configure terminal
Router# sh run         = show running-config
Router(config)# int g0/0 = interface gigabitEthernet0/0
Router> en             = enable
```

| Billentyű | Funkció |
|---|---|
| **Tab** | Parancs kiegészítése |
| **?** | Súgó |
| **↑ / ↓** | Előző / következő parancs (history) |
| **Ctrl+A / Ctrl+E** | Sor elejére / végére |
| **Ctrl+Z** | Vissza Privileged EXEC-be (= `end`) |
| **Ctrl+C** | Parancs megszakítása / kilépés |
| **Ctrl+Shift+6** | Futó folyamat megszakítása (pl. ping, traceroute) |

> **Network Engineer szempont:** a rövidítéseket munka közben bátran használd, de dokumentációba és scriptbe a **teljes** parancsot írd, hogy más is értse.

---

## 8. Global Configuration Mode – Globális konfigurációs mód

```text
Router> enable
Router# configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Router(config)#
```

Példa: hostname beállítása (azonnal érvényes, a prompt is változik):

```text
Router(config)# hostname R1
R1(config)#
```

### Kilépés

| Parancs | Hova lép? |
|---|---|
| `exit` | Egy szinttel feljebb |
| `end` vagy **Ctrl+Z** | Egyenesen Privileged EXEC-be |

```text
R1(config-if)# exit
R1(config)# exit
R1#

R1(config-if)# end
R1#
```

### A `do` parancs

Konfigurációs módban az EXEC-parancsok **`do`** előtaggal futtathatók, kilépés nélkül:

```text
R1(config)# do show running-config
R1(config-if)# do show ip interface brief
```

---

## 9. Enable Password – Jelszó a kiemelt módhoz

Alapból bárki beléphet `enable`-lel. Az **enable password** ezt jelszóhoz köti:

```text
R1(config)# enable password Cisco123
R1(config)# end
R1# disable
R1> enable
Password:          ← a gépelés nem látszik
R1#
```

- A jelszó **kis- és nagybetű-érzékeny**.
- **Probléma:** a konfigurációban **nyílt szövegként** látszik:

```text
R1# show running-config
...
enable password Cisco123
...
```

---

## 10. Running-config & Startup-config

| Konfiguráció | Hol tárolódik? | Jellemző |
|---|---|---|
| **running-config** | RAM | Az **aktív**, éppen futó konfiguráció. Minden parancs azonnal ide kerül. |
| **startup-config** | NVRAM | A **mentett** konfiguráció, ezt tölti be indításkor. |

```text
R1# show running-config
R1# show startup-config
```

> **CCNA vizsgafókusz:** ha nem mented a running-configot, **újraindításkor elveszik** minden módosítás.

```mermaid
flowchart LR
    CMD["Begépelt parancs"] --> RUN["running-config<br/>(RAM)"]
    RUN -- "copy run start / write" --> START["startup-config<br/>(NVRAM)"]
    START -- "indításkor betöltődik" --> RUN
```

---

## 11. Saving the Configuration – Konfiguráció mentése

Három parancs, ugyanaz az eredmény:

```text
R1# write
R1# write memory
R1# copy running-config startup-config
Destination filename [startup-config]?    ← Enter
Building configuration...
[OK]
```

Rövid formák: `wr`, `copy run start`.

> **Network Engineer szempont:** változtatás után ellenőrizz (`show`), és csak ha minden jó, ments. Ha valami elromlott és még **nem** mentettél, egy `reload` visszaállítja a korábbi állapotot (éles eszközön ezt óvatosan!).

---

## 12. Service Password-Encryption – Jelszavak titkosítása

```text
R1(config)# service password-encryption
```

Ezután a konfigurációban a jelszavak **titkosítva** jelennek meg (**type 7**):

```text
enable password 7 0822455D0A16
```

| Jellemző | |
|---|---|
| Algoritmus | Cisco **type 7** (Vigenère-alapú) |
| Biztonság | **Gyenge**, online eszközökkel visszafejthető |
| Cél | A „válla fölött belesés” (shoulder surfing) ellen véd |

Ha kikapcsolod (`no service password-encryption`), a **már titkosított** jelszavak titkosítva maradnak, csak az újak lesznek ismét nyílt szövegesek.

---

## 13. Enable Secret – Biztonságosabb jelszó

```text
R1(config)# enable secret StrongPass123
```

```text
R1# show running-config
...
enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0
...
```

| | enable password | enable secret |
|---|---|---|
| Tárolás | Nyílt szöveg (vagy type 7) | Hash (**type 5** MD5, újabb IOS-en type 8/9) |
| Biztonság | Gyenge | Erősebb |
| Ha mindkettő be van állítva | Nem érvényes | **Ez érvényes** |

> **CCNA vizsgafókusz:** ha `enable password` és `enable secret` is be van állítva, **az enable secret az érvényes**. Mindig az `enable secret`-et használd.

---

## 14. Canceling Commands – Parancsok visszavonása (`no`)

Egy beállítás a parancs elé írt **`no`**-val vonható vissza:

```text
R1(config)# no enable password
R1(config)# no enable secret
R1(config)# no service password-encryption
R1(config-if)# no shutdown          ← interfész bekapcsolása
```

Egy interfész teljes alaphelyzetbe állítása:

```text
R1(config)# default interface gigabitEthernet0/1
```

---

## 15. Gyakorlati példa – Alapkonfiguráció lépésről lépésre

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
SW1(config)# enable secret LabSecret123
SW1(config)# service password-encryption
SW1(config)# end
SW1# show running-config
SW1# copy running-config startup-config
SW1# show startup-config
```

| Lépés | Mit csinál? |
|---|---|
| `enable` | Privileged EXEC |
| `configure terminal` | Global Configuration |
| `hostname SW1` | Eszköznév |
| `enable secret ...` | Hashelt enable jelszó |
| `service password-encryption` | A többi jelszó type 7 titkosítása |
| `show running-config` | Ellenőrzés |
| `copy running-config startup-config` | Mentés NVRAM-ba |

> **Gyakorlati felhasználás:** érdemes most telepíteni a **Cisco Packet Tracert** (ingyenes, Cisco Networking Academy fiókkal), és ezt a konfigurációt egy routeren és egy switchen végigcsinálni. Jeremy minden videóhoz ad Packet Tracer labot is.

---

## 16. Network Engineer szempont – Konfigurációkezelés

Éles hálózaton minden módosítás egy fegyelmezett folyamat:

```mermaid
flowchart LR
    A["1. Tervezés"] --> B["2. Mentés<br/>(backup)"] --> C["3. Végrehajtás"] --> D["4. Ellenőrzés<br/>(show)"] --> E["5. Mentés<br/>(write)"] --> F["6. Dokumentáció"]
```

- **Mindig** legyen mentés a módosítás előtt (pl. `show running-config` kimásolva, vagy TFTP/SCP mentés).
- Távoli eszközön (SSH) óvatosan módosíts interfészt vagy ACL-t, mert kizárhatod magad.
- Változáskezelés (change management): ki, mit, mikor, miért változtatott.

---

## 17. Összefoglalás – CCNA vizsgafókusz

| Mód | Prompt | Belépés |
|---|---|---|
| User EXEC | `R1>` | Bejelentkezés |
| Privileged EXEC | `R1#` | `enable` |
| Global Configuration | `R1(config)#` | `configure terminal` |
| Interface Configuration | `R1(config-if)#` | `interface g0/0` |
| Line Configuration | `R1(config-line)#` | `line console 0` |

| Fogalom | Megjegyzendő |
|---|---|
| Console beállítás | 9600 baud, 8 data bit, no parity, 1 stop bit, no flow control |
| Rollover kábel | Pin 1→8, 2→7 … fordított bekötés |
| running-config | RAM, aktív konfiguráció |
| startup-config | NVRAM, indításkor töltődik be |
| Mentés | `write` / `write memory` / `copy running-config startup-config` |
| `enable password` | Nyílt szöveg |
| `service password-encryption` | Type 7, gyenge titkosítás |
| `enable secret` | Hash (type 5), elsőbbséget élvez |
| `do` | EXEC-parancs futtatása config módból |
| `no` | Parancs visszavonása |
| `end` / Ctrl+Z | Vissza Privileged EXEC-be |

### Legfontosabb megjegyzendő ismeretek

- **`>` = User EXEC, `#` = Privileged EXEC, `(config)#` = Global Configuration.**
- Konzol: **9600 8-N-1**, rollover vagy USB console kábellel.
- Minden parancs azonnal a **running-configba** kerül. Mentés nélkül újraindításkor elveszik.
- Mentés: **`write memory`** vagy **`copy running-config startup-config`**.
- **enable secret > enable password**, ha mindkettő be van állítva.
- A **type 7** titkosítás könnyen visszafejthető, csak a nyílt megjelenítés ellen véd.
- A `?` és a **Tab** a legjobb barátod a CLI-ban.

> **Kapcsolódó későbbi tananyag:** Day 5–6 – Ethernet LAN Switching · Day 9 – Switch Interfaces · Day 42 – SSH (VTY line, távoli elérés) · Packet Tracer labok.

---

## Quiz – Ellenőrző kérdések

**1.** Milyen prompt jelzi a **privileged EXEC** módot?
- A) Router>
- B) Router#
- C) Router(config)#
- D) Router(config-if)#

<details><summary>Megoldás</summary>

**B) Router#** – `>` = user EXEC, `#` = privileged EXEC, `(config)#` = global configuration.

</details>

**2.** Melyik parancs menti a futó konfigurációt az indulási konfigurációba?
- A) `copy startup-config running-config`
- B) `write erase`
- C) `copy running-config startup-config`
- D) `show running-config`

<details><summary>Megoldás</summary>

**C) `copy running-config startup-config`** – `copy running-config startup-config` (vagy `write`, `write memory`) – a startup-config az NVRAM-ban van.

</details>

**3.** Ha az `enable password` és az `enable secret` is be van állítva, melyiket kéri a router?
- A) Az enable password-öt
- B) Az enable secret-et
- C) Mindkettőt
- D) Egyiket sem

<details><summary>Megoldás</summary>

**B) Az enable secret-et** – Az **enable secret** mindig elsőbbséget élvez (és MD5/erősebb hash-sel tárolódik).

</details>

**4.** Mit csinál a `service password-encryption`?
- A) Erős titkosítással védi az összes jelszót
- B) Type 7 (gyenge, visszafejthető) titkosítással elrejti a nyílt jelszavakat a konfigurációban
- C) Törli a jelszavakat
- D) Bekapcsolja az SSH-t

<details><summary>Megoldás</summary>

**B) Type 7 (gyenge, visszafejthető) titkosítással elrejti a nyílt jelszavakat a konfigurációban** – **Type 7** – csak a „vállon át leskelődés” ellen véd, könnyen visszafejthető.

</details>

**5.** Hogyan vonsz vissza egy konfigurációs parancsot?
- A) `undo` parancs
- B) `delete` + parancs
- C) `no` + parancs
- D) `cancel` parancs

<details><summary>Megoldás</summary>

**C) `no` + parancs** – A Cisco IOS-ben a parancs elé írt **`no`** szünteti meg a beállítást.

</details>

> 🧪 **Gyakorold:** [Day 4 Lab – Basic Device Security](lab/LAB.md)

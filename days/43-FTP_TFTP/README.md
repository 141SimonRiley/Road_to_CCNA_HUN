# Day 43 – FTP & TFTP (Fájlátvitel)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 43 |
| **Témakör** | IP Services – FTP, TFTP, IOS fájlrendszer és frissítés |
| **Forrás** | [Day 43 – FTP & TFTP](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a TFTP és az FTP működését és különbségeit (megbízhatóság, kapcsolatok, TID, aktív/passzív mód), ismerni a Cisco IOS fájlrendszereit, valamint fájlokat másolni TFTP-vel és FTP-vel, és frissíteni a Cisco IOS-t. |

> **Videó fejezetei:** Introduction · Things we'll cover · FTP & TFTP intro · TFTP · TFTP reliability · TFTP connections · TFTP TID · FTP · FTP control connections · FTP data connections – Active mode · Passive mode · FTP vs TFTP · IOS file systems · Upgrading Cisco IOS · Copying files (TFTP) · Copying files (FTP) · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 43 Lab – FTP & TFTP (fájlátvitel, IOS frissítés)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [FTP & TFTP Intro – Mire valók?](#1-ftp--tftp-intro--mire-valók)
2. [TFTP – Trivial File Transfer Protocol](#2-tftp--trivial-file-transfer-protocol)
3. [FTP – File Transfer Protocol](#3-ftp--file-transfer-protocol)
4. [FTP vs TFTP – Összehasonlítás](#4-ftp-vs-tftp--összehasonlítás)
5. [IOS File Systems – Az IOS fájlrendszerei](#5-ios-file-systems--az-ios-fájlrendszerei)
6. [Upgrading Cisco IOS – IOS frissítés TFTP/FTP-vel](#6-upgrading-cisco-ios--ios-frissítés-tftpftp-vel)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – Fájlátvitel a gyakorlatban](#8-network-engineer-szempont--fájlátvitel-a-gyakorlatban)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. FTP & TFTP Intro – Mire valók?

Mindkettő ipari szabvány **fájlátvitelre** kliens és szerver között. Hálózati eszközöknél tipikus felhasználás:
- új **IOS image** feltöltése (frissítés),
- **konfigurációs fájlok** mentése / visszatöltése.

---

## 2. TFTP – Trivial File Transfer Protocol

| Jellemző | Részlet |
|---|---|
| Port | **UDP 69** |
| Egyszerű | Csak fájl olvasás/írás – **nincs** hitelesítés (felhasználónév/jelszó), nincs könyvtárlistázás |
| Biztonság | **Nincs titkosítás** – zárt, megbízható hálózatban használjuk |

**Megbízhatóság – UDP felett is:** a TFTP **lock-step** kommunikációt használ: minden adatblokkot **nyugtázni** kell (ACK), mielőtt a következő menne. Ha nem jön ACK, a küldő időtúllépés után újraküldi.

```mermaid
sequenceDiagram
    participant C as Kliens
    participant S as TFTP szerver
    C->>S: Read Request (UDP 69)
    S->>C: Data block 1
    C->>S: ACK 1
    S->>C: Data block 2
    C->>S: ACK 2
    S->>C: Data block 3 (utolsó, <512 bájt)
    C->>S: ACK 3
```

**TFTP kapcsolatok és TID:**
- A kliens a kérést (Read/Write Request) a szerver **UDP 69**-es portjára küldi.
- Ezután a szerver egy **véletlenszerű (ephemeral)** forrásportról válaszol – a két oldal portszáma a **TID** (Transfer Identifier), ez azonosítja az átvitelt.
- A kapcsolat végét a **512 bájtnál kisebb** adatblokk jelzi.

---

## 3. FTP – File Transfer Protocol

| Jellemző | Részlet |
|---|---|
| Port | **TCP 20** (adat) és **TCP 21** (vezérlés) |
| Hitelesítés | **Felhasználónév + jelszó** (de titkosítatlanul!) |
| Funkciók | Könyvtárlistázás, mappák kezelése, fájl törlés stb. – sokkal több, mint a TFTP |
| Biztonságos változatok | **FTPS** (FTP over SSL/TLS), **SFTP** (SSH File Transfer Protocol) |

**Két kapcsolat:**

| Kapcsolat | Port | Szerep |
|---|---|---|
| **Control** | TCP **21** (szerver) | Parancsok és válaszok, hitelesítés – végig nyitva |
| **Data** | TCP **20** (aktív) vagy dinamikus (passzív) | A tényleges fájlátvitel – minden átvitelhez új |

**Aktív mód:** a **szerver** kezdeményezi az adatkapcsolatot a saját **TCP 20**-as portjáról a kliens felé (a kliens a PORT paranccsal megadja, hova). Gond: a kliens oldali tűzfal/NAT ezt gyakran blokkolja.

**Passzív mód:** a **kliens** kéri (PASV), a szerver megad egy portot, és a **kliens** kezdeményezi az adatkapcsolatot – tűzfalbarátabb.

```mermaid
sequenceDiagram
    participant C as FTP kliens
    participant S as FTP szerver
    C->>S: Control: TCP → 21 (USER, PASS)
    Note over C,S: Aktív mód
    C->>S: PORT (a kliens címe és portja)
    S->>C: Data: TCP 20 → kliens port
    Note over C,S: Passzív mód
    C->>S: PASV
    S->>C: 227 Entering Passive Mode (szerver port)
    C->>S: Data: kliens → szerver port
```

---

## 4. FTP vs TFTP – Összehasonlítás

| | **FTP** | **TFTP** |
|---|---|---|
| L4 | **TCP** (20, 21) | **UDP** (69) |
| Hitelesítés | ✅ Felhasználónév/jelszó | ❌ |
| Megbízhatóság | TCP biztosítja | Lock-step ACK (saját) |
| Funkciók | Sok (listázás, mappák…) | Csak olvasás/írás |
| Komplexitás | Összetettebb | Egyszerű, kis kód |
| Titkosítás | ❌ (FTPS/SFTP igen) | ❌ |

---

## 5. IOS File Systems – Az IOS fájlrendszerei

```text
R1# show file systems
File Systems:
     Size(b)     Free(b)      Type  Flags  Prefixes
           -           -    opaque     rw   system:
           -           -    opaque     rw   tmpsys:
*  256487424   222261248      disk     rw   flash:
     1826812     1815036     nvram     rw   nvram:
           -           -   network     rw   tftp:
           -           -   network     rw   ftp:
```

| Típus | Leírás | Példa |
|---|---|---|
| **Disk** | Tárolóeszközök (flash, USB) | `flash:` – itt az IOS image |
| **Opaque** | Belső fájlrendszerek | `system:` – running-config |
| **NVRAM** | Nem felejtő RAM | `nvram:` – startup-config |
| **Network** | Hálózati szerverek | `tftp:`, `ftp:`, `scp:` |

---

## 6. Upgrading Cisco IOS – IOS frissítés TFTP/FTP-vel

**1. A jelenlegi verzió és hely ellenőrzése:**

```text
R1# show version
Cisco IOS Software, ISR Software (X86_64_LINUX_IOSD-UNIVERSALK9-M), Version 15.x ...
System image file is "flash:isr4300-universalk9.old.bin"
R1# show flash
```

**2a. Másolás TFTP-vel:**

```text
R1# copy tftp: flash:
Address or name of remote host []? 192.168.1.1
Source filename []? isr4300-universalk9.new.bin
Destination filename [isr4300-universalk9.new.bin]?
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
```

**2b. Másolás FTP-vel:**

```text
R1(config)# ip ftp username cisco
R1(config)# ip ftp password cisco
R1# copy ftp: flash:
Address or name of remote host []? 192.168.1.1
Source filename []? isr4300-universalk9.new.bin
```

**3. Az új image beállítása és újraindítás:**

```text
R1(config)# boot system flash:isr4300-universalk9.new.bin
R1(config)# exit
R1# write memory
R1# reload
R1# show version            ! ellenőrzés
R1# delete flash:isr4300-universalk9.old.bin     ! opcionális: a régi törlése
```

> `boot system` nélkül a router a flash **első** érvényes image-ét tölti be. Ha az új image hibás, a régi tartalék lehet – ezért törlés előtt ellenőrizz!

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Hogyan biztosítja a TFTP a megbízhatóságot, ha UDP-t használ?

<details><summary>Megoldás</summary>

**Lock-step** kommunikációval: minden adatblokkot nyugtázni kell, és időtúllépés esetén újraküldi.

</details>

### Quiz 2

Melyik porton fut az FTP vezérlő kapcsolata, és melyiken az aktív módú adatkapcsolat a szerver oldalon?

<details><summary>Megoldás</summary>

Vezérlés: **TCP 21**; aktív adat: **TCP 20**.

</details>

### Quiz 3

FTP passzív módban ki kezdeményezi az adatkapcsolatot?

<details><summary>Megoldás</summary>

A **kliens**.

</details>

### Quiz 4

Melyik fájlrendszerben van a startup-config, és melyikben az IOS image?

<details><summary>Megoldás</summary>

Startup-config: **nvram:**; IOS image: **flash:**.

</details>

### Quiz 5

Melyik paranccsal állítod be, hogy a router a `c2900-new.bin` image-ről induljon?

<details><summary>Megoldás</summary>

`boot system flash:c2900-new.bin` (majd mentés és `reload`).

</details>

---

## 8. Network Engineer szempont – Fájlátvitel a gyakorlatban

- Élesben inkább **SCP/SFTP**-t használj (titkosított, hitelesített); a TFTP laborban, zárt menedzsment hálózatban elfogadható.
- Frissítés előtt mindig: **MD5/SHA ellenőrzés** (`verify /md5 flash:image.bin`), elég hely a flash-en, a konfiguráció mentése, karbantartási ablak.
- Konfiguráció mentése: `copy running-config tftp:` – de ezt automatizáló eszközök (Oxidized, RANCID, Ansible) végzik.

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| TFTP | **UDP 69**, nincs hitelesítés, lock-step ACK, TID (ephemeral portok) |
| FTP | **TCP 21** (control) + **TCP 20** (data, aktív mód); felhasználónév/jelszó |
| Aktív / passzív | Aktív: a szerver nyit adatkapcsolatot; passzív: a kliens |
| Biztonságos | FTPS, SFTP |
| Fájlrendszerek | disk (`flash:`), opaque (`system:`), nvram (`nvram:`), network (`tftp:`, `ftp:`) |
| Frissítés | `copy tftp: flash:` / `ip ftp username/password` + `copy ftp: flash:`; `boot system flash:<image>`; `reload` |

### Legfontosabb megjegyzendő ismeretek

- **TFTP = UDP 69**, **FTP = TCP 20/21**.
- A TFTP-nek nincs hitelesítése; az FTP-nek van, de titkosítatlan.
- IOS frissítés: másolás flash-re → `boot system` → mentés → `reload`.

> **Kapcsolódó későbbi tananyag:** Day 42 – SSH · Day 44–45 – NAT · Day 63 – konfigurációkezelő eszközök.

> 🧪 **Gyakorold:** [Day 43 Lab – FTP & TFTP (fájlátvitel, IOS frissítés)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik protokoll használ UDP 69-et?
- A) FTP
- B) SFTP
- C) TFTP
- D) SSH

<details><summary>Megoldás</summary>

**C) TFTP.**

</details>

**2.** Melyik állítás igaz a TFTP-re?
- A) Felhasználónév és jelszó szükséges
- B) TCP-t használ
- C) Nincs hitelesítése, minden blokkot nyugtáz
- D) Titkosítja az adatokat

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** FTP aktív módban melyik porton kezdeményezi a szerver az adatkapcsolatot?
- A) TCP 20
- B) TCP 21
- C) UDP 69
- D) Véletlenszerű porton

<details><summary>Megoldás</summary>

**A) TCP 20.**

</details>

**4.** Melyik parancs másol egy IOS image-et TFTP szerverről a router flash-ére?
- A) `copy flash: tftp:`
- B) `copy tftp: flash:`
- C) `tftp get flash:`
- D) `boot system tftp:`

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik fájlrendszer-típusba tartozik a `tftp:`?
- A) Disk
- B) Opaque
- C) NVRAM
- D) Network

<details><summary>Megoldás</summary>

**D)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

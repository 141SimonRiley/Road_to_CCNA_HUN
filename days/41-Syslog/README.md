# Day 41 – Syslog (Naplózás)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 41 |
| **Témakör** | IP Services – Syslog |
| **Forrás** | [Day 41 – Syslog](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a Syslog üzenetek felépítését és a 8 súlyossági szintet, ismerni a naplózás lehetséges helyeit (console, VTY, buffer, külső szerver), beállítani a naplózást Cisco eszközön (`terminal monitor`, `logging synchronous`, időbélyeg, sorszám), valamint összevetni a Syslogot az SNMP-vel. |

> **Videó fejezetei:** Introduction · Things we'll cover · Syslog intro · Syslog message format · Syslog severity levels · Syslog message examples · Logging locations · Syslog configuration · 'terminal monitor' · 'logging synchronous' · timestamps / sequence-numbers · Syslog command summary · Syslog vs SNMP · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 41 Lab – Syslog (naplózás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Syslog Intro – Mi a Syslog?](#1-syslog-intro--mi-a-syslog)
2. [Syslog Message Format – Az üzenet felépítése](#2-syslog-message-format--az-üzenet-felépítése)
3. [Syslog Severity Levels – Súlyossági szintek](#3-syslog-severity-levels--súlyossági-szintek)
4. [Syslog Message Examples – Példák](#4-syslog-message-examples--példák)
5. [Logging Locations – Hova naplózhatunk?](#5-logging-locations--hova-naplózhatunk)
6. [Syslog Configuration – Beállítás](#6-syslog-configuration--beállítás)
7. [terminal monitor & logging synchronous](#7-terminal-monitor--logging-synchronous)
8. [Timestamps / Sequence Numbers – Időbélyeg és sorszám](#8-timestamps--sequence-numbers--időbélyeg-és-sorszám)
9. [Syslog vs SNMP – Összehasonlítás](#9-syslog-vs-snmp--összehasonlítás)
10. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#10-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – Központi naplózás](#11-network-engineer-szempont--központi-naplózás)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Syslog Intro – Mi a Syslog?

A **Syslog** egy ipari szabványú protokoll eseménynaplók (log üzenetek) készítésére és továbbítására. Szinte minden eszköz támogatja: routerek, switchek, tűzfalak, szerverek.

- Az eszközök eseményekről (interfész le/fel, OSPF szomszéd változás, konfiguráció módosítás, belépés…) **log üzenetet** generálnak.
- Az üzenetek megjeleníthetők a konzolon, eltárolhatók az eszközön vagy elküldhetők egy **Syslog szerverre**.
- Külső szerver felé **UDP 514**-en megy.

---

## 2. Syslog Message Format – Az üzenet felépítése

```text
seq:time stamp: %facility-severity-MNEMONIC: description

000043: *Dec 15 10:21:07.123: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to up
   │          │                 │   │    │       └── leírás
   │          │                 │   │    └── mnemonic (rövid kód)
   │          │                 │   └── severity (0–7)
   │          │                 └── facility (a forrás folyamat, pl. LINK, OSPF, SYS)
   │          └── időbélyeg
   └── sorszám
```

| Mező | Jelentés |
|---|---|
| **seq** | Sorszám (ha be van kapcsolva) |
| **time stamp** | Időbélyeg (ha be van kapcsolva) |
| **facility** | Az üzenetet generáló folyamat/funkció (LINK, LINEPROTO, OSPF, SYS…) |
| **severity** | Súlyossági szint 0–7 |
| **MNEMONIC** | Az esemény rövid kódja (UPDOWN, ADJCHG, CONFIG_I…) |
| **description** | Részletes leírás |

---

## 3. Syslog Severity Levels – Súlyossági szintek

| Szint | Kulcsszó | Leírás |
|:-:|---|---|
| **0** | **Emergency** | A rendszer használhatatlan |
| **1** | **Alert** | Azonnali beavatkozás szükséges |
| **2** | **Critical** | Kritikus állapot |
| **3** | **Error** | Hibaállapot |
| **4** | **Warning** | Figyelmeztetés |
| **5** | **Notice** (Notification) | Normál, de jelentős esemény |
| **6** | **Informational** | Tájékoztató üzenet |
| **7** | **Debugging** | Debug üzenetek |

> **Memorizálás:** „**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce-cream **D**aily” – 0-tól 7-ig.
> Minél **kisebb** a szám, annál **súlyosabb** az esemény. Egy szint beállításakor az **adott és minden súlyosabb** (kisebb számú) szint naplózódik.

---

## 4. Syslog Message Examples – Példák

```text
*Dec 15 10:21:05: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down       ← 3 Error
*Dec 15 10:21:06: %LINEPROTO-5-UPDOWN: Line protocol on Interface Gi0/1, changed state to down  ← 5 Notice
*Dec 15 10:22:40: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on Gi0/1 from FULL to DOWN        ← 5 Notice
*Dec 15 10:25:13: %SYS-5-CONFIG_I: Configured from console by admin on vty0                 ← 5 Notice
```

---

## 5. Logging Locations – Hova naplózhatunk?

| Hely | Leírás |
|---|---|
| **Console line** | A konzolkábelen csatlakozó felhasználó látja (alapból be, szint 7) |
| **VTY lines** | Telnet/SSH felhasználók – csak `terminal monitor` után! |
| **Buffer** | Az eszköz **RAM**-jában tárolt napló, `show logging` mutatja (újraindításkor elvész) |
| **External server** | **Syslog szerver**, UDP 514 – központi, hosszú távú tárolás |

---

## 6. Syslog Configuration – Beállítás

```text
R1(config)# logging console 6               ! konzol: 0–6 szint (debug nem)
R1(config)# logging monitor informational   ! VTY: szintszám vagy kulcsszó
R1(config)# logging buffered 8192 6         ! buffer mérete (bájt) és szintje
R1(config)# logging 192.168.1.100           ! Syslog szerver (vagy: logging host 192.168.1.100)
R1(config)# logging trap debugging          ! a szerverre küldött szint (alap: informational)
```

```text
R1# show logging
Syslog logging: enabled
    Console logging: level informational, 34 messages logged
    Monitor logging: level informational, 0 messages logged
    Buffer logging:  level informational, 34 messages logged
    Trap logging: level debugging, 38 message lines logged
        Logging to 192.168.1.100 (udp port 514)
Log Buffer (8192 bytes):
...
```

> ⚠️ A külső szerverre küldött üzenetek szintjét a **`logging trap`** állítja – a „trap” itt nem az SNMP trap!

---

## 7. terminal monitor & logging synchronous

- **`terminal monitor`** (privileged EXEC): az aktuális Telnet/SSH munkamenetben megjelennek a log üzenetek. **Minden belépéskor újra** ki kell adni (nem menthető konfigurációba).

```text
R1# terminal monitor
R1# terminal no monitor
```

- **`logging synchronous`** (line konfiguráció): ha gépelés közben jön log üzenet, a router **új sorba** újraírja, amit addig begépeltél – nem keveredik össze.

```text
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config)# line vty 0 15
R1(config-line)# logging synchronous
```

---

## 8. Timestamps / Sequence Numbers – Időbélyeg és sorszám

```text
R1(config)# service timestamps log datetime msec    ! dátum+idő (vs. uptime: bekapcsolás óta eltelt idő)
R1(config)# service sequence-numbers                ! sorszám minden üzenet elé
```

| Opció | Példa |
|---|---|
| `datetime` | `*Dec 15 10:21:07.123:` |
| `uptime` | `1d02h:` – a bekapcsolás óta eltelt idő |

> A pontos időbélyeghez **NTP** kell (Day 37).

---

## 9. Syslog vs SNMP – Összehasonlítás

| | **Syslog** | **SNMP** |
|---|---|---|
| Cél | Eseménynaplók rögzítése, elemzése | Állapot- és teljesítményadatok lekérése, monitorozás |
| Kezdeményező | Az **eszköz** küldi | NMS kérdez (Get) + eszköz értesít (Trap/Inform) |
| Felhasználás | Hibakeresés, auditálás (ki mit csinált) | Grafikonok, CPU/sávszél figyelése, riasztás |
| Port | UDP 514 | UDP 161 / 162 |

A kettő **kiegészíti** egymást – a legtöbb hálózatban mindkettő fut.

---

## 10. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik súlyossági szintű ez az üzenet: `%OSPF-5-ADJCHG`?

<details><summary>Megoldás</summary>

**5 – Notice (Notification)**.

</details>

### Quiz 2

A `logging console 3` parancs után melyik szintek jelennek meg a konzolon?

<details><summary>Megoldás</summary>

**0–3** (Emergency, Alert, Critical, Error).

</details>

### Quiz 3

SSH-val belépve nem látod a log üzeneteket, pedig a `logging monitor 7` be van állítva. Mi hiányzik?

<details><summary>Megoldás</summary>

A **`terminal monitor`** parancs a munkamenetben.

</details>

### Quiz 4

Melyik paranccsal küld a router minden szintű üzenetet a 10.0.0.5 Syslog szerverre?

<details><summary>Megoldás</summary>

```text
logging 10.0.0.5
logging trap debugging
```

</details>

### Quiz 5

Mi a 4-es és a 6-os szint neve?

<details><summary>Megoldás</summary>

**4 – Warning**, **6 – Informational**.

</details>

---

## 11. Network Engineer szempont – Központi naplózás

- Minden eszközről **központi Syslog szerverre** gyűjts (pl. Graylog, ELK/Elastic, Splunk, rsyslog) – incidens esetén itt egy helyen látod a teljes idővonalat.
- Pontos idő (NTP) + `service timestamps log datetime msec localtime show-timezone` nélkül a logok összevetése rémálom.
- A konzolra ne küldj debug szintet élesben – lassíthatja az eszközt. A buffer mérete is legyen elég nagy.
- A `%SYS-5-CONFIG_I` üzenet megmutatja, ki módosította a konfigurációt – auditáláshoz aranyat ér.

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Formátum | `seq: timestamp: %FACILITY-SEVERITY-MNEMONIC: description` |
| Szintek | 0 Emergency · 1 Alert · 2 Critical · 3 Error · 4 Warning · 5 Notice · 6 Informational · 7 Debugging |
| Helyek | Console, VTY (monitor), buffer (RAM), külső szerver (UDP 514) |
| Parancsok | `logging console/monitor/buffered <szint>`, `logging <IP>`, `logging trap <szint>` |
| VTY | `terminal monitor` (minden belépéskor) |
| Kényelmi | `logging synchronous` (line), `service timestamps log datetime msec`, `service sequence-numbers` |

### Legfontosabb megjegyzendő ismeretek

- A **8 szint sorrendjét** és nevét fejből kell tudni.
- Egy szint beállítása a **nála súlyosabbakat is** naplózza.
- Syslog szerver: **UDP 514**, szintje: **`logging trap`**.

> **Kapcsolódó későbbi tananyag:** Day 42 – SSH (VTY, `terminal monitor`) · Day 37 – NTP · Day 40 – SNMP.

> 🧪 **Gyakorold:** [Day 41 Lab – Syslog (naplózás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik a Syslog 2-es szintje?
- A) Alert
- B) Critical
- C) Error
- D) Emergency

<details><summary>Megoldás</summary>

**B) Critical.**

</details>

**2.** Melyik porton küldi a router az üzeneteket a Syslog szervernek?
- A) TCP 514
- B) UDP 514
- C) UDP 162
- D) UDP 123

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik parancs szükséges ahhoz, hogy SSH munkamenetben megjelenjenek a log üzenetek?
- A) `logging synchronous`
- B) `logging console`
- C) `terminal monitor`
- D) `logging buffered`

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Mit csinál a `logging synchronous`?
- A) Szinkronizálja az órát a Syslog szerverrel
- B) Megakadályozza, hogy a log üzenetek összekeveredjenek a begépelt paranccsal
- C) Bekapcsolja a sorszámozást
- D) Elküldi a logokat a szerverre

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** A `logging buffered 5` beállítás mellett melyik üzenet **nem** kerül a bufferbe?
- A) %LINK-3-UPDOWN
- B) %SYS-5-CONFIG_I
- C) %SYS-6-LOGGINGHOST_STARTSTOP
- D) %SYS-2-MALLOCFAIL

<details><summary>Megoldás</summary>

**C)** – a 6-os szint kevésbé súlyos, mint az 5.

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

# Day 37 Lab – NTP (időszinkronizálás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 37 – NTP](../README.md) |
| **Lab fájl** | [`Day37_Lab_NTP.pkt`](Day37_Lab_NTP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | A software clock és az időzóna beállítása, NTP kliens és NTP master konfigurálása, NTP authentication és a hardware calendar frissítése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day37_Lab_NTP.pkt`.
3. A routing **előre konfigurált**: R1-en default route, minden routeren OSPF (`network 0.0.0.0 255.255.255.255 area 0`).

---

## Topológia

```mermaid
flowchart LR
    SRV1["SRV1<br/>1.1.1.1 (NTP)"] --- INET["INTERNET<br/>G0/1 1.1.1.2"]
    INET -- "G0/0 .2 ↔ G0/0 .1<br/>203.0.113.0/30" --- R1["R1"]
    R1 -- "G0/1 .1 ↔ G0/0 .2<br/>192.168.12.0/30" --- R2["R2"]
    R1 -- "G0/2 .1 ↔ G0/0 .2<br/>192.168.13.0/30" --- R3["R3"]
    R2 -- "G0/1 .1 ↔ G0/1 .2<br/>192.168.23.0/30" --- R3
```

---

## Feladat

1. Állítsd be R1, R2 és R3 software clockját: **12:00:00 Dec 30 2020 (UTC)**.
2. Állítsd be R1, R2 és R3 **időzónáját** a sajátodra.
3. Szinkronizáld R1-et az interneten lévő **1.1.1.1** NTP szerverhez. Milyen stratumú az 1.1.1.1? És R1?
4. Állítsd be R1-et **stratum 8 NTP master**-nek. Szinkronizáld R2-t és R3-at R1-hez **authenticationnel**.
   - Az `ntp source` parancs Packet Tracerben nem létezik, ezért R1 fizikai interfészeinek IP-címét használd.
5. Állítsd be, hogy az NTP frissítse R1, R2 és R3 **hardware calendar**-ját. (A calendart Packet Tracerben nem tudod megnézni.)

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Software clock (privileged EXEC módban!)

```text
R1# clock set 12:00:00 Dec 30 2020
R2# clock set 12:00:00 Dec 30 2020
R3# clock set 12:00:00 Dec 30 2020
R1# show clock
```

### 2. Időzóna (Magyarország: CET, UTC+1, nyári idő CEST)

```text
R1(config)# clock timezone CET 1
R1(config)# clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
```

R2-n és R3-on ugyanígy.

> A `clock timezone` beállításakor az idő **eltolódik**, de az UTC idő nem változik.

### 3. R1 mint NTP kliens

```text
R1(config)# ntp server 1.1.1.1
R1# show ntp associations
R1# show ntp status
```

A szinkronizálás eltarthat egy-két percig. Packet Tracerben az 1.1.1.1 szerver (SRV1, *Services → NTP*) referenciaórának számít: **stratum 1**, ezért R1 **stratum 2** lesz (eggyel nagyobb, mint a szervere). A pontos értéket a `show ntp status` mutatja.

### 4. R1 stratum 8 master, R2/R3 authenticationnel

```text
R1(config)# ntp master 8
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 jeremy
R1(config)# ntp trusted-key 1
```

> Ha R1 a külső szerverhez szinkronizált, a saját valós stratumát (2) használja. Az `ntp master 8` akkor lép érvénybe, ha elveszti a kapcsolatot a külső szerverrel. Így a belső hálózat akkor is szinkronban marad.

```text
R2(config)# ntp authenticate
R2(config)# ntp authentication-key 1 md5 jeremy
R2(config)# ntp trusted-key 1
R2(config)# ntp server 192.168.12.1 key 1

R3(config)# ntp authenticate
R3(config)# ntp authentication-key 1 md5 jeremy
R3(config)# ntp trusted-key 1
R3(config)# ntp server 192.168.13.1 key 1
```

> Valós eszközön `ntp source loopback0`-val és loopback címmel érdemes dolgozni, mert az nem esik ki egy link hibájával.

### 5. Hardware calendar

```text
R1(config)# ntp update-calendar
R2(config)# ntp update-calendar
R3(config)# ntp update-calendar
```

</details>

---

## Ellenőrzés

```text
R2# show ntp associations
R2# show ntp status
R2# show clock detail
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Nincs szinkron | Elérhető a szerver? `ping`; várj 1–2 percet |
| Authentication miatt nincs szinkron | Egyezik a key szám és a jelszó? Van `ntp trusted-key`? |

---

## Mit tanultam?

- `clock set` privileged EXEC-ben, `clock timezone` global configban.
- Stratum: a referenciaóra 0, a hozzá kötött szerver 1, és így tovább; a kliens stratuma eggyel nagyobb a szerveréénél.
- `ntp server` (kliens), `ntp master` (szerver), `ntp peer` (symmetric active).
- Authentication: `ntp authenticate` + `authentication-key` + `trusted-key` + `server ... key`.

> **Saját jegyzet:** milyen stratumot mutatott R2 és R3 a szinkron után?

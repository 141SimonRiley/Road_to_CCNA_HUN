# Day 41 Lab – Syslog (naplózás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 41 – Syslog](../README.md) |
| **Lab fájl** | [`Day41_Lab_Syslog.pkt`](Day41_Lab_Syslog.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Syslog üzenetek megfigyelése konzolon és VTY-n (Telnet), időbélyeg, logging buffer és külső syslog szerver beállítása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day41_Lab_Syslog.pkt`.
3. R1 belépési adatai: felhasználó **jeremy**, jelszó **ccna**, enable jelszó **ccna**. PC2 konzolkábellel csatlakozik R1-hez.

---

## Topológia

```mermaid
flowchart LR
    PC2["PC2<br/>(konzol)"] -. "RS232 ↔ Console" .- R1["R1<br/>G0/0 192.168.1.1"]
    R1 --- SW1["SW1"]
    SW1 --- PC1["PC1<br/>192.168.1.12"]
    SW1 --- SRV1["SRV1 (Syslog)<br/>192.168.1.100"]
```

---

## Feladat

1. Csatlakozz PC2-vel R1 **konzolportjára**:
   - Állítsd le a G0/0 interfészt.
   - Amikor megérkezik a syslog üzenet, kapcsold vissza.
   - Mi a syslog üzenetek **severity** szintje?
   - Kapcsold be az **időbélyeget** a logüzenetekhez.
2. **Telnetelj** PC1-ről R1 G0/0 interfészére:
   - Kapcsold be a nem használt G0/1 interfészt.
   - Miért nem jelenik meg syslog üzenet?
   - Kapcsold be a VTY-naplózást az aktuális munkamenetre. (Packet Tracerben nincs `logging monitor` parancs, de alapból be van kapcsolva.)
3. Kapcsold be a naplózást a **bufferbe**, **8192 bájtos** mérettel.
4. Kapcsold be a naplózást az **SRV1** syslog szerverre, **debugging** szinttel.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Konzol

PC2 → *Desktop → Terminal → OK*, majd jelentkezz be (jeremy/ccna, `enable` → ccna).

```text
R1(config)# interface g0/0
R1(config-if)# shutdown
%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
R1(config-if)# no shutdown
%LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to up
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up
```

A severity a `%FACILITY-SEVERITY-MNEMONIC` formátum középső száma:
- **5 = Notification** (LINK-5, LINEPROTO-5)
- **3 = Error** (LINK-3-UPDOWN)

```text
R1(config)# service timestamps log datetime msec
```

### 2. Telnet

```text
PC1> telnet 192.168.1.1
Username: jeremy
Password: ccna
R1> enable
R1# configure terminal
R1(config)# interface g0/1
R1(config-if)# no shutdown
```

Alapértelmezés szerint a syslog üzenetek csak a **konzolra** mennek, VTY-ra (Telnet/SSH) nem. Bekapcsolás az aktuális munkamenetre:

```text
R1# terminal monitor
```

> A `terminal monitor` csak az **aktuális** sessionre érvényes, újracsatlakozás után újra ki kell adni. Valós eszközön a `logging monitor <szint>` határozza meg a VTY-naplózás szintjét.

### 3. Logging buffer

```text
R1(config)# logging buffered 8192
R1# show logging
```

### 4. Syslog szerver

```text
R1(config)# logging 192.168.1.100
R1(config)# logging trap debugging
```

SRV1 → *Services → SYSLOG*: a szolgáltatás legyen **On**. Állítsd le/kapcsold vissza G0/1-et, és nézd meg az üzeneteket a szerveren.

> A `logging trap 7` (debugging) azt jelenti, hogy a 0–7 szintű, vagyis **minden** üzenet a szerverre megy.

</details>

---

## Ellenőrzés

```text
R1# show logging
R1# show running-config | include logging|timestamps
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Telneten nincs syslog üzenet | `terminal monitor` kiadva? |
| A szerveren nincs üzenet | `logging <IP>` és `logging trap`, a SYSLOG szolgáltatás be van kapcsolva? |

---

## Mit tanultam?

- Syslog formátum: `seq: timestamp: %FACILITY-SEVERITY-MNEMONIC: description`.
- Severity szintek: 0 Emergency, 1 Alert, 2 Critical, 3 Error, 4 Warning, 5 Notice, 6 Informational, 7 Debugging („**E**very **A**wesome **C**isco **E**ngineer **W**ill **N**eed **I**ce cream **D**aily”).
- Célok: console, **terminal monitor** (VTY), **buffer**, külső **syslog szerver** (UDP 514).
- `logging synchronous` a konzolon: a logüzenet nem tördeli szét a gépelt parancsot.

> **Saját jegyzet:** milyen üzenetek jelentek meg SRV1-en?

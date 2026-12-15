# Day 43 Lab – FTP & TFTP (fájlátvitel, IOS frissítés)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 43 – FTP & TFTP](../README.md) |
| **Lab fájl** | [`Day43_Lab_FTP_TFTP.pkt`](Day43_Lab_FTP_TFTP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | IP-címzés és routing beállítása, majd egy új IOS image letöltése **TFTP**-vel és **FTP**-vel, az IOS frissítése és a régi fájl törlése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day43_Lab_FTP_TFTP.pkt`.
3. Az eszközökön **semmilyen IP-cím nincs** beállítva. SRV1-en fut a TFTP és az FTP szolgáltatás (FTP felhasználó: **jeremy / ccna**).

---

## Topológia

```mermaid
flowchart LR
    SRV1["SRV1<br/>10.0.0.1<br/>TFTP + FTP"] --- SW1["SW1"] -- "10.0.0.0/24" --- R1["R1<br/>G0/1 .254"]
    R1 -- "G0/0 .1 ↔ G0/0 .2<br/>192.168.12.0/30" --- R2["R2"]
```

| Eszköz | Interfész | IP |
|---|---|---|
| SRV1 | F0 | 10.0.0.1/24, gateway 10.0.0.254 |
| R1 | G0/1 / G0/0 | 10.0.0.254/24 / 192.168.12.1/30 |
| R2 | G0/0 | 192.168.12.2/30 |

---

## Feladat

1. Állítsd be a megfelelő IP-címeket minden eszközön. Állíts be routingot a teljes elérhetőséghez.
2. Tölts le **TFTP**-vel R1-re SRV1-ről ezt a fájlt: `c2900-universalk9-mz.SPA.155-3.M4a.bin`
3. Frissítsd R1 IOS-ét, majd töröld a régi fájlt a flashből.
4. Tölts le **FTP**-vel R2-re SRV1-ről ugyanezt a fájlt (FTP felhasználó: **jeremy**, jelszó: **ccna**). **Az átvitel kb. egy percig tarthat.**
5. Frissítsd R2 IOS-ét, majd töröld a régi fájlt a flashből.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. IP-címek és routing

SRV1 → *Desktop → IP Configuration:* 10.0.0.1 / 255.255.255.0, gateway 10.0.0.254

```text
R1(config)# interface g0/1
R1(config-if)# ip address 10.0.0.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# interface g0/0
R1(config-if)# ip address 192.168.12.1 255.255.255.252
R1(config-if)# no shutdown

R2(config)# interface g0/0
R2(config-if)# ip address 192.168.12.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# ip route 10.0.0.0 255.255.255.0 192.168.12.1
```

(R1-nek mindkét hálózat közvetlenül csatlakozik, neki nem kell route.)

### 2. TFTP R1-re

```text
R1# show flash
   c2900-universalk9-mz.SPA.151-4.M4.bin      ← a jelenlegi IOS
R1# copy tftp: flash:
Address or name of remote host []? 10.0.0.1
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Destination filename [c2900-universalk9-mz.SPA.155-3.M4a.bin]? <Enter>
```

### 3. R1 frissítése

```text
R1(config)# boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
R1# copy running-config startup-config
R1# reload
R1# show version              ← Version 15.5(3)M4a
R1# delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
```

> A `boot system` nélkül a router a flash **első** használható image-ével indulna.

### 4. FTP R2-re

Az FTP-hez felhasználónév és jelszó kell, ezt a routeren előre meg kell adni:

```text
R2(config)# ip ftp username jeremy
R2(config)# ip ftp password ccna
R2# copy ftp: flash:
Address or name of remote host []? 10.0.0.1
Source filename []? c2900-universalk9-mz.SPA.155-3.M4a.bin
Destination filename [...]? <Enter>
```

### 5. R2 frissítése

```text
R2(config)# boot system flash:c2900-universalk9-mz.SPA.155-3.M4a.bin
R2# copy running-config startup-config
R2# reload
R2# show version
R2# delete flash:c2900-universalk9-mz.SPA.151-4.M4.bin
```

</details>

---

## Ellenőrzés

```text
R1# show flash
R1# show version | include Version|image
R2# show boot
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| „Timed out” a másolásnál | Eléri a router a szervert? `ping 10.0.0.1` |
| FTP hitelesítési hiba | `ip ftp username` / `ip ftp password`; SRV1 *Services → FTP* felhasználói |
| Reload után a régi IOS indul | `boot system` beállítva és **elmentve**? |

---

## Mit tanultam?

- **TFTP**: UDP 69, nincs hitelesítés, egyszerű; **FTP**: TCP 20/21, felhasználónév/jelszó.
- `copy tftp: flash:` / `copy ftp: flash:`; FTP-hez `ip ftp username/password`.
- IOS frissítés: másolás → `boot system` → mentés → `reload` → ellenőrzés → régi image törlése.

> **Saját jegyzet:** mennyi ideig tartott az FTP-s átvitel a TFTP-hez képest?

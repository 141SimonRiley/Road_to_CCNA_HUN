# Day 4 Lab – Basic Device Security (Alapvető eszközvédelem)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 4 – Intro to the CLI](../README.md) |
| **Lab fájl** | [`Day04_Lab_Basic_Device_Security.pkt`](Day04_Lab_Basic_Device_Security.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 20 perc |
| **Cél** | Navigálás a CLI-módok között, hostname beállítása, `enable password` és `enable secret` konfigurálása, jelszótitkosítás, a konfiguráció mentése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day04_Lab_Basic_Device_Security.pkt`.
3. A routert és a switchet a **CLI** fülön konfigurálod: kattints az eszközre → **CLI** fül. Ez olyan, mintha konzolkábellel csatlakoznál rá.
4. **Oldd meg a feladatot önállóan**, a megoldást csak utána nyisd le.
5. **Mentsd el** a megoldásodat külön néven (pl. `Day04_Lab_megoldas.pkt`).

---

## Topológia

```mermaid
flowchart TB
    R1["Router (2911)<br/>→ R1"] -- "G0/0 – G0/1" --- SW1["Switch (2960)<br/>→ SW1"]
    SW1 -- "F0/3" --- PC1["PC1"]
    SW1 -- "F0/1" --- PC2["PC2"]
    SW1 -- "F0/2" --- PC3["PC3"]
```

Mindkét eszköz gyári alapállapotban van (hostname: `Router`, illetve `Switch`, nincs jelszó).

---

## Feladat

Mindent **mindkét eszközön** (router és switch) végezz el.

1. Állítsd be a hostname-et: **R1**, illetve **SW1**. *(A `hostname` parancs globális konfigurációs módban.)*
2. Állíts be **titkosítatlan** enable jelszót: **`CCNA`**.
3. Lépj vissza User EXEC módba, és **teszteld** a jelszót.
4. Nézd meg a jelszót a **running-configban**.
5. Gondoskodj róla, hogy a jelenlegi és **minden jövőbeli** jelszó **titkosítva** legyen.
6. Nézd meg újra a jelszót a running-configban.
7. Állíts be egy **biztonságosabb, titkosított** enable jelszót: **`Cisco`**.
8. Lépj vissza User EXEC módba, majd újra Privileged EXEC-be. **Melyik jelszót kell használnod?**
9. Nézd meg a jelszavakat a running-configban.
   - Milyen **típusszámú** titkosítást használ a titkosított `enable password`?
   - Milyen típusszámút az `enable secret`?
10. **Mentsd** a running-configot a startup-configba.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Parancsok (router, a switchen ugyanígy, `SW1` hostname-mel)

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1                          ← 1.
R1(config)# enable password CCNA                     ← 2.
R1(config)# end
R1# disable                                          ← 3. (vagy: exit, majd Enter)
R1> enable
Password: CCNA
R1# show running-config                              ← 4.
...
enable password CCNA
...
R1# configure terminal
R1(config)# service password-encryption              ← 5.
R1(config)# do show running-config                   ← 6.
...
service password-encryption
...
enable password 7 <titkosított szöveg>
...
R1(config)# enable secret Cisco                      ← 7.
R1(config)# end
R1# disable                                          ← 8.
R1> enable
Password: Cisco
R1# show running-config                              ← 9.
...
enable secret 5 $1$...
enable password 7 ...
...
R1# copy running-config startup-config               ← 10.
Destination filename [startup-config]?
Building configuration...
[OK]
```

### Válaszok

| Kérdés | Válasz |
|---|---|
| 4. Hogyan látszik a jelszó? | **Nyílt szövegként**: `enable password CCNA` |
| 6. És a `service password-encryption` után? | `enable password 7 …` – **type 7**, egy gyenge, visszafejthető titkosítás |
| 8. Melyik jelszó kell? | **`Cisco`** – ha `enable secret` is be van állítva, **az az érvényes**, az `enable password` figyelmen kívül marad |
| 9. Titkosítási típusok | `enable password` → **7**, `enable secret` → **5** (MD5 hash) |

> **Megjegyzés:** az újabb IOS-verziók az `enable secret`-et alapból **type 9** (scrypt) vagy **type 8** hash-sel tárolják, a Packet Tracer **type 5**-öt mutat. A vizsgán a 7-es és az 5-ös típust kell tudni.

### Rövidített formák

```text
en              = enable
conf t          = configure terminal
sh run          = show running-config
wr              = write memory
copy run start  = copy running-config startup-config
```

</details>

---

## Ellenőrzés

```text
R1# show running-config | include hostname|enable|service password
hostname R1
service password-encryption
enable secret 5 $1$...
enable password 7 ...
```

- A prompt `R1>` / `SW1>` lett.
- User EXEC-ből a `Cisco` jelszóval jutsz Privileged EXEC-be, a `CCNA`-val **nem**.
- `show startup-config` ugyanazt mutatja, mint a running-config (mentés sikeres).

> Packet Tracerben a `| include` szűrő nem minden verzióban működik. Ha hibát ad, simán `show running-config` és görgess.

---

## Mit tanultam?

- `>` User EXEC, `#` Privileged EXEC, `(config)#` Global Configuration.
- Az `enable password` nyílt szöveg, a `service password-encryption` csak gyenge **type 7**-et ad.
- Az **`enable secret`** hash-elt (**type 5**), és **elsőbbséget élvez** az `enable password`-del szemben.
- Mentés nélkül újraindításkor **minden beállítás elveszik**.

> **Saját jegyzet:** ide írd, mit rontottál el elsőre (pl. melyik módban próbáltad kiadni a parancsot).

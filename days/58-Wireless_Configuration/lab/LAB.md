# Day 58 Lab – Wireless LANs (WLC és WLAN beállítása)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 58 – Wireless Configuration](../README.md) |
| **Lab fájl** | [`Day58_Lab_Wireless_LANs.pkt`](Day58_Lab_Wireless_LANs.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 35–45 perc |
| **Cél** | A WLC **GUI** elérése HTTPS-sel, dinamikus interfészek és **WPA2-PSK** WLAN-ok létrehozása, majd egy vezeték nélküli kliens csatlakoztatása egy lightweight AP-n keresztül. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day58_Lab_Wireless_LANs.pkt`.
3. SW1 (3650) be van állítva: VLAN-ok, SVI-k, DHCP poolok (option 43 a WLC címével), trunk a WLC felé, access portok az AP-k felé. A WLC menedzsment címe **172.16.1.10**.

---

## Topológia

```mermaid
flowchart TB
    WLC["WLC1 (3504)<br/>mgmt 172.16.1.10"] -- "G1 ↔ G1/0/1<br/>trunk (native VLAN 10)<br/>VLAN 10, 100, 200" --- SW1["SW1 (3650)<br/>SVI-k + DHCP"]
    SW1 -- "G1/0/2 access VLAN 10" --- AP1["AP1 (LAP)"]
    SW1 -- "G1/0/3 access VLAN 10" --- AP2["AP2 (LAP)"]
    SW1 -- "G1/0/4" --- PC1["PC1"]
    AP1 -. "SSID Internal / Guest" .- CL["Vezeték nélküli kliens"]
```

| VLAN | Szerep | Alhálózat | SSID | Gateway (SW1 SVI) |
|---|---|---|---|---|
| 10 | Management | 172.16.1.0/24 | – | 172.16.1.1 |
| 100 | Internal | 10.0.0.0/24 | **Internal** | 10.0.0.1 |
| 200 | Guest | 10.1.0.0/24 | **Guest** | 10.1.0.1 |

---

## Feladat

1. Nyisd meg PC1 webböngészőjében a **WLC1 GUI**-ját. Felhasználó: **admin**, jelszó: **Cisco123**. Csak **HTTPS** működik.
2. Ismerkedj a WLC GUI-val. Milyen információk láthatók az egyes füleken? Mi a hálózat jelenlegi állapota?
3. Hozz létre **dinamikus interfészeket** az Internal és a Guest WLAN-hoz.
4. Hozd létre az **Internal** és a **Guest** WLAN-t **WPA2 + PSK** védelemmel.
5. Adj hozzá egy vezeték nélküli klienst a hálózathoz, és csatlakoztasd egy AP-hoz.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. GUI elérése

PC1-nek DHCP-vel kell címet kapnia a VLAN 10-ből (*IP Configuration → DHCP*). Ezután *Desktop → Web Browser*:

```text
https://172.16.1.10
```

Belépés: admin / Cisco123.

### 2. A GUI felépítése

| Fül | Tartalom |
|---|---|
| **Monitor** | Összefoglaló: AP-k, kliensek, rádiók állapota, statisztikák |
| **WLANs** | WLAN-ok (SSID-k) létrehozása és szerkesztése |
| **Controller** | Általános beállítások, **Interfaces**, portok, NTP |
| **Wireless** | AP-k listája, rádiók (802.11a/n/ac, 802.11b/g/n), RRM |
| **Security** | AAA (RADIUS/TACACS+), helyi felhasználók, ACL-ek |
| **Management** | HTTP/HTTPS, SNMP, Syslog, Telnet/SSH |

A **Wireless → All APs** alatt látszik, hogy az AP1 és AP2 **csatlakozott** a WLC-hez (CAPWAP), mert a DHCP option 43-ból megtudták a WLC címét.

### 3. Dinamikus interfészek

*Controller → Interfaces → New...*

| Interfész | VLAN | IP | Netmask | Gateway | Primary DHCP |
|---|---|---|---|---|---|
| **Internal** | 100 | 10.0.0.10 | 255.255.255.0 | 10.0.0.1 | 10.0.0.1 |
| **Guest** | 200 | 10.1.0.10 | 255.255.255.0 | 10.1.0.1 | 10.1.0.1 |

Port number: **1** (a WLC G1 portja). Az .1–.10 címek ki vannak zárva a DHCP poolokból, így a .10 szabadon használható.

> A **dynamic interface** köti össze a WLAN-t egy VLAN-nal: az erre a WLAN-ra csatlakozó kliensek forgalma ebbe a VLAN-ba kerül.

### 4. WLAN-ok

*WLANs → Create New → Go*

**Internal:**
- **General:** Profile Name és SSID: `Internal`, Status: **Enabled**, Interface: **internal**
- **Security → Layer 2:** WPA+WPA2, **WPA2 Policy**, encryption **AES**, Auth Key Mgmt: **PSK**, PSK formátum ASCII, jelszó pl. `cisco123internal`
- **Apply**

**Guest:** ugyanígy, SSID `Guest`, Interface: **guest**, saját PSK.

> Az új WLAN alapból **Disabled**: ne felejtsd el engedélyezni!
> Éles hálózatban az Internal WLAN-hoz **WPA2/WPA3-Enterprise** (802.1X, RADIUS) való, a PSK a vendéghálózathoz elfogadható.

### 5. Vezeték nélküli kliens

1. Húzz be egy **Laptop**-ot (vagy Smartphone-t).
2. Laptop esetén: kapcsold ki, *Physical* fül, vedd ki a vezetékes kártyát, tedd be a **WPC300N** wireless kártyát, majd kapcsold vissza.
3. *Desktop → PC Wireless → Connect*: válaszd az **Internal** SSID-t, add meg a PSK-t → Connect.
4. A kliens DHCP-vel **10.0.0.11**-es körüli címet kap (VLAN 100).

```text
WLC GUI: Monitor → Clients      ← látszik a kliens, az AP és a WLAN
Laptop> ping 10.0.0.1
```

</details>

---

## Ellenőrzés

| Mit nézel | Hol |
|---|---|
| Csatlakozott AP-k | *Wireless → All APs* |
| WLAN-ok állapota | *WLANs* (Enabled?) |
| Kliensek | *Monitor → Clients* |
| Interfészek | *Controller → Interfaces* |

| Hibajelenség | Ellenőrző lépés |
|---|---|
| A GUI nem jön be | HTTPS-t használtál? PC1-nek van címe a VLAN 10-ből? |
| A kliens nem kap IP-t | A dynamic interface jó VLAN-ra mutat? Megadtad a DHCP szervert? |
| Nem látszik az SSID | A WLAN **Enabled**? |

---

## Mit tanultam?

- A WLC GUI: Monitor, WLANs, Controller, Wireless, Security, Management.
- **Dynamic interface** = WLAN ↔ VLAN összerendelés.
- WLAN: SSID + interface + security (WPA2/WPA3, PSK vagy 802.1X); létrehozáskor alapból kikapcsolt.
- A lightweight AP-k CAPWAP-pal csatlakoznak a WLC-hez; a WLC címét pl. **DHCP option 43**-ból tudják meg.

> **Saját jegyzet:** milyen IP-t kapott a vezeték nélküli kliens, és melyik AP-hoz csatlakozott?

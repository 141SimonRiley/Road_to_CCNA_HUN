# Day 42 Lab – SSH (biztonságos távoli elérés)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 42 – SSH](../README.md) |
| **Lab fájl** | [`Day42_Lab_SSH.pkt`](Day42_Lab_SSH.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | Egy új switch alapbeállítása konzolról (hostname, jelszavak, SVI, default gateway), a konzol védelme, majd **SSH** hozzáférés beállítása, egyetlen PC-re korlátozva. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day42_Lab_SSH.pkt`.
3. **SW2** újonnan került a hálózatba, és még nincs konfigurálva. Laptop1-et egy **konzolkábellel** (Connections → világoskék Console) neked kell SW2 konzolportjához kötnöd.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.1"] --- SW1["SW1<br/>SVI .253"] --- R1["R1<br/>G0/1 .254"]
    R1 -- "G0/0 .1 ↔ G0/0 .2<br/>10.0.0.0/30" --- R2["R2<br/>G0/1 .254"]
    R2 -- "192.168.2.0/24" --- SW2["SW2<br/>SVI .253"]
    LT["Laptop1"] -. "konzol" .- SW2
```

---

## Feladat

1. Kösd Laptop1-et **SW2 konzolportjához**, és állítsd be:

| Beállítás | Érték |
|---|---|
| Hostname | SW2 |
| Enable secret | ccna |
| Username / jelszó | jeremy / ccna |
| VLAN1 SVI | 192.168.2.253/24 |
| Default gateway | R2 (192.168.2.254) |

2. Állítsd be a **konzolvonal** biztonságát:
   - Authentication: helyi felhasználó
   - Exec timeout: 5 perc
3. Állítsd be SW2-n a távoli elérést **SSH**-val:

| Beállítás | Érték |
|---|---|
| Domain name | jeremysitlab.com |
| RSA kulcsméret | 2048 bit |
| Authentication | helyi felhasználó |
| Exec timeout | 5 perc |
| Protokoll | **csak SSH** |
| Hozzáférés | **csak PC1** |

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Alapbeállítások

Laptop1 → *Desktop → Terminal → OK*

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2
SW2(config)# enable secret ccna
SW2(config)# username jeremy secret ccna
SW2(config)# interface vlan 1
SW2(config-if)# ip address 192.168.2.253 255.255.255.0
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip default-gateway 192.168.2.254
```

> Egy L2 switch az `ip default-gateway`-t használja a saját (menedzsment) forgalmához, mert nem routol.

### 2. Konzol

```text
SW2(config)# line console 0
SW2(config-line)# login local
SW2(config-line)# exec-timeout 5 0
```

### 3. SSH

```text
SW2(config)# ip domain-name jeremysitlab.com
SW2(config)# crypto key generate rsa
How many bits in the modulus [512]: 2048
SW2(config)# ip ssh version 2

SW2(config)# access-list 1 permit host 192.168.1.1
SW2(config)# line vty 0 15
SW2(config-line)# login local
SW2(config-line)# exec-timeout 5 0
SW2(config-line)# transport input ssh
SW2(config-line)# access-class 1 in
```

> Az RSA kulcs generálásához **hostname** (nem az alapértelmezett „Switch”) és **domain name** kell; a kulcs neve `SW2.jeremysitlab.com` lesz.
> Az `ip ssh version 2` csak legalább 768 bites kulcs esetén használható.
> A VTY vonalakra az **`access-class`** paranccsal kerül ACL (nem `access-group`-pal).

### Teszt

```text
PC1> ssh -l jeremy 192.168.2.253
Password: ccna
SW2>
```

Más eszközről (pl. R1-ről) a kapcsolatot el kell utasítania, és Telnettel PC1-ről sem szabad működnie.

</details>

---

## Ellenőrzés

```text
SW2# show ip ssh
SW2# show ssh
SW2# show running-config | section line vty
SW2# show access-lists
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| „Connection refused” PC1-ről | Van RSA kulcs (`show ip ssh`)? Elérhető az SVI (`ping 192.168.2.253`)? |
| PC1 sem éri el | Default gateway SW2-n? ACL-ben a jó cím? |

---

## Mit tanultam?

- SSH lépései: hostname + domain name → `crypto key generate rsa` → `ip ssh version 2` → VTY: `login local`, `transport input ssh`.
- `access-class` korlátozza, honnan lehet belépni a VTY-ra.
- `exec-timeout perc másodperc` – inaktivitás után kiléptet.
- L2 switchen `ip default-gateway` kell a távoli eléréshez.

> **Saját jegyzet:** mi történt, amikor R1-ről próbáltál SSH-zni?

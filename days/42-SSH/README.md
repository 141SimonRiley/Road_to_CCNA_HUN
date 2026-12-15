# Day 42 – SSH (Biztonságos távoli elérés)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 42 |
| **Témakör** | Security Fundamentals / IP Services – Console, Telnet, SSH |
| **Forrás** | [Day 42 – SSH](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A konzolport védelme (`login`, `login local`), a Layer 2 switch menedzsment IP-címének beállítása, a Telnet és az SSH működésének és beállításának ismerete (RSA kulcs, SSHv2, VTY vonalak, ACL-lel korlátozás). |

> **Videó fejezetei:** Introduction · Things we'll cover · Console port security – 'login' · Console port security – 'login local' · L2 Switch Management IP · Telnet · Telnet configuration · SSH · SSH configuration – SSH support · SSH configuration – RSA keys · SSH configuration – VTY lines · SSH configuration summary · Command summary · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 42 Lab – SSH (biztonságos távoli elérés)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Console Port Security – A konzolport védelme](#1-console-port-security--a-konzolport-védelme)
2. [L2 Switch Management IP – Switch menedzsment IP](#2-l2-switch-management-ip--switch-menedzsment-ip)
3. [Telnet – Telnet és beállítása](#3-telnet--telnet-és-beállítása)
4. [SSH – Secure Shell](#4-ssh--secure-shell)
5. [SSH Configuration – Az SSH beállítása lépésről lépésre](#5-ssh-configuration--az-ssh-beállítása-lépésről-lépésre)
6. [Command Summary – Parancsösszefoglaló](#6-command-summary--parancsösszefoglaló)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – Menedzsment-hozzáférés](#8-network-engineer-szempont--menedzsment-hozzáférés)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Console Port Security – A konzolport védelme

Alapból a konzolportra bárki jelszó nélkül csatlakozhat. Két módszer:

**`login` – csak jelszó:**

```text
R1(config)# line console 0
R1(config-line)# password ccna
R1(config-line)# login
```

**`login local` – felhasználónév + jelszó (a helyi felhasználói adatbázisból):**

```text
R1(config)# username jeremy secret ccna
R1(config)# line console 0
R1(config-line)# login local
R1(config-line)# exec-timeout 5 30       ! 5 perc 30 mp tétlenség után kilépteti
```

> A `login local` mellett a line alatti `password` figyelmen kívül marad. Az `exec-timeout` alapértéke 10 perc.

---

## 2. L2 Switch Management IP – Switch menedzsment IP

Egy **Layer 2 switch** nem routol, de távoli eléréshez (Telnet/SSH, SNMP, Syslog) kell egy **IP-cím** – ezt egy **SVI**-n (Switch Virtual Interface) állítjuk be, és egy **default gateway**-t adunk meg.

```text
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.253 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.254
```

> L2 switchen nincs routing tábla – a gateway-t az `ip default-gateway` adja meg (nem `ip route`). Élesben a menedzsment ne a VLAN 1-ben legyen, hanem egy külön menedzsment VLAN-ban.

---

## 3. Telnet – Telnet és beállítása

- **Telnet** (Teletype Network): távoli CLI elérés, **TCP 23**.
- ⚠️ Mindent **titkosítatlanul** küld – a jelszó is lehallgatható (Wiresharkkal látható). Ma már nem használjuk.

```text
SW1(config)# enable secret ccna            ! nélküle Telnettel nem lehet privileged módba lépni
SW1(config)# username jeremy secret ccna
SW1(config)# access-list 1 permit host 192.168.2.1
SW1(config)# line vty 0 15                 ! 16 virtuális terminál vonal
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# transport input telnet   ! telnet | ssh | all | none
SW1(config-line)# access-class 1 in        ! csak az ACL 1 által engedett hosztok
```

> A VTY vonalakra az ACL-t **`access-class`**-szal alkalmazzuk (interfészen `ip access-group`). Régebbi switcheken csak `line vty 0 4` volt.

---

## 4. SSH – Secure Shell

- **SSH** (Secure Shell): titkosított, hitelesített távoli CLI elérés, **TCP 22**.
- **SSHv1** elavult, **SSHv2**-t használjunk.
- Az IOS-nek **K9** (kriptográfiát tartalmazó) image kell hozzá.

```text
SW1# show version
... C2960-LANBASEK9-M ...         ← K9 = támogatja az SSH-t
SW1# show ip ssh
SSH Enabled - version 1.99        ← 1.99 = v1 és v2 is engedélyezett
```

| | Telnet | SSH |
|---|---|---|
| Port | TCP 23 | TCP **22** |
| Titkosítás | ❌ | ✅ |
| Javasolt | Nem | **Igen (v2)** |

---

## 5. SSH Configuration – Az SSH beállítása lépésről lépésre

```text
! 1. Hostname és domain név (az RSA kulcs nevéhez – FQDN)
SW1(config)# hostname SW1
SW1(config)# ip domain name jeremysitlab.com

! 2. RSA kulcspár generálása (min. 768 bit kell az SSHv2-hez, ajánlott 2048)
SW1(config)# crypto key generate rsa
How many bits in the modulus [512]: 2048
! vagy egy sorban:
SW1(config)# crypto key generate rsa modulus 2048

! 3. Csak SSHv2
SW1(config)# ip ssh version 2

! 4. Felhasználó, enable secret
SW1(config)# username jeremy secret ccna
SW1(config)# enable secret ccna

! 5. VTY vonalak
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# transport input ssh
SW1(config-line)# access-class 1 in
```

```text
PC> ssh -l jeremy 192.168.1.253        ! vagy: ssh jeremy@192.168.1.253
```

> Az SSH **`login local`**-t igényel (felhasználónév kell), a sima `login` + `password` nem elég.

```mermaid
flowchart LR
    A["hostname +<br/>ip domain name"] --> B["crypto key generate rsa<br/>(≥ 768 bit)"]
    B --> C["ip ssh version 2"]
    C --> D["username + enable secret"]
    D --> E["line vty 0 15:<br/>login local,<br/>transport input ssh,<br/>access-class"]
```

---

## 6. Command Summary – Parancsösszefoglaló

| Parancs | Feladat |
|---|---|
| `line console 0` → `password` + `login` | Konzol jelszó |
| `username X secret Y` + `login local` | Helyi felhasználó |
| `exec-timeout <perc> <mp>` | Tétlenségi időkorlát |
| `interface vlan 1` + `ip address` + `ip default-gateway` | L2 switch menedzsment IP |
| `ip domain name` | Domain (az RSA-hoz) |
| `crypto key generate rsa [modulus N]` | RSA kulcs |
| `ip ssh version 2` | Csak SSHv2 |
| `transport input ssh` | Csak SSH a VTY-on |
| `access-class <acl> in` | ACL a VTY vonalakon |
| `show ip ssh`, `show ssh` | Ellenőrzés |

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Mi a különbség a `login` és a `login local` között?

<details><summary>Megoldás</summary>

`login`: csak a line alatt beállított **jelszót** kéri. `login local`: **felhasználónév + jelszó** a helyi `username` adatbázisból.

</details>

### Quiz 2

Hogyan érhető el távolról egy L2 switch, és mi kell hozzá még a menedzsment IP-n kívül, ha más hálózatból kapcsolódunk?

<details><summary>Megoldás</summary>

SVI-n beállított IP-címmel (`interface vlan X`), és **`ip default-gateway`** kell a más hálózatból jövő forgalom megválaszolásához.

</details>

### Quiz 3

Miért nem lehet RSA kulcsot generálni egy frissen kicsomagolt switchen?

<details><summary>Megoldás</summary>

Kell egy nem alapértelmezett **hostname** és egy **`ip domain name`** – ezekből képzi a kulcs nevét.

</details>

### Quiz 4

Melyik paranccsal engedélyezed a VTY vonalakon **csak** az SSH-t?

<details><summary>Megoldás</summary>

`transport input ssh`

</details>

### Quiz 5

A VTY vonalakat a 10.0.0.0/24 hálózatra akarod korlátozni. Mely parancsok kellenek?

<details><summary>Megoldás</summary>

```text
access-list 5 permit 10.0.0.0 0.0.0.255
line vty 0 15
 access-class 5 in
```

</details>

---

## 8. Network Engineer szempont – Menedzsment-hozzáférés

- Telnet **soha** éles hálózatban – minden eszközön `transport input ssh`.
- A menedzsment hozzáférést **ACL**-lel korlátozd egy jump hostra / menedzsment hálózatra.
- Nagyobb hálózatban a felhasználókat ne helyben, hanem **AAA**-val (RADIUS/TACACS+, Day 48) kezeld – így egy ember kilépésekor egy helyen tiltod le.
- A `login block-for 120 attempts 5 within 60` lassítja a jelszópróbálgatást.

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Konzol | `password` + `login`, vagy `username` + `login local`; `exec-timeout` |
| L2 switch IP | SVI + `ip default-gateway` |
| Telnet | TCP **23**, titkosítatlan |
| SSH | TCP **22**, titkosított; **SSHv2**; K9 image |
| SSH lépései | hostname, `ip domain name`, `crypto key generate rsa` (≥768), `ip ssh version 2`, `username`, VTY: `login local` + `transport input ssh` |
| VTY ACL | `access-class <acl> in` |

### Legfontosabb megjegyzendő ismeretek

- Az SSH-hoz **domain név + RSA kulcs** kell, az SSHv2-höz legalább **768 bit**.
- VTY: **`login local`**, **`transport input ssh`**, **`access-class`**.
- Az L2 switch a **`ip default-gateway`**-t használja.

> **Kapcsolódó későbbi tananyag:** Day 43 – FTP/TFTP · Day 48 – Security Fundamentals (AAA) · Day 34 – Standard ACLs.

> 🧪 **Gyakorold:** [Day 42 Lab – SSH (biztonságos távoli elérés)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik porton működik az SSH?
- A) TCP 21
- B) TCP 22
- C) TCP 23
- D) UDP 22

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik parancs **nem** szükséges az SSH beállításához?
- A) `ip domain name`
- B) `crypto key generate rsa`
- C) `ip default-gateway`
- D) `login local` a VTY vonalakon

<details><summary>Megoldás</summary>

**C)** – csak L2 switch távoli eléréséhez kell más hálózatból, magához az SSH-hoz nem.

</details>

**3.** Melyik paranccsal alkalmazunk ACL-t a VTY vonalakra?
- A) `ip access-group 1 in`
- B) `access-class 1 in`
- C) `access-list 1 vty`
- D) `transport access 1`

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Minimum hány bites RSA kulcs kell az SSHv2-höz?
- A) 512
- B) 768
- C) 1024
- D) 4096

<details><summary>Megoldás</summary>

**B) 768.**

</details>

**5.** Miért nem javasolt a Telnet?
- A) Túl lassú
- B) Csak IPv6-on működik
- C) Mindent, a jelszavakat is titkosítatlanul küldi
- D) Csak konzolon használható

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

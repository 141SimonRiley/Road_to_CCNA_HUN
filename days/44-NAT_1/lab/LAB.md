# Day 44 Lab – Static NAT (statikus címfordítás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 44 – NAT (Part 1)](../README.md) |
| **Lab fájl** | [`Day44_Lab_Static_NAT.pkt`](Day44_Lab_Static_NAT.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–30 perc |
| **Cél** | **Static NAT** beállítása (inside/outside interfészek, egy-az-egyben címleképezés), és a NAT tábla vizsgálata. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day44_Lab_Static_NAT.pkt`.
3. Az IP-címek és a default route be vannak állítva. Az INTERNET router csak a **100.0.0.0/24** felé ismer visszautat.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 172.16.0.1"] --- SW1["SW1"]
    PC2["PC2 172.16.0.2"] --- SW1
    PC3["PC3 172.16.0.3"] --- SW1
    SW1 -- "inside<br/>172.16.0.0/24" --- R1["R1<br/>G0/1 .254"]
    R1 -- "outside<br/>G0/0 .1 ↔ .2<br/>203.0.113.0/30" --- INET["INTERNET<br/>google.com = Lo0 172.217.175.238"]
    INET --- DNS["8.8.8.8<br/>(DNS)"]
```

---

## Feladat

1. Pingeld a **8.8.8.8**-at PC1-ről. Működik?
2. Állíts be **static NAT**-ot R1-en.
   - Állítsd be a megfelelő inside/outside interfészeket.
   - Képezd le PC1, PC2 és PC3 IP-címét a **100.0.0.x/24** címekre.
3. Pingeld újra a 8.8.8.8-at PC1-ről. Most működik?
4. Pingeld a **google.com**-ot minden PC-ről, majd nézd meg R1 NAT fordításait.
5. Töröld a NAT fordításokat R1-en. Mely bejegyzések maradnak meg?

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Ping NAT nélkül

A ping **nem működik**. A kérés kijut (R1-nek van default route-ja), de a válasz a **172.16.0.1** privát címre menne, amelyre az INTERNET routernek nincs route-ja (privát címek nem routolhatók az interneten).

### 2. Static NAT

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# ip nat inside source static 172.16.0.1 100.0.0.1
R1(config)# ip nat inside source static 172.16.0.2 100.0.0.2
R1(config)# ip nat inside source static 172.16.0.3 100.0.0.3
```

### 3. Ping NAT-tal

Működik: a 8.8.8.8 a **100.0.0.1**-ről látja a kérést, és arra válaszol, az INTERNET router pedig tudja, hogy a 100.0.0.0/24 R1 felé van.

### 4. NAT tábla

```text
R1# show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
udp  100.0.0.1:1025    172.16.0.1:1025    8.8.8.8:53         8.8.8.8:53
icmp 100.0.0.1:1       172.16.0.1:1       172.217.175.238:1  172.217.175.238:1
---  100.0.0.1         172.16.0.1         ---                ---
---  100.0.0.2         172.16.0.2         ---                ---
---  100.0.0.3         172.16.0.3         ---                ---
```

Látszik a **DNS** lekérdezés (UDP 53) és az **ICMP** forgalom is.

| Fogalom | Itt |
|---|---|
| **Inside local** | A belső host valódi (privát) címe: 172.16.0.1 |
| **Inside global** | A belső host címe kívülről nézve: 100.0.0.1 |
| **Outside local / global** | A külső host címe (itt ugyanaz, mert nincs outside NAT) |

### 5. Fordítások törlése

```text
R1# clear ip nat translation *
R1# show ip nat translations
---  100.0.0.1         172.16.0.1         ---                ---
---  100.0.0.2         172.16.0.2         ---                ---
---  100.0.0.3         172.16.0.3         ---                ---
```

A **statikus** bejegyzések megmaradnak, csak a dinamikusan létrejött (protokoll/port alapú) bejegyzések törlődnek.

</details>

---

## Ellenőrzés

```text
R1# show ip nat translations
R1# show ip nat statistics
PC1> ping google.com
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Nincs fordítás | Rossz inside/outside interfész: `show ip nat statistics` |
| A ping nem megy | A belső címet képezted le a globálisra (és nem fordítva)? |

---

## Mit tanultam?

- NAT: privát címek fordítása publikusra, az IPv4 címhiány enyhítésére.
- **Static NAT**: egy-az-egyben, **állandó** leképezés; kívülről is kezdeményezhető kapcsolat.
- Inside local / inside global / outside local / outside global.
- `clear ip nat translation *` nem törli a statikus bejegyzéseket.

> **Saját jegyzet:** hány bejegyzés volt a NAT táblában a 4. lépés után?

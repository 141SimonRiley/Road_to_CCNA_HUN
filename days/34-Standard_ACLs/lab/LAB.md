# Day 34 Lab – Standard ACLs (standard hozzáférési listák)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 34 – Standard ACLs](../README.md) |
| **Lab fájl** | [`Day34_Lab_Standard_ACLs.pkt`](Day34_Lab_Standard_ACLs.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | OSPF beállítása, majd **standard numbered** (R1) és **standard named** (R2) ACL-ek írása négy hálózati szabályhoz, a megfelelő helyen (a célhoz közel). |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day34_Lab_Standard_ACLs.pkt`.
3. Az IP-címek be vannak állítva, a routing (OSPF) és az ACL-ek még nincsenek.

---

## Topológia

```mermaid
flowchart LR
    subgraph L1["172.16.1.0/24"]
        PC1["PC1 .1"]
        PC2["PC2 .2"]
    end
    subgraph L2["172.16.2.0/24"]
        PC3["PC3 .1"]
        PC4["PC4 .2"]
    end
    subgraph S1["192.168.1.0/24"]
        SRV1["SRV1 .100"]
    end
    subgraph S2["192.168.2.0/24"]
        SRV2["SRV2 .100"]
    end
    L1 -- "G0/0 .254" --- R1["R1"]
    L2 -- "G0/1 .254" --- R1
    R1 -- "S0/0/0 ↔ S0/0/0<br/>203.0.113.0/30" --- R2["R2"]
    R2 -- "G0/0 .254" --- S1
    R2 -- "G0/1 .254" --- S2
```

| Eszköz | Interfész | IP |
|---|---|---|
| R1 | G0/0 / G0/1 / S0/0/0 | 172.16.1.254/24 / 172.16.2.254/24 / 203.0.113.1/30 |
| R2 | G0/0 / G0/1 / S0/0/0 | 192.168.1.254/24 / 192.168.2.254/24 / 203.0.113.2/30 |

---

## Feladat

1. Állíts be **OSPF**-et R1-en és R2-n, hogy a PC-k és a szerverek mind elérjék egymást.
2. Írj **standard numbered** ACL-eket R1-en és **standard named** ACL-eket R2-n az alábbi szabályokhoz:
   - Csak **PC1 és PC3** érheti el a **192.168.1.0/24**-et.
   - A **172.16.2.0/24** hostjai nem érhetik el a **192.168.2.0/24**-et.
   - A **172.16.1.0/24** nem érheti el a **172.16.2.0/24**-et.
   - A **172.16.2.0/24** nem érheti el a **172.16.1.0/24**-et.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. OSPF

```text
R1(config)# router ospf 1
R1(config-router)# network 172.16.1.0 0.0.0.255 area 0
R1(config-router)# network 172.16.2.0 0.0.0.255 area 0
R1(config-router)# network 203.0.113.0 0.0.0.3 area 0
R1(config-router)# passive-interface g0/0
R1(config-router)# passive-interface g0/1

R2(config)# router ospf 1
R2(config-router)# network 192.168.1.0 0.0.0.255 area 0
R2(config-router)# network 192.168.2.0 0.0.0.255 area 0
R2(config-router)# network 203.0.113.0 0.0.0.3 area 0
R2(config-router)# passive-interface g0/0
R2(config-router)# passive-interface g0/1
```

Teszt: minden PC pingeli mindkét szervert és egymást.

### 2. ACL-ek

A **standard ACL** csak a **forráscímet** vizsgálja, ezért a **célhoz minél közelebb**, kimenő irányban kell alkalmazni.

**R1 – numbered ACL-ek** (a 172.16.x.0 LAN-ok védelme egymástól):

```text
! 172.16.2.0/24 nem érheti el 172.16.1.0/24-et → R1 G0/0 out
R1(config)# access-list 1 deny 172.16.2.0 0.0.0.255
R1(config)# access-list 1 permit any
R1(config)# interface g0/0
R1(config-if)# ip access-group 1 out

! 172.16.1.0/24 nem érheti el 172.16.2.0/24-et → R1 G0/1 out
R1(config)# access-list 2 deny 172.16.1.0 0.0.0.255
R1(config)# access-list 2 permit any
R1(config)# interface g0/1
R1(config-if)# ip access-group 2 out
```

**R2 – named ACL-ek** (a szerver LAN-ok védelme):

```text
! Csak PC1 és PC3 érheti el 192.168.1.0/24-et → R2 G0/0 out
R2(config)# ip access-list standard TO_192.168.1.0
R2(config-std-nacl)# permit host 172.16.1.1
R2(config-std-nacl)# permit host 172.16.2.1
R2(config-std-nacl)# deny any
R2(config)# interface g0/0
R2(config-if)# ip access-group TO_192.168.1.0 out

! 172.16.2.0/24 nem érheti el 192.168.2.0/24-et → R2 G0/1 out
R2(config)# ip access-list standard TO_192.168.2.0
R2(config-std-nacl)# deny 172.16.2.0 0.0.0.255
R2(config-std-nacl)# permit any
R2(config)# interface g0/1
R2(config-if)# ip access-group TO_192.168.2.0 out
```

> A `deny any` a végén nem kötelező (az **implicit deny** úgyis ott van), de így látszik a szándék, és a találatszámláló is működik rajta.
> A kimenő ACL a **router saját** forgalmát (pl. OSPF hello) nem szűri, ezért az OSPF szomszédság megmarad.

### Tesztek

| Forrás → Cél | Elvárt |
|---|---|
| PC1 → SRV1 | ✅ |
| PC2 → SRV1 | ❌ |
| PC3 → SRV1 | ✅ |
| PC4 → SRV1 | ❌ |
| PC3 / PC4 → SRV2 | ❌ |
| PC1 / PC2 → SRV2 | ✅ |
| PC1 ↔ PC3 | ❌ |

</details>

---

## Ellenőrzés

```text
R1# show access-lists
R2# show ip access-lists
R1# show ip interface g0/0 | include access list
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Minden forgalom blokkolva | Hiányzik a `permit any` az ACL végéről (implicit deny) |
| Az ACL nem hat | Rossz interfész vagy irány: `show ip interface` |

---

## Mit tanultam?

- A standard ACL csak a **forrás IP-t** nézi, ezért a **célhoz közel** kell alkalmazni.
- Numbered: `access-list 1–99, 1300–1999`; named: `ip access-list standard NÉV`.
- Minden ACL végén ott van az **implicit deny any**.
- Interfészenként és irányonként **egy** ACL lehet.

> **Saját jegyzet:** melyik szabálynál volt a legnehezebb eldönteni, hova kerüljön az ACL?

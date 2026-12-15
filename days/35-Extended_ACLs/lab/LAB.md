# Day 35 Lab – Extended ACLs (kiterjesztett hozzáférési listák)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 35 – Extended ACLs](../README.md) |
| **Lab fájl** | [`Day35_Lab_Extended_ACLs.pkt`](Day35_Lab_Extended_ACLs.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | **Extended** ACL-ek írása protokoll- és portszintű szabályokhoz (IP, DNS, HTTP/HTTPS), és alkalmazásuk a **forráshoz közel**. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day35_Lab_Extended_ACLs.pkt`.
3. Az IP-címek és az OSPF be vannak állítva, a hálózatban teljes az elérhetőség.

---

## Topológia

Ugyanaz, mint a [Day 34 labban](../../34-Standard_ACLs/lab/LAB.md):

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
    L1 -- "G0/0 .254" --- R1["R1"]
    L2 -- "G0/1 .254" --- R1
    R1 -- "S0/0/0<br/>203.0.113.0/30" --- R2["R2"]
    R2 -- "G0/0 .254" --- SRV1["SRV1 192.168.1.100<br/>(DNS)"]
    R2 -- "G0/1 .254" --- SRV2["SRV2 192.168.2.100<br/>(HTTP/HTTPS)"]
```

---

## Feladat

Írj **extended ACL**-eket az alábbi szabályokhoz:

1. A **172.16.2.0/24** hostjai nem kommunikálhatnak **PC1**-gyel.
2. A **172.16.1.0/24** hostjai nem érhetik el a **DNS** szolgáltatást **SRV1**-en.
3. A **172.16.2.0/24** hostjai nem érhetik el a **HTTP és HTTPS** szolgáltatást **SRV2**-n.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

Az **extended ACL** forrást, célt, protokollt és portot is vizsgál, ezért a **forráshoz közel**, bejövő irányban érdemes alkalmazni: így a tiltott forgalom nem terheli feleslegesen a hálózatot. Mindkét forrás LAN R1-en van.

Mivel interfészenként és irányonként csak **egy** ACL lehet, a 172.16.2.0/24-re vonatkozó 1. és 3. szabály **egy ACL-be** kerül (R1 G0/1 in).

```text
! 1. és 3. szabály: 172.16.2.0/24 forrás → R1 G0/1 in
R1(config)# ip access-list extended FROM_172.16.2.0
R1(config-ext-nacl)# deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
R1(config-ext-nacl)# permit ip any any
R1(config)# interface g0/1
R1(config-if)# ip access-group FROM_172.16.2.0 in

! 2. szabály: 172.16.1.0/24 forrás → R1 G0/0 in
R1(config)# ip access-list extended FROM_172.16.1.0
R1(config-ext-nacl)# deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# permit ip any any
R1(config)# interface g0/0
R1(config-if)# ip access-group FROM_172.16.1.0 in
```

> A DNS főleg **UDP 53**-at használ, de nagyobb válaszokhoz és zónaátvitelhez **TCP 53**-at is, ezért mindkettőt tiltjuk.
> Az `eq 80` helyett írható `eq www`, a `eq 53` helyett `eq domain`.

### Tesztek

| Teszt | Elvárt |
|---|---|
| PC3 / PC4 → ping PC1 | ❌ |
| PC3 / PC4 → ping PC2 | ✅ |
| PC1 → *Web Browser* → `http://192.168.2.100` | ✅ |
| PC3 → *Web Browser* → `http://192.168.2.100` és `https://...` | ❌ |
| PC3 → ping SRV2 | ✅ (csak a web van tiltva) |
| PC1 → `nslookup` SRV1-gyel (*Desktop → Command Prompt*) | ❌ |
| PC1 → ping SRV1 | ✅ |

</details>

---

## Ellenőrzés

```text
R1# show ip access-lists
R1# show ip interface g0/1 | include access list
```

A `show ip access-lists` kimenetében a soronkénti **matches** számláló mutatja, melyik szabály talált.

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Minden tiltva | Hiányzik a `permit ip any any` |
| Az egyik szabály nem működik | Felülírtad az ACL-t egy második `ip access-group`-pal ugyanazon az interfészen/irányban? |

---

## Mit tanultam?

- Extended ACL: protokoll + forrás + cél + port; a **forráshoz közel** alkalmazzuk.
- Sorrend számít: az első egyező sor dönt (top-down).
- Ismerd a gyakori portokat: DNS 53, HTTP 80, HTTPS 443.
- Egy interfész/irány = egy ACL, ezért a szabályokat össze kell vonni.

> **Saját jegyzet:** hány találatot mutattak az egyes sorok a tesztek után?

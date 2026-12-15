# Day 33 Lab – IPv6 Static Routes (IPv6 statikus route-ok)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 33 – IPv6 (Part 3)](../README.md) |
| **Lab fájl** | [`Day33_Lab_IPv6_Static_Routes.pkt`](Day33_Lab_IPv6_Static_Routes.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | IPv6 routing engedélyezése, **SLAAC** a PC-ken, statikus IPv6 route-ok (recursive, link-local next-hop) és **floating static** backup útvonal. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day33_Lab_IPv6_Static_Routes.pkt`.
3. Az IPv6 címek a routereken **előre be vannak állítva**, a serial linkeken **csak link-local** cím van.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>SLAAC"] --- SW1["SW1"] -- "G0/0<br/>2001:db8:0:1::/64" --- R1["R1<br/>::1"]
    R1 -- "G0/1 ↔ G0/1<br/>2001:db8:0:13::/64 (fő út)" --- R3["R3<br/>::2"]
    R1 -- "S0/0/0 ↔ S0/0/0<br/>link-local" --- R2["R2"]
    R2 -- "S0/0/1 ↔ S0/0/0<br/>link-local" --- R3
    R3 -- "G0/0<br/>2001:db8:0:3::/64" --- SW2["SW2"] --- PC2["PC2<br/>SLAAC"]
```

| Eszköz | Interfész | IPv6 |
|---|---|---|
| R1 | G0/0 / G0/1 | 2001:db8:0:1::1/64 / 2001:db8:0:13::1/64 |
| R1 | S0/0/0 | FE80::202:4AFF:FE23:E201 (link-local) |
| R2 | S0/0/0, S0/0/1 | FE80::20B:BEFF:FED7:4901 (link-local) |
| R3 | G0/0 / G0/1 | 2001:db8:0:3::1/64 / 2001:db8:0:13::2/64 |
| R3 | S0/0/0 | FE80::290:2BFF:FECC:A101 (link-local) |

> A link-local címeket a saját fájlodban a `show ipv6 interface brief` paranccsal ellenőrizd.

---

## Feladat

1. Engedélyezd az **IPv6 routingot** minden routeren.
2. Állíts be IPv6 címet a PC-ken **SLAAC**-kal. Milyen címet kapott az egyes PC?
3. Állíts be **statikus route-okat** a routereken, hogy PC1 és PC2 elérje egymást. Az R2-n keresztüli út csak **backup** legyen.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. IPv6 routing

```text
R1(config)# ipv6 unicast-routing
R2(config)# ipv6 unicast-routing
R3(config)# ipv6 unicast-routing
```

### 2. SLAAC

*PC → Desktop → IP Configuration → IPv6 Configuration → Automatic*

A PC a router **Router Advertisement** üzenetéből (RA) megkapja a prefixet, az interface ID-t pedig EUI-64-gyel (vagy véletlenszerűen) maga képzi.

| PC | MAC | SLAAC cím |
|---|---|---|
| PC1 | 000A.414D.1BBC | 2001:DB8:0:1:20A:41FF:FE4D:1BBC/64 |
| PC2 | 0040.0B69.9B18 | 2001:DB8:0:3:240:BFF:FE69:9B18/64 |

A default gateway a router **link-local** címe lesz (az RA forráscíme).

> RA csak akkor jön, ha a routeren be van kapcsolva az `ipv6 unicast-routing`.

### 3. Statikus route-ok

**R1** – fő út R3 felé (recursive, global next-hop), backup R2 felé (floating, AD 5):

```text
R1(config)# ipv6 route 2001:db8:0:3::/64 2001:db8:0:13::2
R1(config)# ipv6 route 2001:db8:0:3::/64 s0/0/0 FE80::20B:BEFF:FED7:4901 5
```

**R3** – ugyanígy, fordítva:

```text
R3(config)# ipv6 route 2001:db8:0:1::/64 2001:db8:0:13::1
R3(config)# ipv6 route 2001:db8:0:1::/64 s0/0/0 FE80::20B:BEFF:FED7:4901 5
```

**R2** – mindkét LAN felé (link-local next-hop, ezért interfész is kell):

```text
R2(config)# ipv6 route 2001:db8:0:1::/64 s0/0/0 FE80::202:4AFF:FE23:E201
R2(config)# ipv6 route 2001:db8:0:3::/64 s0/0/1 FE80::290:2BFF:FECC:A101
```

> A **floating static route** nagyobb AD-vel (itt 5, a statikus alapértelmezése 1) csak akkor kerül a routing táblába, ha a fő route eltűnik.

Teszt: állítsd le R1 G0/1-et (`shutdown`), és pingelj újra: a forgalom R2-n keresztül megy.

</details>

---

## Ellenőrzés

```text
R1# show ipv6 route static
PC1> ipv6config
PC1> ping <PC2 SLAAC címe>
PC1> tracert <PC2 SLAAC címe>
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| A PC nem kap SLAAC címet | `ipv6 unicast-routing` az R1-en? |
| A backup route sosem aktív | Nagyobb AD-t adtál neki, mint a fő route-nak? |
| A link-local route nem kerül be | Megadtad a kimenő interfészt? |

---

## Mit tanultam?

- **SLAAC**: prefix az RA-ból, interface ID EUI-64-gyel vagy véletlenszerűen.
- IPv6 statikus route típusai: **directly attached**, **recursive**, **fully specified** (interfész + next-hop).
- Link-local next-hopnál kötelező az interfész.
- **Floating static**: nagyobb AD, backup útvonal.

> **Saját jegyzet:** mit mutatott a tracert a fő út leállítása előtt és után?

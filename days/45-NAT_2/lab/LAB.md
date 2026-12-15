# Day 45 Lab – Dynamic NAT & PAT (dinamikus címfordítás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 45 – NAT (Part 2)](../README.md) |
| **Lab fájl** | [`Day45_Lab_Dynamic_NAT.pkt`](Day45_Lab_Dynamic_NAT.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | **Dynamic NAT** beállítása címkészlettel (pool), a pool kifogyásának megfigyelése, majd átállás **PAT**-ra (NAT overload) a router publikus címével. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day45_Lab_Dynamic_NAT.pkt`.
3. A topológia ugyanaz, mint a [Day 44 labban](../../44-NAT_1/lab/LAB.md); NAT még nincs beállítva.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 172.16.0.1"] --- SW1["SW1"]
    PC2["PC2 172.16.0.2"] --- SW1
    PC3["PC3 172.16.0.3"] --- SW1
    SW1 -- "inside<br/>172.16.0.0/24" --- R1["R1<br/>G0/1 .254"]
    R1 -- "outside<br/>G0/0 203.0.113.1" --- INET["INTERNET<br/>google.com"]
    INET --- DNS["8.8.8.8"]
```

---

## Feladat

1. Állíts be **dynamic NAT**-ot R1-en.
   - Állítsd be a megfelelő inside/outside interfészeket.
   - Fordíts minden forgalmat a **172.16.0.0/24**-ből.
   - Hozz létre egy poolt **100.0.0.1–100.0.0.2** címekkel (a 100.0.0.0/24 alhálózatból).
2. Pingeld a google.com-ot PC1-ről és PC2-ről, majd PC3-ról. Mi történik PC3 pingjével?
3. Töröld a NAT fordításokat, és távolítsd el a NAT konfigurációt. Állítsd át **PAT**-ra R1 publikus IP-címével.
4. Pingeld a google.com-ot minden PC-ről. Működnek a pingek? Vizsgáld meg R1 NAT fordításait.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Dynamic NAT

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 172.16.0.0 0.0.0.255
R1(config)# ip nat pool POOL1 100.0.0.1 100.0.0.2 prefix-length 24
R1(config)# ip nat inside source list 1 pool POOL1
```

> Az ACL itt **nem szűr**, hanem kijelöli, melyik forgalmat kell fordítani.

### 2. A pool kifogy

PC1 → 100.0.0.1, PC2 → 100.0.0.2. **PC3 pingje nem működik**: a poolban nincs több szabad cím. A dynamic NAT is egy-az-egyben fordít, csak a leképezés nem állandó.

```text
R1# show ip nat translations
R1# show ip nat statistics
  ... misses: N        ← a fordítás nélkül eldobott csomagok
```

A bejegyzések egy idő után (alapértelmezésben **24 óra** inaktivitás) szabadulnak fel. Ezt a `ip nat translation timeout` állítja.

### 3. Átállás PAT-ra

```text
R1# clear ip nat translation *
R1(config)# no ip nat inside source list 1 pool POOL1
R1(config)# no ip nat pool POOL1
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

> Ha a `no ip nat inside source` parancs aktív fordítások miatt hibát ad, előbb töröld újra a fordításokat.

### 4. PAT teszt

Mindhárom PC pingje működik.

```text
R1# show ip nat translations
Pro  Inside global      Inside local      Outside local        Outside global
icmp 203.0.113.1:1      172.16.0.1:1      172.217.175.238:1    172.217.175.238:1
icmp 203.0.113.1:2      172.16.0.2:1      172.217.175.238:1    172.217.175.238:2
icmp 203.0.113.1:3      172.16.0.3:1      172.217.175.238:1    172.217.175.238:3
```

Minden host ugyanazt a **203.0.113.1** címet használja, a router a **portszámok** (ICMP-nél az azonosító) alapján különbözteti meg a kapcsolatokat. Ha két host ugyanazt a portot használná, a router másik portot választ.

</details>

---

## Ellenőrzés

```text
R1# show ip nat translations
R1# show ip nat statistics
R1# show access-lists 1
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Egyik PC-nek sincs fordítása | Az ACL a jó hálózatot jelöli ki? Inside/outside jó? |
| Csak néhány PC működik | Kifogyott a pool (dynamic NAT) → PAT (`overload`) |

---

## Mit tanultam?

- **Dynamic NAT**: ACL (mit) + pool (mire) + `ip nat inside source list X pool Y`; a pool kifogyhat.
- **PAT / NAT overload**: sok belső cím → egy publikus cím, portszámok alapján; a legelterjedtebb NAT.
- `ip nat inside source list 1 interface g0/0 overload` – az interfész címét használja.

> **Saját jegyzet:** hány „misses” volt a `show ip nat statistics` kimenetében PC3 pingje után?

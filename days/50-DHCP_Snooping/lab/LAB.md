# Day 50 Lab – DHCP Snooping

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 50 – DHCP Snooping](../README.md) |
| **Lab fájl** | [`Day50_Lab_DHCP_Snooping.pkt`](Day50_Lab_DHCP_Snooping.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | DHCP szerver beállítása, **DHCP snooping** két switchen trusted uplinkekkel, majd az **Option 82** okozta hiba megtalálása és javítása. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day50_Lab_DHCP_Snooping.pkt`.
3. R1 G0/0 címe be van állítva (192.168.1.1/24), a PC-k DHCP-re várnak.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1"] -- "F0/1" --- SW2["SW2"]
    PC2["PC2"] -- "F0/2" --- SW2
    PC3["PC3"] -- "F0/3" --- SW2
    SW2 -- "G0/1 ↔ G0/1" --- SW1["SW1"]
    SW1 -- "G0/2 ↔ G0/0" --- R1["R1 (DHCP szerver)<br/>192.168.1.1"]
```

---

## Feladat

1. Állítsd be R1-et **DHCP szervernek**.
   - Zárd ki a **192.168.1.1–192.168.1.9** tartományt.
   - Default gateway: R1.
2. Állíts be **DHCP snooping**-ot SW1-en és SW2-n. Az **uplink** interfészek legyenek **trusted** portok.
3. PC1-en kérj címet: `ipconfig /renew`. Működik? Miért, vagy miért nem?
4. Ha nem működik, módosítsd a konfigurációt, hogy működjön.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. DHCP szerver

```text
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)# ip dhcp pool LAN
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
```

### 2. DHCP snooping

Az uplink a DHCP szerver **felé** néző port; minden más port alapból **untrusted**.

```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 1
SW1(config)# interface g0/2
SW1(config-if)# ip dhcp snooping trust

SW2(config)# ip dhcp snooping
SW2(config)# ip dhcp snooping vlan 1
SW2(config)# interface g0/1
SW2(config-if)# ip dhcp snooping trust
```

> Az `ip dhcp snooping vlan X` nélkül a snooping semmilyen VLAN-ban nem aktív.

### 3. Nem működik!

```text
PC1> ipconfig /renew
DHCP request failed.
```

**Ok: Option 82.** A DHCP snoopingot futtató switch alapból beilleszti a **DHCP Option 82** (relay agent information) mezőt a kliens üzeneteibe, **giaddr = 0** értékkel. Ezzel két gond van:

- SW2 Option 82-vel küldi tovább a Discovert. **SW1** ezt az **untrusted** G0/1 portján kapja, és mivel untrusted porton érkező, Option 82-t tartalmazó csomagot alapból eldob, a kérés nem jut tovább.
- Még ha SW1 továbbítaná is, a Cisco DHCP szerver alapból elutasítja az Option 82-t tartalmazó, de giaddr nélküli kéréseket (mert nem relay agenttől jön).

### 4. Javítás

Kapcsold ki az Option 82 beillesztését a switcheken:

```text
SW1(config)# no ip dhcp snooping information option
SW2(config)# no ip dhcp snooping information option
```

```text
PC1> ipconfig /renew
   IP Address......: 192.168.1.10
   Default Gateway.: 192.168.1.1
```

> Más megoldások: SW1 G0/1-et is trustednak állítani (ezzel SW2 felől is elfogad mindent), vagy R1-en `ip dhcp relay information trust-all`. A legtisztább az Option 82 kikapcsolása, ha nincs relay agent a hálózatban.

```text
SW2# show ip dhcp snooping binding
MacAddress          IpAddress      Lease(sec)  Type           VLAN  Interface
00:xx:xx:xx:xx:xx   192.168.1.10   86400       dhcp-snooping  1     FastEthernet0/1
```

</details>

---

## Ellenőrzés

```text
SW1# show ip dhcp snooping
SW2# show ip dhcp snooping binding
R1# show ip dhcp binding
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Egy PC sem kap címet | Option 82: `show ip dhcp snooping` → „Insertion of option 82 is enabled”? |
| Csak az egyik switch mögötti PC-k kapnak címet | Trusted port a szerver felé mindkét switchen? |

---

## Mit tanultam?

- A DHCP snooping a **DHCP szerverüzeneteket** (Offer, Ack) csak **trusted** porton engedi be: véd a **rogue DHCP** szerver ellen.
- Az untrusted portokon tanult kliensekből épül a **binding tábla** (DAI és IP Source Guard is ezt használja).
- Az alapértelmezett **Option 82** beillesztés több switch esetén gondot okozhat: `no ip dhcp snooping information option`.

> **Saját jegyzet:** mit mutatott a `show ip dhcp snooping` az Option 82-ről a javítás előtt?

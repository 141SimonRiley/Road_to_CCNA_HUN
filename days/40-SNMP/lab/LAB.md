# Day 40 Lab – SNMP (hálózatfelügyelet)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 40 – SNMP](../README.md) |
| **Lab fájl** | [`Day40_Lab_SNMP.pkt`](Day40_Lab_SNMP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–25 perc |
| **Cél** | SNMP community-k beállítása, adatok lekérdezése **Get** üzenetekkel a PC MIB Browserével, és a konfiguráció módosítása **Set** üzenettel. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day40_Lab_SNMP.pkt`.
3. Az SNMP funkciók Packet Tracerben **nagyon korlátozottak**, de a Get/Set működése jól kipróbálható.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 (NMS)<br/>192.168.1.1"] --- SW1["SW1"] --- R1["R1 (agent)<br/>G0/0 192.168.1.254"]
```

---

## Feladat

1. Állítsd be R1-en az alábbi SNMP community-ket:
   - read-only: **Cisco1**
   - read/write: **Cisco2**
2. A PC1 **MIB Browserével** küldött **Get** üzenetekkel derítsd ki:
   - Mióta fut R1? (system uptime)
   - Mi R1 jelenlegi hostname-je?
   - Hány interfésze van R1-nek?
   - Melyek ezek az interfészek?
   - Nézd meg, mi mást tudhatsz meg R1-ről SNMP Get üzenetekkel.
3. Változtasd meg R1 hostname-jét egy **Set** üzenettel PC1-ről.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Community-k

```text
R1(config)# snmp-server community Cisco1 ro
R1(config)# snmp-server community Cisco2 rw
```

> Ez **SNMPv2c**: a community string titkosítatlanul utazik. Éles hálózatban **SNMPv3** (authPriv) ajánlott.

### 2. Get üzenetek

PC1 → *Desktop → MIB Browser → Advanced*:
- **Address:** 192.168.1.254
- **Read Community:** Cisco1, **Write Community:** Cisco2
- **SNMP Version:** v2c

A MIB fában: *MIB Tree → .iso → .org → .dod → .internet → .mgmt → .mib-2*

| Kérdés | OID / objektum | Művelet |
|---|---|---|
| Uptime | `.1.3.6.1.2.1.1.3` – **sysUpTime** (system) | Get |
| Hostname | `.1.3.6.1.2.1.1.5` – **sysName** (system) | Get |
| Interfészek száma | `.1.3.6.1.2.1.2.1` – **ifNumber** (interfaces) | Get |
| Interfészek neve | `.1.3.6.1.2.1.2.2.1.2` – **ifDescr** (ifTable) | Get / Get Next |

További érdekes objektumok: **sysDescr** (IOS verzió), **sysContact**, **sysLocation**, **ifOperStatus** (up/down), **ifInOctets** (forgalomszámláló).

### 3. Set üzenet

A **sysName** objektumon: *Operations → Set*, Data Type: **OctetString**, Value: pl. `R1-SNMP` → **GO**.

```text
R1-SNMP#
```

A hostname R1 CLI-jén is megváltozik. Ha a Set-et a **Cisco1** (ro) communityvel próbálod, a kérés elutasításra kerül.

</details>

---

## Ellenőrzés

```text
R1# show snmp community
R1# show running-config | include snmp
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Timeout a MIB Browserben | Jó IP? Jó community? A PC eléri R1-et (`ping`)? |
| A Set nem működik | A Write Community a **rw** community-e? |

---

## Mit tanultam?

- SNMP szereplők: **NMS** (manager), **agent**, **MIB**, **OID**.
- Üzenetek: **Get / GetNext / GetBulk**, **Set**, **Trap / Inform** (agent → NMS), **Response**.
- Portok: agent **UDP 161**, manager (trap) **UDP 162**.
- v2c: community string; v3: authentication és titkosítás.

> **Saját jegyzet:** mennyi ideje futott R1, amikor lekérdezted?

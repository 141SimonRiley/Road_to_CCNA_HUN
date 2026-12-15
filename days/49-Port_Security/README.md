# Day 49 – Port Security (Portbiztonság)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 49 |
| **Témakör** | Security Fundamentals – Port Security |
| **Forrás** | [Day 49 – Port Security](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Megérteni a Port Security célját és működését, beállítani és ellenőrizni, kezelni az err-disabled állapotot (kézzel és ErrDisable Recoveryvel), ismerni a violation módokat (shutdown, restrict, protect), a secure MAC aging-et és a sticky MAC-címeket. |

> **Videó fejezetei:** Introduction · Things we'll cover · Port Security intro · Why port security? · Enabling port security · 'show port-security interface' · Manually re-enable a disabled interface · ErrDisable Recovery · Violation modes · Restrict · Protect · Secure MAC Address aging · Sticky secure MAC addresses · MAC address table · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 49 Lab – Port Security (portbiztonság)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Port Security Intro – Mi a Port Security?](#1-port-security-intro--mi-a-port-security)
2. [Why Port Security? – Miért kell?](#2-why-port-security--miért-kell)
3. [Enabling Port Security – Bekapcsolás](#3-enabling-port-security--bekapcsolás)
4. [show port-security interface – Ellenőrzés](#4-show-port-security-interface--ellenőrzés)
5. [Re-enabling a Disabled Interface – Err-disabled port visszakapcsolása](#5-re-enabling-a-disabled-interface--err-disabled-port-visszakapcsolása)
6. [Violation Modes – Shutdown, Restrict, Protect](#6-violation-modes--shutdown-restrict-protect)
7. [Secure MAC Address Aging – Elöregedés](#7-secure-mac-address-aging--elöregedés)
8. [Sticky Secure MAC Addresses & MAC Table](#8-sticky-secure-mac-addresses--mac-table)
9. [Command Review – Parancsösszefoglaló](#9-command-review--parancsösszefoglaló)
10. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#10-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
11. [Network Engineer szempont – Port Security a gyakorlatban](#11-network-engineer-szempont--port-security-a-gyakorlatban)
12. [Összefoglalás – CCNA vizsgafókusz](#12-összefoglalás--ccna-vizsgafókusz)
13. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Port Security Intro – Mi a Port Security?

A **Port Security** egy switch-funkció, amely **korlátozza**, mely **forrás MAC-címek** küldhetnek forgalmat egy porton.

- Alapból **1** MAC-cím engedélyezett portonként; az első megtanult cím lesz a „secure” cím.
- Ha egy **nem engedélyezett** MAC-cím jön (vagy túllépik a maximumot) → **violation** (szabálysértés) → alapból a port **err-disabled** állapotba kerül.
- A secure címek lehetnek **kézzel** megadva vagy **dinamikusan** tanultak.

---

## 2. Why Port Security? – Miért kell?

- Megakadályozza, hogy illetéktelen eszközt dugjanak a hálózatba (pl. egy saját switchet vagy laptopot a falicsatlakozóba).
- Véd a **MAC flooding** és a **DHCP starvation** ellen (sok hamis MAC-cím egy porton – Day 48, 50).
- Korlátozhatja az eszközök számát egy porton (pl. IP telefon + PC = 2).

> Megjegyzés: a MAC-cím hamisítható, ezért a Port Security önmagában nem tökéletes védelem – erősebb a **802.1X**.

---

## 3. Enabling Port Security – Bekapcsolás

A Port Security csak **statikusan** beállított **access** vagy **trunk** porton kapcsolható be (DTP dynamic módban nem):

```text
SW1(config)# interface f0/1
SW1(config-if)# switchport port-security
Command rejected: FastEthernet0/1 is a dynamic port.
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
```

---

## 4. show port-security interface – Ellenőrzés

```text
SW1# show port-security interface f0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 000a.1111.2222:1
Security Violation Count   : 0

SW1# show port-security          ! összesítő az összes portra
```

Violation után:

```text
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state
%PORT_SECURITY-2-PSECURE_VIOLATION: Security violation occurred, caused by MAC address 000b.3333.4444 on port FastEthernet0/1.
SW1# show interfaces status
Port   Status        Vlan
Fa0/1  err-disabled  1
```

---

## 5. Re-enabling a Disabled Interface – Err-disabled port visszakapcsolása

**Kézzel:** szüntesd meg az okot (húzd ki az idegen eszközt), majd:

```text
SW1(config)# interface f0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

**ErrDisable Recovery** – automatikus visszakapcsolás egy idő után:

```text
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 180          ! mp, alapértelmezés 300
SW1# show errdisable recovery
```

> Ha az ok megmarad, a port újra err-disabled lesz. Az ErrDisable Recovery alapból **minden** okra ki van kapcsolva.

---

## 6. Violation Modes – Shutdown, Restrict, Protect

| Mód | Eldobja a nem engedett forgalmat | Syslog/SNMP üzenet | Violation számláló nő | Port err-disabled |
|---|:-:|:-:|:-:|:-:|
| **Shutdown** (alap) | ✅ | ✅ | ✅ (1-gyel) | ✅ |
| **Restrict** | ✅ | ✅ | ✅ (minden frame-mel) | ❌ |
| **Protect** | ✅ | ❌ | ❌ | ❌ |

```text
SW1(config-if)# switchport port-security violation {shutdown | restrict | protect}
```

> Restrict és protect módban az **engedélyezett** MAC-címek forgalma tovább működik – csak a jogosulatlanokét dobja el.

---

## 7. Secure MAC Address Aging – Elöregedés

A **dinamikusan tanult** secure MAC-címek alapból **nem** öregszenek el (aging time 0 = soha).

```text
SW1(config-if)# switchport port-security aging time 30          ! perc
SW1(config-if)# switchport port-security aging type {absolute | inactivity}
SW1(config-if)# switchport port-security aging static           ! a statikus címekre is
```

| Aging type | Működés |
|---|---|
| **Absolute** (alap) | A cím a megtanulás után **X perccel** mindenképp törlődik |
| **Inactivity** | Csak akkor törlődik, ha **X percig nem** jött róla forgalom |

> A statikusan beállított secure címekre (`switchport port-security mac-address X`) alapból nem vonatkozik az aging.

---

## 8. Sticky Secure MAC Addresses & MAC Table

**Sticky:** a dinamikusan tanult secure címeket a switch **beírja a running-configba**, mintha statikusak lennének → mentés után újraindításkor is megmaradnak.

```text
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security maximum 2
SW1# show running-config interface f0/1
interface FastEthernet0/1
 switchport mode access
 switchport port-security maximum 2
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 000a.1111.2222
```

**Kézi secure cím:**

```text
SW1(config-if)# switchport port-security mac-address 000a.1111.2222
```

**MAC tábla:** a secure címek **STATIC** típusúként jelennek meg.

```text
SW1# show mac address-table secure
SW1# show mac address-table
Vlan    Mac Address       Type        Ports
   1    000a.1111.2222    STATIC      Fa0/1
```

---

## 9. Command Review – Parancsösszefoglaló

| Parancs | Feladat |
|---|---|
| `switchport port-security` | Bekapcsolás (access/trunk porton) |
| `switchport port-security maximum N` | Max. MAC-címek száma |
| `switchport port-security violation shutdown/restrict/protect` | Violation mód |
| `switchport port-security mac-address <MAC>` | Kézi secure cím |
| `switchport port-security mac-address sticky` | Sticky tanulás |
| `switchport port-security aging time/type/static` | Aging |
| `errdisable recovery cause psecure-violation` + `interval` | Automatikus helyreállítás |
| `show port-security [interface X]`, `show mac address-table secure` | Ellenőrzés |

---

## 10. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Miért utasítja el a switch a `switchport port-security` parancsot egy gyári állapotú porton?

<details><summary>Megoldás</summary>

Mert a port **dynamic** (DTP) módban van – előbb `switchport mode access` (vagy trunk) kell.

</details>

### Quiz 2

Melyik violation módban marad a port működőképes, de nem küld log üzenetet?

<details><summary>Megoldás</summary>

**Protect.**

</details>

### Quiz 3

Melyik violation módban nő a violation számláló minden jogosulatlan frame-mel?

<details><summary>Megoldás</summary>

**Restrict.**

</details>

### Quiz 4

Mi a különbség az absolute és inactivity aging között?

<details><summary>Megoldás</summary>

**Absolute**: a megtanulás után fix idővel törlődik. **Inactivity**: csak akkor, ha az adott ideig nem jött forgalom a címről.

</details>

### Quiz 5

Mit csinál a `switchport port-security mac-address sticky`?

<details><summary>Megoldás</summary>

A dinamikusan tanult secure címeket **beírja a running-configba**, így mentés után újraindításkor is megmaradnak.

</details>

---

## 11. Network Engineer szempont – Port Security a gyakorlatban

- Tipikus beállítás felhasználói portokon: `maximum 2` (telefon + PC) vagy 3, `violation restrict`, sticky.
- Eszközcsere után (új PC) a sticky címet törölni kell: `clear port-security sticky interface f0/1` – különben violation.
- Nagyobb hálózatban a **802.1X** (felhasználó/eszköz hitelesítés RADIUS-szal) rugalmasabb és biztonságosabb.
- Err-disabled portok gyors keresése: `show interfaces status err-disabled`.

---

## 12. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Port Security | Forrás MAC alapú korlátozás; alap: max 1, shutdown |
| Feltétel | Statikus access vagy trunk port |
| Violation módok | **Shutdown** (err-disable), **Restrict** (drop + log + számláló), **Protect** (csak drop) |
| Visszakapcsolás | `shutdown` + `no shutdown`, vagy `errdisable recovery cause psecure-violation` (alap 300 s) |
| Aging | Alap: nincs; absolute / inactivity |
| Sticky | Tanult címek a running-configba |
| MAC tábla | Secure címek STATIC típusúak |

### Legfontosabb megjegyzendő ismeretek

- A **három violation mód** különbségeit táblázatszerűen tudni kell.
- Port Security **dynamic** porton nem kapcsolható be.
- **Sticky** = tanult címek a konfigurációban.

> **Kapcsolódó későbbi tananyag:** Day 50 – DHCP Snooping · Day 51 – Dynamic ARP Inspection · Day 21 – err-disabled (BPDU Guard).

> 🧪 **Gyakorold:** [Day 49 Lab – Port Security (portbiztonság)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Mi az alapértelmezett violation mód?
- A) Protect
- B) Restrict
- C) Shutdown
- D) Disable

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Hány MAC-cím engedélyezett alapból egy port-security-s porton?
- A) 0
- B) 1
- C) 2
- D) Korlátlan

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik violation mód dobja el a forgalmat, küld Syslog üzenetet, de nem kapcsolja le a portot?
- A) Shutdown
- B) Restrict
- C) Protect
- D) Monitor

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik paranccsal kapcsolja vissza automatikusan a switch a port-security miatt letiltott portokat?
- A) `errdisable recovery cause psecure-violation`
- B) `port-security recovery`
- C) `no errdisable`
- D) `switchport port-security restore`

<details><summary>Megoldás</summary>

**A)**

</details>

**5.** Milyen típusúként jelennek meg a secure MAC-címek a MAC táblában?
- A) DYNAMIC
- B) SECURE
- C) STATIC
- D) STICKY

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

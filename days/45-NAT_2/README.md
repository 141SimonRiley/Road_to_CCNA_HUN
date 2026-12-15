# Day 45 – NAT (Part 2) (Címfordítás 2.)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 45 |
| **Témakör** | IP Services – Dynamic NAT, PAT (NAT Overload) |
| **Forrás** | [Day 45 – NAT (Part 2)](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A Dynamic NAT működésének és beállításának megértése (ACL + pool), a pool kimerülésének következményei, valamint a PAT (NAT overload) működése és beállítása pool-lal és interfész címmel. |

> **Videó fejezetei:** Intro · Things we'll cover · Static NAT review · Dynamic NAT · NAT pool exhaustion · Dynamic NAT configuration · PAT (NAT Overload) · PAT configuration (pool) · PAT configuration (interface) · Command review · Things we covered · Quiz 1–5

> 🧪 **Lab:** [Day 45 Lab – Dynamic NAT & PAT (dinamikus címfordítás)](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Static NAT Review – Ismétlés](#1-static-nat-review--ismétlés)
2. [Dynamic NAT – Dinamikus NAT](#2-dynamic-nat--dinamikus-nat)
3. [NAT Pool Exhaustion – A pool kimerülése](#3-nat-pool-exhaustion--a-pool-kimerülése)
4. [Dynamic NAT Configuration – Beállítás](#4-dynamic-nat-configuration--beállítás)
5. [PAT (NAT Overload) – Port Address Translation](#5-pat-nat-overload--port-address-translation)
6. [PAT Configuration – Pool-lal és interfész címmel](#6-pat-configuration--pool-lal-és-interfész-címmel)
7. [Command Review – Parancsösszefoglaló](#7-command-review--parancsösszefoglaló)
8. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#8-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
9. [Network Engineer szempont – PAT mindenhol](#9-network-engineer-szempont--pat-mindenhol)
10. [Összefoglalás – CCNA vizsgafókusz](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Static NAT Review – Ismétlés

- Static NAT: **1:1** kézi leképezés inside local ↔ inside global.
- `ip nat inside` / `ip nat outside` az interfészeken, `ip nat inside source static <local> <global>`.
- Nem spórol címet – ezért kell a dinamikus NAT és főleg a **PAT**.

---

## 2. Dynamic NAT – Dinamikus NAT

- A router **automatikusan** rendel inside global címet egy **pool**-ból (publikus címtartomány).
- Egy **ACL** határozza meg, mely belső forráscímek fordíthatók:
  - ACL **permit** → fordítja,
  - ACL **deny** (vagy implicit deny) → **nem fordítja**, de **nem is dobja el** – a csomag fordítás nélkül megy tovább.
- Továbbra is **1:1** (egy belső hoszt – egy publikus cím), de a hozzárendelés **dinamikus** és ideiglenes; a használaton kívüli fordítás egy idő után (alapból **24 óra** tétlenség) felszabadul.

> ⚠️ Itt az ACL nem szűr, hanem **kiválaszt** forgalmat – ez az ACL-ek másik felhasználása (Day 34).

---

## 3. NAT Pool Exhaustion – A pool kimerülése

Ha minden pool-cím foglalt, és egy újabb belső hoszt akar kimenni → a router **eldobja** a csomagját, amíg fel nem szabadul egy cím (timeout vagy `clear ip nat translation *`).

```text
  Pool: 100.0.0.1 – 100.0.0.2  (2 cím)
  PC1 → 100.0.0.1 ✅
  PC2 → 100.0.0.2 ✅
  PC3 → nincs szabad cím ❌ (drop)
```

---

## 4. Dynamic NAT Configuration – Beállítás

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255           ! kiket fordítunk
R1(config)# ip nat pool POOL1 100.0.0.1 100.0.0.10 prefix-length 24
R1(config)# ! vagy: ... netmask 255.255.255.0
R1(config)# ip nat inside source list 1 pool POOL1
```

```text
R1# show ip nat translations
Pro  Inside global     Inside local       Outside local   Outside global
---  100.0.0.1         192.168.0.167      ---             ---
---  100.0.0.2         192.168.0.168      ---             ---
```

> A `prefix-length`/`netmask` a pool címeinek hálózatát adja meg (érvényességi ellenőrzés), nem a kiosztandó tartományt.

---

## 5. PAT (NAT Overload) – Port Address Translation

- **PAT** = sok belső cím → **egy** (vagy kevés) publikus cím, a **forrásport** fordításával is.
- A router a **(publikus IP, port)** párral különbözteti meg a kapcsolatokat; ha két belső hoszt ugyanazt a forrásportot használná, az egyiknek **másik portot** ad.
- Elméletben egy publikus címmel ~65 000 egyidejű kapcsolat → a **legelterjedtebb** NAT típus (minden otthoni router ezt csinálja).

```text
  Inside local          Inside global
  192.168.0.167:54321 → 100.0.0.1:54321
  192.168.0.168:54321 → 100.0.0.1:54322   ← ütközés miatt új port
  192.168.0.169:50000 → 100.0.0.1:50000
```

---

## 6. PAT Configuration – Pool-lal és interfész címmel

**PAT pool-lal** – a különbség csak az `overload` kulcsszó:

```text
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
R1(config)# ip nat pool POOL1 100.0.0.1 100.0.0.2 prefix-length 30
R1(config)# ip nat inside source list 1 pool POOL1 overload
```

**PAT az outside interfész címével** (a leggyakoribb – pl. ha DHCP-vel kapott címe van):

```text
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

```text
R1# show ip nat translations
Pro  Inside global       Inside local         Outside local   Outside global
tcp  203.0.113.1:54321   192.168.0.167:54321  8.8.8.8:443     8.8.8.8:443
tcp  203.0.113.1:54322   192.168.0.168:54321  8.8.8.8:443     8.8.8.8:443
udp  203.0.113.1:60001   192.168.0.169:60001  1.1.1.1:53      1.1.1.1:53
```

---

## 7. Command Review – Parancsösszefoglaló

| NAT típus | Parancs |
|---|---|
| Static NAT | `ip nat inside source static <local> <global>` |
| Dynamic NAT | `access-list N permit …` + `ip nat pool NÉV <első> <utolsó> prefix-length X` + `ip nat inside source list N pool NÉV` |
| PAT (pool) | … `ip nat inside source list N pool NÉV overload` |
| PAT (interfész) | `ip nat inside source list N interface <int> overload` |
| Közös | `ip nat inside`/`outside`, `show ip nat translations`, `show ip nat statistics`, `clear ip nat translation *` |

---

## 8. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Dynamic NAT-ban egy hoszt címét az ACL deny-olja. Mi történik a csomaggal?

<details><summary>Megoldás</summary>

**Nem fordítja**, de **továbbítja** fordítás nélkül (nem dobja el).

</details>

### Quiz 2

A pool 4 címből áll, és 4 belső hoszt már kapott címet. Mi történik az 5. hoszt forgalmával (overload nélkül)?

<details><summary>Megoldás</summary>

**Eldobódik**, amíg fel nem szabadul egy cím (pool exhaustion).

</details>

### Quiz 3

Állíts be PAT-ot: a 10.0.0.0/16 hálózat a G0/1 interfész címével menjen ki!

<details><summary>Megoldás</summary>

```text
access-list 10 permit 10.0.0.0 0.0.255.255
ip nat inside source list 10 interface g0/1 overload
```

(+ `ip nat inside`/`outside` az interfészeken)

</details>

### Quiz 4

Mi különbözteti meg a PAT-ot a Dynamic NAT-tól a konfigurációban?

<details><summary>Megoldás</summary>

Az **`overload`** kulcsszó.

</details>

### Quiz 5

Hogyan különbözteti meg a router a két belső hoszt forgalmát, ha mindkettő ugyanarra a publikus címre fordul?

<details><summary>Megoldás</summary>

A **forrásportszám** alapján (ha ütközik, a router másik portot rendel).

</details>

---

## 9. Network Engineer szempont – PAT mindenhol

- Szinte minden kis- és otthoni hálózat **PAT**-tal megy ki egy publikus címen. Szolgáltatói szinten **CGNAT** (Carrier-Grade NAT) is van – több ügyfél osztozik egy címen.
- Hibakeresés sorrendje: `ip nat inside/outside` jó helyen? Az ACL tényleg illeszt a belső forrásra? Van route kifelé? `show ip nat translations` → jönnek-e létre bejegyzések?
- `debug ip nat` csak laborban – élesben sok kimenetet ad.

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Dynamic NAT | Pool-ból 1:1, ACL választja ki a forrást; deny → nem fordít, de továbbít |
| Pool exhaustion | Ha elfogy a pool → drop |
| Timeout | Dinamikus bejegyzés alapból 24 óra tétlenség után törlődik |
| PAT | Sok-az-egyhez, **port** fordítással; `overload` |
| PAT interfésszel | `ip nat inside source list N interface <int> overload` |
| Pool | `ip nat pool NÉV <kezdő> <záró> prefix-length/netmask` |

### Legfontosabb megjegyzendő ismeretek

- **Static** = 1:1 kézi, **Dynamic** = 1:1 pool-ból, **PAT** = sok:1 portokkal.
- A NAT ACL **kiválaszt**, nem szűr.
- **`overload`** = PAT.

> **Kapcsolódó későbbi tananyag:** Day 46–47 – QoS · Day 53 – WAN Architectures (internetkapcsolatok) · Day 54 – Cloud.

> 🧪 **Gyakorold:** [Day 45 Lab – Dynamic NAT & PAT (dinamikus címfordítás)](lab/LAB.md)

---

## Quiz – Ellenőrző kérdések

**1.** Melyik kulcsszó kapcsolja be a PAT-ot?
- A) `pat`
- B) `overload`
- C) `port`
- D) `extendable`

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Mi történik Dynamic NAT-ban, ha a pool összes címe foglalt?
- A) A router PAT-ra vált
- B) Az új hoszt forgalma eldobódik
- C) Fordítás nélkül továbbítja
- D) A legrégebbi fordítást törli

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Mire szolgál az ACL a Dynamic NAT konfigurációban?
- A) Tiltja a belső forgalmat
- B) Meghatározza, mely belső címeket kell fordítani
- C) Meghatározza a pool címeit
- D) Az outside interfészt jelöli

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik parancs állít be PAT-ot a G0/0 interfész címével, az ACL 1 által kiválasztott hosztoknak?
- A) `ip nat inside source list 1 pool g0/0 overload`
- B) `ip nat inside source list 1 interface g0/0 overload`
- C) `ip nat outside source list 1 interface g0/0`
- D) `ip nat pat list 1 g0/0`

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Melyik NAT típussal oszthat meg sok belső hoszt egyetlen publikus címet?
- A) Static NAT
- B) Dynamic NAT
- C) PAT
- D) Egyik sem

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

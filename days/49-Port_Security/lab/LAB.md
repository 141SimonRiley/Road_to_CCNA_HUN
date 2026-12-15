# Day 49 Lab – Port Security (portbiztonság)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 49 – Port Security](../README.md) |
| **Lab fájl** | [`Day49_Lab_Port_Security.pkt`](Day49_Lab_Port_Security.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Port security beállítása különböző **violation mode**-okkal, MAC-limittel, aginggel és **sticky** tanulással, majd szabálysértések előidézése és megfigyelése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day49_Lab_Port_Security.pkt`.
3. Az IP-címek be vannak állítva. A szabálysértéshez a *End Devices* közül húzz be egy **új PC-t**, és kösd a megfelelő porthoz.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 10.0.0.1"] -- "F0/1" --- SW1["SW1"]
    PC2["PC2 10.0.0.2"] -- "F0/2" --- SW1
    PC3["PC3 10.0.0.3"] -- "F0/3" --- SW1
    SW1 -- "G0/1 ↔ G0/1" --- SW2["SW2"]
    SW2 -- "G0/2" --- R1["R1<br/>G0/0 10.0.0.254"]
```

---

## Feladat

1. Állíts be **port security**-t az alábbi interfészeken:

| Beállítás | SW1 F0/1, F0/2, F0/3 | SW2 G0/1 |
|---|---|---|
| Violation mode | **Shutdown** | **Restrict** |
| Maximum MAC-cím | 1 | 4 |
| Sticky learning | kikapcsolva | **bekapcsolva** |
| Aging time | 1 óra | – |

2. Idézz elő szabálysértést SW1-en és SW2-n (pl. egy újabb PC csatlakoztatásával), és figyeld meg, mit tesz az egyes switch.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Port security

A port security csak **statikusan** beállított access (vagy trunk) porton kapcsolható be, a `dynamic auto/desirable` porton nem.

```text
SW1(config)# interface range f0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security violation shutdown
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security aging time 60
```

(A `violation shutdown` és a `maximum 1` az alapértelmezés, de érdemes kiírni.)

```text
SW2(config)# interface g0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport port-security
SW2(config-if)# switchport port-security violation restrict
SW2(config-if)# switchport port-security maximum 4
SW2(config-if)# switchport port-security mac-address sticky
```

> SW1 G0/1 is legyen `switchport mode access`, hogy a két switch közti link biztosan access maradjon.
> Pingelj minden PC-ről R1-re, hogy a switchek megtanulják a MAC-címeket.

```text
SW2# show port-security interface g0/1
SW2# show running-config interface g0/1
 switchport port-security mac-address sticky 0060.xxxx.xxxx   ← a sticky MAC-ek a running-configba kerülnek
```

### 2. Szabálysértések

**SW1 (shutdown):** cseréld le PC1-et egy új PC-re F0/1-en (vagy kösd az új PC-t egy hubon/switchen keresztül F0/1-re), és pingelj.

```text
%PM-4-ERR_DISABLE: psecure-violation error detected on Fa0/1, putting Fa0/1 in err-disable state
SW1# show interfaces status err-disabled
SW1# show port-security interface f0/1
  Port Status : Secure-shutdown
  Security Violation Count : 1
```

Visszaállítás: távolítsd el a jogosulatlan eszközt, majd:

```text
SW1(config)# interface f0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

(Vagy automatikusan: `errdisable recovery cause psecure-violation`.)

**SW2 (restrict):** csatlakoztass újabb PC-ket SW1 egy szabad portjára (pl. F0/4, ott nincs port security), és pingelj velük R1-re. Amint SW2 G0/1 a **5.** MAC-címet látja:
- a port **up** marad,
- az ismeretlen MAC-ről jövő frame-eket **eldobja**,
- a **violation counter** nő, és **syslog** üzenet keletkezik.

```text
SW2# show port-security interface g0/1
  Port Status : Secure-up
  Violation Mode : Restrict
  Maximum MAC Addresses : 4
  Security Violation Count : N
```

</details>

---

## Ellenőrzés

```text
SW1# show port-security
SW1# show port-security interface f0/1
SW1# show port-security address
SW2# show mac address-table secure
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| „Command rejected: ... is a dynamic port” | Előbb `switchport mode access` |
| A port err-disabled | `show interfaces status err-disabled`, majd `shutdown` / `no shutdown` |

---

## Mit tanultam?

- Violation mode: **shutdown** (err-disable, alapértelmezett), **restrict** (eldob + számláló + syslog), **protect** (csak eldob).
- Alapértelmezés: max **1** MAC, **shutdown**.
- **Sticky**: a dinamikusan tanult MAC-ek a running-configba kerülnek.
- **Aging**: a secure MAC-ek egy idő után törlődnek (`aging time` percben, `aging type absolute/inactivity`).

> **Saját jegyzet:** hány MAC-címet tanult meg SW2 G0/1 a szabálysértés előtt?

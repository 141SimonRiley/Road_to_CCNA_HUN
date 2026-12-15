# Day 47 Lab – QoS (alapvető QoS konfiguráció)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 47 – QoS (Part 2)](../README.md) |
| **Lab fájl** | [`Day47_Lab_QoS.pkt`](Day47_Lab_QoS.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 25–35 perc |
| **Cél** | Forgalom osztályozása (class-map), **DSCP** jelölés és sávszélesség-garancia (policy-map) **MQC**-vel, majd a jelölések ellenőrzése szimulációs módban. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day47_Lab_QoS.pkt`.
3. Nézd meg a videót, és kövesd a CLI-ben. A **QoS konfiguráció nem CCNA vizsgatéma**, de a fogalmak (osztályozás, jelölés, sorbaállítás) igen.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.0.10"] --- SW1["SW1"] -- "192.168.0.0/24" --- R1["R1 (ISR4331)<br/>G0/0/1 .1"]
    R1 -- "G0/0/0 .1 ↔ .2<br/>172.16.0.0/30<br/>policy: output" --- R2["R2 (ISR4331)<br/>G0/0/1 .1"]
    R2 -- "10.0.0.0/24" --- SW2["SW2"] --- SRV1["SRV1<br/>10.0.0.100<br/>jeremysitlab.com"]
```

---

## Feladat

Állítsd be az alábbi QoS szabályokat R1-en, és alkalmazd őket **kimenő** irányban a **G0/0/0** interfészen:

| # | Forgalom | Jelölés | Sávszélesség |
|---|---|---|---|
| 1 | HTTPS | **AF31** | minimum 10%, **priority queue** |
| 2 | HTTP | **AF32** | minimum 10% |
| 3 | ICMP | **CS2** | minimum 5% |

4. Szimulációs módban nézd meg a csomagok DSCP jelölését:
   - a jeremysitlab.com pingelésekor PC1-ről,
   - a jeremysitlab.com elérésekor HTTP-vel PC1-ről,
   - a jeremysitlab.com elérésekor HTTPS-sel PC1-ről.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1–3. Class-mapek és policy-map

```text
R1(config)# class-map HTTPS_MAP
R1(config-cmap)# match protocol https
R1(config)# class-map HTTP_MAP
R1(config-cmap)# match protocol http
R1(config)# class-map ICMP_MAP
R1(config-cmap)# match protocol icmp

R1(config)# policy-map G0/0/0_OUT
R1(config-pmap)# class HTTPS_MAP
R1(config-pmap-c)# set dscp af31
R1(config-pmap-c)# priority percent 10
R1(config-pmap-c)# class HTTP_MAP
R1(config-pmap-c)# set dscp af32
R1(config-pmap-c)# bandwidth percent 10
R1(config-pmap-c)# class ICMP_MAP
R1(config-pmap-c)# set dscp cs2
R1(config-pmap-c)# bandwidth percent 5

R1(config)# interface g0/0/0
R1(config-if)# service-policy output G0/0/0_OUT
```

> A **class-map** osztályoz (mit), a **policy-map** dönti el, mi történjen az osztállyal (jelölés, sávszélesség), a **service-policy** pedig egy interfészhez és irányhoz köti.
> A **priority** (LLQ) egy szigorú prioritású sor: a sorbaállításnál mindig ez megy először. Valós hálózatban ezt a **hang** (EF) forgalom kapja, nem a HTTPS; itt csak gyakorlásként szerepel.
> A `bandwidth` minimum garancia torlódás esetén, nem felső korlát.

### 4. DSCP ellenőrzése szimulációs módban

Szimulációs mód → szűrő: ICMP, HTTP, HTTPS. Kattints a csomagra R1 **után** (R1 → R2 szakasz), és nézd meg az **IP fejléc DSCP** mezőjét:

| Teszt | DSCP R1 után | Decimális / bináris |
|---|---|---|
| `ping jeremysitlab.com` | **CS2** | 16 / 010000 |
| *Web Browser* → `http://jeremysitlab.com` | **AF32** | 28 / 011100 |
| *Web Browser* → `https://jeremysitlab.com` | **AF31** | 26 / 011010 |

PC1 és R1 között a DSCP még **0** (BE), mert R1 a **kimenő** interfészen jelöl.

```text
R1# show policy-map interface g0/0/0
```

</details>

---

## Ellenőrzés

```text
R1# show class-map
R1# show policy-map
R1# show policy-map interface g0/0/0
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| Nincs jelölés | Rá van téve a `service-policy` a jó interfészre, **output** irányban? |
| Rossz osztályba kerül a forgalom | `show class-map` – jó a `match` feltétel? |

---

## Mit tanultam?

- MQC: **class-map** (osztályozás) → **policy-map** (akció) → **service-policy** (interfész + irány).
- DSCP értékek: **EF** = 46 (hang), **AF** = 8x + 2y (AF31 = 26, AF32 = 28), **CS** = 8x (CS2 = 16), **BE** = 0.
- AFxy: x = osztály (nagyobb jobb), y = drop precedence (nagyobb előbb dobódik).
- `priority` = LLQ (strict), `bandwidth` = CBWFQ minimum garancia.

> **Saját jegyzet:** milyen DSCP-t láttál PC1 és R1 között?

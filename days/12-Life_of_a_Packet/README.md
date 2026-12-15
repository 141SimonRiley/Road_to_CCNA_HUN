# Day 12 – The Life of a Packet (Egy csomag útja)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 12 |
| **Témakör** | IP Connectivity – Packet Forwarding / Network Fundamentals – ARP, Switching |
| **Forrás** | [Day 12 – The Life of a Packet](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Lépésről lépésre végigkövetni, hogyan jut el egy csomag PC1-től PC4-ig több routeren keresztül: mikor kell ARP, mi változik (MAC-címek) és mi marad változatlan (IP-címek) az egyes hopokon, és hogyan zajlik a válasz. |

> **Videó fejezetei:** Things we'll cover · Network Topology · PC1 to R1 · R1 to R2 · R2 to R4 · R4 to PC4 · Reply from PC4 to PC1

> 🧪 **Lab:** [Day 12 Lab – Life of a Packet](lab/LAB.md) (Packet Tracer, feladat megoldással)

---

## Tartalom

1. [Network Topology – A hálózat](#1-network-topology--a-hálózat)
2. [Az alapszabály – Mi változik és mi nem?](#2-az-alapszabály--mi-változik-és-mi-nem)
3. [PC1 to R1 – PC1-től R1-ig](#3-pc1-to-r1--pc1-től-r1-ig)
4. [R1 to R2 – R1-től R2-ig](#4-r1-to-r2--r1-től-r2-ig)
5. [R2 to R4 – R2-től R4-ig](#5-r2-to-r4--r2-től-r4-ig)
6. [R4 to PC4 – R4-től PC4-ig](#6-r4-to-pc4--r4-től-pc4-ig)
7. [Reply from PC4 to PC1 – A válasz útja](#7-reply-from-pc4-to-pc1--a-válasz-útja)
8. [Network Engineer szempont – A teljes kép hibakereséshez](#8-network-engineer-szempont--a-teljes-kép-hibakereséshez)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Network Topology – A hálózat

Ugyanaz a topológia, mint Day 11-ben; a statikus útvonalak már be vannak állítva. Az egyszerűség kedvéért a MAC-címeket rövidítve jelöljük (pl. `1111`, `aaaa`).

```mermaid
flowchart LR
    PC1["PC1<br/>192.168.1.10<br/>MAC 1111"] --- SW1["SW1"]
    SW1 --- R1G2["R1 G0/2<br/>192.168.1.254<br/>MAC aaaa"]
    R1G2 --- R1(("R1"))
    R1 --- R1G0["R1 G0/0<br/>192.168.12.1<br/>MAC bbbb"]
    R1G0 --- R2G0["R2 G0/0<br/>192.168.12.2<br/>MAC cccc"]
    R2G0 --- R2(("R2"))
    R2 --- R2G1["R2 G0/1<br/>192.168.24.1<br/>MAC dddd"]
    R2G1 --- R4G1["R4 G0/1<br/>192.168.24.2<br/>MAC eeee"]
    R4G1 --- R4(("R4"))
    R4 --- R4G2["R4 G0/2<br/>192.168.4.254<br/>MAC ffff"]
    R4G2 --- SW4["SW4"]
    SW4 --- PC4["PC4<br/>192.168.4.10<br/>MAC 4444"]
```

| Eszköz | Releváns útvonal |
|---|---|
| PC1 | Default gateway: 192.168.1.254 |
| R1 | `S 192.168.4.0/24 via 192.168.12.2` |
| R2 | `S 192.168.4.0/24 via 192.168.24.2`, `S 192.168.1.0/24 via 192.168.12.1` |
| R4 | `C 192.168.4.0/24` G0/2, `S 192.168.1.0/24 via 192.168.24.1` |
| PC4 | Default gateway: 192.168.4.254 |

Kezdetben **minden ARP-tábla és MAC-tábla üres**. PC1 pingeli PC4-et (`ping 192.168.4.10`).

---

## 2. Az alapszabály – Mi változik és mi nem?

| Fejléc | Mező | Hoponként változik? |
|---|---|---|
| **L3 – IP** | Source / Destination IP | **NEM** (végig PC1 → PC4) |
| **L3 – IP** | TTL, Header Checksum | Igen (−1 és újraszámolás) |
| **L2 – Ethernet** | Source / Destination MAC | **IGEN**, minden hopnál újra |

```text
  Az IP-fejléc a "végcél" (end-to-end)       → PC1  ─────────────────────► PC4
  Az Ethernet-fejléc csak a "következő hop"  → PC1 ► R1 ► R2 ► R4 ► PC4
```

A router minden hopnál **eltávolítja (de-encapsulate)** a beérkező frame Ethernet-fejlécét, megnézi az IP-célcímet, kikeresi a routing táblából a next hopot, majd **új Ethernet-fejléccel (encapsulate)** küldi tovább.

> **CCNA vizsgafókusz:** ez a nap egyetlen, de nagyon fontos gondolata: **az IP-címek végig ugyanazok, a MAC-címek minden L3 hopnál cserélődnek.** (NAT nélkül.)

---

## 3. PC1 to R1 – PC1-től R1-ig

**1. Döntés:** PC1 megnézi, hogy a cél (192.168.4.10) **a saját hálózatában** van-e (192.168.1.0/24). **Nincs**, ezért a csomagot a **default gatewaynek** (192.168.1.254) kell küldenie.

**2. ARP:** PC1 nem ismeri a gateway MAC-címét, ezért **ARP Request**et küld.

| ARP Request | Érték |
|---|---|
| Src IP / MAC | 192.168.1.10 / 1111 |
| Dst IP | **192.168.1.254** (a gateway, nem PC4!) |
| Dst MAC | **ffff.ffff.ffff** (broadcast) |

- **SW1** megtanulja: `1111 → F0/1`, és mivel broadcast, **floodolja** minden portjára.
- **R1** felismeri a saját IP-jét, **ARP-táblájába** felveszi PC1-et, és **unicast ARP Reply**t küld (MAC: aaaa).
- SW1 megtanulja: `aaaa → F0/24`, és csak PC1 felé továbbítja a választ.

**3. A csomag elküldése:**

```text
  ┌───────────────────────────┬──────────────────────────────┬──────────┐
  │ Ethernet: Src 1111        │ IP: Src 192.168.1.10         │ ICMP     │
  │           Dst aaaa (R1)   │     Dst 192.168.4.10 (PC4)   │ Echo Req │
  └───────────────────────────┴──────────────────────────────┴──────────┘
```

SW1 a MAC-táblája alapján (`aaaa → F0/24`) **unicastként** továbbítja R1 felé.

---

## 4. R1 to R2 – R1-től R2-ig

1. R1 fogadja a frame-et (a cél MAC az övé), **leveszi** az Ethernet-fejlécet.
2. Megnézi a cél IP-t: **192.168.4.10** → routing tábla → `S 192.168.4.0/24 via 192.168.12.2`.
3. A next hop (192.168.12.2) MAC-címét nem ismeri → **ARP Request** a G0/0-n (192.168.12.0/30 hálózat).
4. R2 válaszol (**ARP Reply**, MAC: cccc).
5. R1 új Ethernet-fejléccel küldi tovább, a TTL-t csökkenti.

```text
  ┌───────────────────────────┬──────────────────────────────┬──────────┐
  │ Ethernet: Src bbbb (R1)   │ IP: Src 192.168.1.10         │ ICMP     │
  │           Dst cccc (R2)   │     Dst 192.168.4.10         │ Echo Req │
  └───────────────────────────┴──────────────────────────────┴──────────┘
```

> **Megjegyzés:** a csomag a **routing tábla** szerinti next hop **IP-címének** MAC-címére megy. Az ARP-t mindig a **következő hop** címére kérdezik, sosem a végcélra (ha az másik hálózatban van).

---

## 5. R2 to R4 – R2-től R4-ig

Ugyanaz a folyamat:

1. R2 leveszi az L2-fejlécet, cél IP 192.168.4.10 → `S 192.168.4.0/24 via 192.168.24.2`.
2. ARP Request 192.168.24.2-re → R4 válaszol (MAC: eeee).
3. Új frame:

```text
  ┌───────────────────────────┬──────────────────────────────┬──────────┐
  │ Ethernet: Src dddd (R2)   │ IP: Src 192.168.1.10         │ ICMP     │
  │           Dst eeee (R4)   │     Dst 192.168.4.10         │ Echo Req │
  └───────────────────────────┴──────────────────────────────┴──────────┘
```

---

## 6. R4 to PC4 – R4-től PC4-ig

1. R4 leveszi az L2-fejlécet, cél IP 192.168.4.10 → `C 192.168.4.0/24` **directly connected**, G0/2.
2. Mivel a cél **közvetlenül csatlakozó** hálózatban van, most már magának a **célhosztnak** a MAC-címe kell → **ARP Request 192.168.4.10-re**.
3. SW4 floodolja, PC4 válaszol (MAC: 4444), SW4 megtanulja mindkét MAC-et.
4. Utolsó frame:

```text
  ┌───────────────────────────┬──────────────────────────────┬──────────┐
  │ Ethernet: Src ffff (R4)   │ IP: Src 192.168.1.10         │ ICMP     │
  │           Dst 4444 (PC4)  │     Dst 192.168.4.10         │ Echo Req │
  └───────────────────────────┴──────────────────────────────┴──────────┘
```

PC4 megkapja az ICMP Echo Requestet. 🎉

### Az út összefoglalva

| Szakasz | Src MAC | Dst MAC | Src IP | Dst IP | ARP kellett? |
|---|---|---|---|---|---|
| PC1 → R1 | 1111 | aaaa | 192.168.1.10 | 192.168.4.10 | Igen (gateway) |
| R1 → R2 | bbbb | cccc | 192.168.1.10 | 192.168.4.10 | Igen (next hop) |
| R2 → R4 | dddd | eeee | 192.168.1.10 | 192.168.4.10 | Igen (next hop) |
| R4 → PC4 | ffff | 4444 | 192.168.1.10 | 192.168.4.10 | Igen (célhoszt) |

---

## 7. Reply from PC4 to PC1 – A válasz útja

PC4 **ICMP Echo Reply**t küld: Src IP 192.168.4.10, Dst IP 192.168.1.10.

1. PC4: a cél nincs a saját hálózatában → default gateway (192.168.4.254). A gateway MAC-címét **már ismeri**: amikor R4 ARP Requestet küldött, PC4 az ARP-táblájába felvette R4-et. → **Nincs új ARP.**
2. R4: `S 192.168.1.0/24 via 192.168.24.1` → R2 MAC-je már az ARP-táblában van.
3. R2: `S 192.168.1.0/24 via 192.168.12.1` → R1 MAC-je ismert.
4. R1: `C 192.168.1.0/24` → PC1 MAC-je ismert.

| Szakasz | Src MAC | Dst MAC | Src IP | Dst IP | ARP kellett? |
|---|---|---|---|---|---|
| PC4 → R4 | 4444 | ffff | 192.168.4.10 | 192.168.1.10 | Nem |
| R4 → R2 | eeee | dddd | 192.168.4.10 | 192.168.1.10 | Nem |
| R2 → R1 | cccc | bbbb | 192.168.4.10 | 192.168.1.10 | Nem |
| R1 → PC1 | aaaa | 1111 | 192.168.4.10 | 192.168.1.10 | Nem |

> **Gyakorlati felhasználás:** ezért szokott az első ping **timeouttal** kezdődni (pl. `.!!!!` a Cisco IOS-ben): az első csomag „elveszik”, amíg az ARP lefut a hopokon. A következők már azonnal mennek.

---

## 8. Network Engineer szempont – A teljes kép hibakereséshez

Ha egy csomag nem ér célba, ugyanezt a láncot kell végiggondolni, rétegenként:

| Lépés | Kérdés | Ellenőrző parancs |
|---|---|---|
| Végpont | Jó-e az IP, a maszk és a default gateway? | `ipconfig` / `ip addr` |
| L2 | Ismeri-e a gateway MAC-címét? | `arp -a` (PC), `show ip arp` (router) |
| Switch | Megtanulta-e a MAC-címeket a megfelelő porton? | `show mac address-table` |
| Router | Van-e útvonal a célra (és vissza)? | `show ip route <cél>` |
| Útvonal | Hol akad el? | `traceroute` / `tracert` |

> **Tipp:** Packet Tracerben **Simulation módban** pontosan ezt a folyamatot lehet lépésenként végignézni (minden PDU-ra rákattintva látszik az L2 és L3 fejléc).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Cél a saját hálózatban? | Ha nem → default gateway felé |
| ARP Request | Broadcast (ffff.ffff.ffff), a **következő hop** IP-jére |
| ARP Reply | Unicast |
| IP-címek | **Végig változatlanok** (end-to-end) |
| MAC-címek | **Minden routernél cserélődnek** (hop-to-hop) |
| Router lépései | De-encapsulate → routing tábla → ARP (ha kell) → új frame |
| TTL | Minden routernél −1 |
| Switch | Forrás MAC-et tanul, ismert cél → unicast, broadcast → flood |
| Válasz | Az ARP-táblák már feltöltve → nincs újabb ARP |
| Első ping | Gyakran timeout az ARP miatt (`.!!!!`) |

### Legfontosabb megjegyzendő ismeretek

- A csomag **forrás és cél IP-címe** az egész út során **ugyanaz**, a frame **forrás és cél MAC-címe** viszont **minden L3 hopnál új**.
- Az ARP-t mindig a **következő hop** IP-címére kérdezik: PC-nél a default gateway, routernél a next hop, az utolsó routernél maga a célhoszt.
- A router **leveszi** a régi L2-fejlécet, a routing tábla alapján dönt, majd **új** L2-fejléccel küldi tovább.
- A válasznál az ARP-táblák már ki vannak töltve, ezért nem kell újabb ARP.
- Ez a folyamat a routing, a switching és az ARP **együttes** megértésének alapja.

> **Kapcsolódó későbbi tananyag:** Day 13–15 – Subnetting · Day 16–18 – VLANs (inter-VLAN routing) · Day 24 – Dynamic Routing · Day 44–45 – NAT (ahol az IP-cím is megváltozik) · Day 51 – Dynamic ARP Inspection.

---

## Quiz – Ellenőrző kérdések

**1.** Mi változik egy csomag útja során minden hopnál?
- A) A forrás és cél IP-cím
- B) A forrás és cél MAC-cím
- C) A TCP portok
- D) Semmi

<details><summary>Megoldás</summary>

**B) A forrás és cél MAC-cím** – A **MAC-címek** hoponként cserélődnek; az IP-címek változatlanok (NAT nélkül).

</details>

**2.** PC1 egy másik hálózatban lévő PC4-nek küld. Kinek a MAC-címét kérdezi ARP-pal?
- A) PC4-ét
- B) A default gateway-ét
- C) A switchét
- D) Senkiét, broadcastként küld

<details><summary>Megoldás</summary>

**B) A default gateway-ét** – Más hálózat felé a frame a **default gateway**-nek megy, ezért annak a MAC-jét kell ismerni.

</details>

**3.** Az ARP Request milyen frame-ben utazik?
- A) Unicast
- B) Broadcast
- C) Multicast
- D) Nem Ethernet frame-ben

<details><summary>Megoldás</summary>

**B) Broadcast** – Az ARP Request **broadcast** (ffff.ffff.ffff).

</details>

**4.** Mi a forrás MAC egy frame-ben, amelyet R1 küld R2-nek?
- A) PC1 MAC-je
- B) R1 kimenő interfészének MAC-je
- C) R2 MAC-je
- D) A switch MAC-je

<details><summary>Megoldás</summary>

**B) R1 kimenő interfészének MAC-je** – Minden hopnál a **küldő interfész** MAC-je a forrás, a következő hop MAC-je a cél.

</details>

**5.** A válasz (PC4 → PC1) során kell-e újra ARP?
- A) Mindig minden hopnál
- B) Nem, ha a bejegyzések már bent vannak az ARP-táblákban
- C) Csak a switcheken
- D) Csak IPv6-nál

<details><summary>Megoldás</summary>

**B) Nem, ha a bejegyzések már bent vannak az ARP-táblákban** – A kérés útja során a routerek és PC-k már megtanulták a szükséges MAC-eket, így a válasznál **nem kell újra ARP**.

</details>

> 🧪 **Gyakorold:** [Day 12 Lab – Life of a Packet](lab/LAB.md)

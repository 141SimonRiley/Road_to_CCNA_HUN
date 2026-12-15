# Day 38 Lab – DNS (névfeloldás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 38 – DNS](../README.md) |
| **Lab fájl** | [`Day38_Lab_DNS.pkt`](Day38_Lab_DNS.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 20–30 perc |
| **Cél** | Default route, DNS szerver beállítása a PC-ken és a routeren, statikus host bejegyzések, majd a DNS üzenetek elemzése szimulációs módban. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day38_Lab_DNS.pkt`.
3. Az IP-címek be vannak állítva. Az 1.1.1.1 szerver DNS szerverként működik, a youtube.com szerver egy weboldal.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1 .1"] --- SW1["SW1"]
    PC2["PC2 .2"] --- SW1
    PC3["PC3 .3"] --- SW1
    SW1 -- "192.168.0.0/24" --- R1["R1<br/>G0/1 .254"]
    R1 -- "G0/0 .1 ↔ G0/0 .2<br/>203.0.113.0/30" --- INET["INTERNET"]
    INET -- "1.1.1.0/30" --- DNS["1.1.1.1<br/>DNS szerver"]
    INET -- "172.217.6.0/24" --- YT["youtube.com<br/>172.217.6.78"]
```

---

## Feladat

1. Állíts be R1-en **default route**-ot az internet felé.
2. Állítsd be PC1, PC2 és PC3 DNS szerverének az **1.1.1.1**-et.
3. Állítsd be R1 DNS szerverének az **1.1.1.1**-et. Vegyél fel **host bejegyzéseket** R1-en R1, PC1, PC2 és PC3 nevére. Pingeld PC1-et név alapján R1-ről.
4. **Szimulációs módban:** pingeld PC1-ről a **youtube.com**-ot név alapján. Elemezd a küldött üzeneteket.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. Default route

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

(Az INTERNET routeren már van visszaút a 192.168.0.0/24 felé.)

### 2. PC-k

*Desktop → IP Configuration → DNS Server:* `1.1.1.1`

### 3. R1 DNS és host bejegyzések

```text
R1(config)# ip domain-lookup
R1(config)# ip name-server 1.1.1.1
R1(config)# ip host R1 192.168.0.254
R1(config)# ip host PC1 192.168.0.1
R1(config)# ip host PC2 192.168.0.2
R1(config)# ip host PC3 192.168.0.3
R1# ping PC1
R1# show hosts
```

> Az `ip domain-lookup` alapból be van kapcsolva, de sok labban ki van kapcsolva, hogy egy elgépelt parancsnál ne próbáljon DNS-feloldást.

### 4. DNS szimulációs módban

PC1 → *Command Prompt* → `ping youtube.com`, közben a szimulációs módban (Event List szűrő: **DNS, ICMP**) lépkedj:

1. PC1 egy **DNS query**-t küld az 1.1.1.1-nek (**UDP 53**), amelyben a youtube.com **A rekordját** kéri.
2. Mivel az 1.1.1.1 nincs a helyi hálózatban, a csomag R1-hez, majd az INTERNET routeren át a DNS szerverhez megy.
3. A szerver **DNS response**-szal válaszol: youtube.com = **172.217.6.78**.
4. Ezután PC1 elküldi az **ICMP echo request**-eket a 172.217.6.78-ra.

> A PC ezután eltárolja a választ (DNS cache, Windows-on `ipconfig /displaydns`), így a következő pingnél már nem kérdez újra.

</details>

---

## Ellenőrzés

```text
R1# show hosts
R1# ping PC2
PC1> nslookup youtube.com
PC1> ping youtube.com
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| „Ping request could not find host” | Rossz/hiányzó DNS szerver a PC-n: `ipconfig /all` |
| R1 nem oldja fel a nevet | `ip domain-lookup` + `ip name-server`? |

---

## Mit tanultam?

- A DNS **UDP 53**-at használ (nagy válaszoknál és zónaátvitelnél TCP 53-at).
- **A** rekord = IPv4, **AAAA** = IPv6, **CNAME** = alias.
- Cisco router: `ip name-server`, `ip host`, `ip domain-lookup`; DNS szerverként: `ip dns server`.

> **Saját jegyzet:** hány DNS üzenetet láttál szimulációs módban?

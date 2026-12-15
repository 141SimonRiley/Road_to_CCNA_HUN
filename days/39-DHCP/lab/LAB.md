# Day 39 Lab – DHCP (dinamikus címkiosztás)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 39 – DHCP](../README.md) |
| **Lab fájl** | [`Day39_Lab_DHCP.pkt`](Day39_Lab_DHCP.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 8.x |
| **Becsült idő** | 30–40 perc |
| **Cél** | DHCP szerver (több pool, kizárt címek) beállítása egy routeren, DHCP kliens interfész és **DHCP relay agent** egy másik routeren. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert** (ingyenes NetAcad-fiókkal): [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day39_Lab_DHCP.pkt`.
3. R1 G0/1 és R2 interfészeinek van IP-címe, a statikus route-ok be vannak állítva. R1 **G0/0**-nak még nincs címe, a PC-k pedig nem kaptak címet.

---

## Topológia

```mermaid
flowchart LR
    PC1["PC1<br/>DHCP"] --- SW1["SW1"] -- "192.168.1.0/24" --- R1["R1<br/>G0/1 .1"]
    R1 -- "G0/0 DHCP kliens ↔ G0/0 .1<br/>203.0.113.0/30" --- R2["R2<br/>DHCP szerver"]
    R2 -- "G0/1 .1<br/>192.168.2.0/24" --- SW2["SW2"] --- PC2["PC2<br/>DHCP"]
```

---

## Feladat

1. Állítsd be az alábbi **DHCP poolokat** R2-n:

| Pool | Hálózat | Kizárt címek | DNS | Domain | Default gateway |
|---|---|---|---|---|---|
| POOL1 | 192.168.1.0/24 | .1–.10 | 8.8.8.8 | jeremysitlab.com | R1 |
| POOL2 | 192.168.2.0/24 | .1–.10 | 8.8.8.8 | jeremysitlab.com | R2 |
| POOL3 | 203.0.113.0/30 | .1 | – | – | – |

2. Állítsd be R1 **G0/0** interfészét **DHCP kliensnek**. Milyen IP-címet kapott?
3. Állítsd be R1-et **DHCP relay agentnek** a 192.168.1.0/24 alhálózathoz.
4. A PC1 és PC2 parancssorából kérj IP-címet a DHCP szervertől.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### 1. DHCP poolok R2-n

```text
R2(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R2(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10
R2(config)# ip dhcp excluded-address 203.0.113.1

R2(config)# ip dhcp pool POOL1
R2(dhcp-config)# network 192.168.1.0 255.255.255.0
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name jeremysitlab.com
R2(dhcp-config)# default-router 192.168.1.1

R2(config)# ip dhcp pool POOL2
R2(dhcp-config)# network 192.168.2.0 255.255.255.0
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name jeremysitlab.com
R2(dhcp-config)# default-router 192.168.2.1

R2(config)# ip dhcp pool POOL3
R2(dhcp-config)# network 203.0.113.0 255.255.255.252
```

> Az `excluded-address` parancsot **a pool előtt** érdemes kiadni, különben a szerver addigra kioszthat egy kizárni kívánt címet.

### 2. R1 G0/0 DHCP kliens

```text
R1(config)# interface g0/0
R1(config-if)# ip address dhcp
R1(config-if)# no shutdown
R1# show ip interface brief
GigabitEthernet0/0     203.0.113.2     YES DHCP   up    up
```

R1 a **203.0.113.2**-t kapta (az .1 ki van zárva, és a /30-ban más szabad cím nincs).

### 3. DHCP relay

PC1 DHCP Discover üzenete **broadcast**, ezt a router nem továbbítja. Ezért R1 LAN interfészén relay kell, amely unicastként továbbítja a kérést R2-nek:

```text
R1(config)# interface g0/1
R1(config-if)# ip helper-address 203.0.113.1
```

R2 a relay **giaddr** mezőjéből (192.168.1.1) tudja, hogy a POOL1-ből kell címet adnia.

### 4. A PC-k

*Desktop → IP Configuration → DHCP*, vagy a parancssorból:

```text
PC1> ipconfig /renew
   IP Address......: 192.168.1.11
   Default Gateway.: 192.168.1.1
   DNS Server......: 8.8.8.8
PC2> ipconfig /renew
   IP Address......: 192.168.2.11
```

```text
R2# show ip dhcp binding
```

</details>

---

## Ellenőrzés

```text
R2# show ip dhcp binding
R2# show ip dhcp pool
R2# show ip dhcp server statistics
PC1> ipconfig /all
```

| Hibajelenség | Ellenőrző parancs |
|---|---|
| PC1 APIPA címet kap (169.254.x.x) | Van `ip helper-address` R1 G0/1-en? Van route R2-ről 192.168.1.0/24 felé? |
| Rossz gateway a PC-n | A pool `default-router` beállítása |

---

## Mit tanultam?

- DHCP folyamat: **D**iscover → **O**ffer → **R**equest → **A**ck (DORA), UDP 67 (szerver) / 68 (kliens).
- `ip dhcp excluded-address`, `ip dhcp pool`, `network`, `default-router`, `dns-server`, `domain-name`.
- `ip address dhcp` – a router maga is lehet DHCP kliens.
- `ip helper-address` – DHCP relay, a broadcastot unicastként továbbítja.

> **Saját jegyzet:** milyen címet kapott PC1 és PC2?

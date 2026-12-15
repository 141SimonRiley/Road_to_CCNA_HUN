# Day 1 – Network Devices (Hálózati eszközök)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 1 |
| **Témakör** | Network Fundamentals |
| **Forrás** | [Day 1 – Network Devices](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A számítógépes hálózatok alapvető felépítésének, a hálózati eszközök szerepének, funkcióinak és egymáshoz való viszonyának megértése. |

> 🧪 **Lab:** [Day 1 Lab – Packet Tracer Introduction](lab/LAB.md) (Packet Tracer, feladat megoldással)

## Tartalom

1. [Mi az a hálózat?](#1-what-is-a-network--mi-az-a-hálózat)
2. [Hálózat felépítése](#2-building-a-network--hálózat-felépítése)
3. [Kliensek](#3-clients--kliensek)
4. [Szerverek](#4-servers--szerverek)
5. [Kliens-szerver kapcsolat](#5-servers-and-clients--kliens-szerver-kapcsolat)
6. [Switchek](#6-switches--hálózati-kapcsolók)
7. [Routerek](#7-routers--útválasztók)
8. [Tűzfalak](#8-firewalls--tűzfalak)
9. [A hálózati eszközök együttes működése](#9-a-hálózati-eszközök-együttes-működése)
10. [Összefoglalás](#10-összefoglalás--ccna-vizsgafókusz)
11. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. What is a network? – Mi az a hálózat?

### Definíció

A **számítógépes hálózat** (*Computer Network*) két vagy több egymással összekapcsolt eszközből álló rendszer, amely lehetővé teszi az eszközök közötti kommunikációt, adatátvitelt, erőforrás-megosztást és szolgáltatások elérését.

Az eszközök vezetékes (*Wired*) vagy vezeték nélküli (*Wireless*) kapcsolaton keresztül kommunikálhatnak egymással.

### A hálózatok célja

- Adatok és információk továbbítása.
- Erőforrások megosztása (pl. nyomtatók, fájlok).
- Központi szolgáltatások elérése.
- Eszközök központi felügyelete és menedzsmentje.
- Távoli hálózatok és az internet elérése.

### A hálózat alapvető összetevői

| Összetevő | Feladata |
|---|---|
| End Devices | A kommunikáció forrásai és célpontjai |
| Intermediary Devices | A hálózati forgalom továbbítása és szabályozása |
| Network Media | Az adatátvitel közege, például rézkábel, optikai kábel vagy rádióhullám |
| Network Protocols | A hálózati kommunikáció szabályainak meghatározása |

Az internet számos egymással összekapcsolt hálózatból áll, ezért gyakran a **Network of Networks** kifejezéssel jellemzik.

---

## 2. Building a network – Hálózat felépítése

### Végberendezések (End Devices)

Azok az eszközök, amelyek a hálózati kommunikáció forrásai vagy célpontjai. Gyakran **hostoknak** is nevezzük őket.

*Például:* számítógépek, laptopok, szerverek, IP-telefonok, hálózati nyomtatók és IP-kamerák.

### Köztes eszközök (Intermediary Devices)

Azok a hálózati eszközök, amelyek biztosítják, irányítják vagy szabályozzák a végberendezések közötti kommunikációt.

*Például:* switchek, routerek, tűzfalak és wireless access pointok.

### Egy egyszerű hálózat felépítése

Két számítógép közvetlenül is összekapcsolható, azonban nagyobb számú végberendezés esetén célszerű központi hálózati eszközt, például switchet használni.

```mermaid
graph TD
  SW[Switch]
  PC1[PC1] --- SW
  PC2[PC2] --- SW
  PC3[PC3] --- SW
  PR[Nyomtató] --- SW
  SRV[Szerver] --- SW
```

*Egyszerű helyi hálózat csillagtopológiával (Star Topology).*

A switch használatával egyszerűbbé válik a hálózat bővítése, kábelezése és menedzsmentje.

### LAN és WAN

| Hálózattípus | Jelentés | Feladata |
|---|---|---|
| LAN | Local Area Network | Helyi hálózat, például egy iroda vagy épület hálózata |
| WAN | Wide Area Network | Földrajzilag elkülönülő hálózatok összekapcsolása |

> **Gyakorlati felhasználás:** egy vállalat budapesti és debreceni irodája rendelkezhet saját LAN-nal, amelyeket WAN-kapcsolaton keresztül kötnek össze.

---

## 3. Clients – Kliensek

### Definíció

A **kliens** (*Client*) olyan eszköz vagy alkalmazás, amely egy másik eszköz vagy alkalmazás által biztosított hálózati szolgáltatást vesz igénybe.

A kliens jellemzően kezdeményezi a kommunikációt, kérést (*Request*) küld a szervernek, majd fogadja és feldolgozza annak válaszát (*Response*).

### Példák kliensekre

| Kliens | Igénybe vett szolgáltatás |
|---|---|
| Web Browser | Weboldalak elérése |
| E-mail Client | E-mailek küldése és fogadása |
| SSH Client | Távoli eszközmenedzsment |
| DNS Client | Névfeloldás |
| DHCP Client | Automatikus IP-konfiguráció |
| VPN Client | Biztonságos távoli hozzáférés |

> **Gyakorlati példa:** amikor egy hálózati mérnök SSH-n keresztül csatlakozik egy Cisco switchhez, a számítógépén futó SSH-alkalmazás kliensként működik.

---

## 4. Servers – Szerverek

### Definíció

A **szerver** (*Server*) olyan eszköz vagy alkalmazás, amely hálózati szolgáltatásokat biztosít más eszközök vagy alkalmazások számára.

A szerver fogadja és feldolgozza a kliensek kéréseit, majd a szolgáltatásnak megfelelő választ biztosít.

A szerver nem feltétlenül dedikált fizikai eszköz. Lehet fizikai szerver, virtuális gép, konténerben futó alkalmazás vagy felhőalapú szolgáltatás is.

### Gyakori szervertípusok

| Szervertípus | Feladata |
|---|---|
| Web Server | Weboldalak és webalkalmazások kiszolgálása |
| DNS Server | Névfeloldás biztosítása |
| DHCP Server | IP-konfiguráció automatikus kiosztása |
| File Server | Fájlok tárolása és megosztása |
| Mail Server | E-mail-forgalom kezelése |
| Database Server | Adatbázisok kezelése |
| Authentication Server | Felhasználók és eszközök hitelesítése |
| NTP Server | Időszinkronizáció biztosítása |
| Syslog Server | Naplóüzenetek központi gyűjtése |
| Monitoring Server | Hálózati eszközök és szolgáltatások felügyelete |

> **Network Engineer szempont:** a DNS-, DHCP-, NTP-, Syslog- és Monitoring-szerverek különösen fontosak a vállalati hálózatok üzemeltetésében és hibakeresésében.

---

## 5. Servers and Clients – Kliens-szerver kapcsolat

### Client-Server Model

A **kliens-szerver modell** olyan kommunikációs modell, amelyben a kliensek szolgáltatásokat igényelnek, a szerverek pedig biztosítják ezeket.

```mermaid
sequenceDiagram
  participant K as Kliens
  participant S as Szerver
  K->>S: Request (kérés)
  S-->>K: Response (válasz)
```

Egy szerver egyszerre több kliens számára is biztosíthat szolgáltatásokat, illetve egyetlen eszközön több különböző szerveralkalmazás is működhet.

### Kliens és szerver mint szerepkör

A kliens és szerver megnevezés nem az eszköz fizikai típusát, hanem az adott kommunikációban **betöltött szerepét** határozza meg. Egy eszköz egyszerre lehet kliens és szerver.

Például egy webszerver szerverként működik, amikor egy böngésző weboldalt kér tőle, ugyanakkor kliensként működik, amikor adatokat kér egy adatbázis-szervertől.

```mermaid
graph LR
  B[Böngésző<br/>kliens] -->|weboldal kérés| W[Webszerver<br/>szerver és kliens]
  W -->|adat kérés| D[Adatbázis-szerver<br/>szerver]
```

> **CCNA szempontból fontos:** a kliens és a szerver kommunikációs szerepkörök, nem kizárólagos eszköztípusok.

---

## 6. Switches – Hálózati kapcsolók

### Definíció

A **switch** olyan hálózati eszköz, amely elsősorban egy helyi hálózaton (LAN) belül kapcsolja össze a végberendezéseket és más hálózati eszközöket.

Egy hagyományos **Layer 2 switch** az OSI-modell második, adatkapcsolati rétegében (*Data Link Layer*) működik.

### Feladata és alapvető működése

- A switch Ethernet-kereteket (*Frames*) továbbít a **MAC-címek** alapján.
- Nyilvántartja, hogy az egyes MAC-címek mely portokon keresztül érhetők el. Ezt a nyilvántartást **MAC Address Table**-nek nevezzük.
- Ennek segítségével ismert unicast cél esetén a megfelelő port felé továbbítja a forgalmat, ahelyett, hogy minden csatlakoztatott eszköznek elküldené.

| Tulajdonság | Jellemző |
|---|---|
| OSI Layer | Layer 2 – Data Link |
| Adatátviteli egység | Frame |
| Használt címzés | MAC Address |
| Továbbítási tábla | MAC Address Table |
| Elsődleges feladat | Helyi hálózati kommunikáció |

### Layer 2 és Layer 3 switch

| Eszköz | Feladata |
|---|---|
| Layer 2 Switch | MAC-címek alapján továbbít Ethernet-kereteket |
| Layer 3 Switch (Multilayer Switch) | A Layer 2 switching mellett IP-alapú routingra is képes |

A Layer 3 switch tehát a hagyományos switch és a router bizonyos funkcióit egyesíti.

### Gyakorlati felhasználás

Vállalati környezetben a switchekhez csatlakoznak a munkaállomások, IP-telefonok, access pointok, nyomtatók, szerverek és egyéb hálózati eszközök. Az ilyen, végberendezések csatlakoztatására használt switcheket gyakran **Access Switch**nek nevezzük.

> **CCNA vizsgafókusz:** a Layer 2 switch a **forrás** MAC-cím alapján tanul, és a **cél** MAC-cím alapján hozza meg a továbbítási döntést.

**Kapcsolódó későbbi tananyag:** Ethernet LAN Switching, VLAN, STP, EtherChannel.

---

## 7. Routers – Útválasztók

### Definíció

A **router** olyan hálózati eszköz, amely különböző IP-hálózatokat kapcsol össze, és biztosítja a közöttük történő kommunikációt.

Az OSI-modell harmadik, hálózati rétegében (*Network Layer*) működik.

### Feladata és alapvető működése

- A router IP-csomagokat (*Packets*) továbbít különböző hálózatok között.
- A **cél IP-cím** és a rendelkezésére álló útvonal-információk alapján határozza meg, hogy a csomagot melyik irányba kell továbbítani.
- Az ismert útvonalakat a **routing táblában** (*Routing Table*) tartja nyilván.

```mermaid
graph LR
  subgraph N1[Hálózat A: 192.168.1.0/24]
    PCA[PC A]
  end
  subgraph N2[Hálózat B: 192.168.2.0/24]
    PCB[PC B]
  end
  PCA --- R[Router] --- PCB
```

| Tulajdonság | Jellemző |
|---|---|
| OSI Layer | Layer 3 – Network |
| Adatátviteli egység | Packet |
| Használt címzés | IP Address |
| Útválasztási tábla | Routing Table |
| Elsődleges feladat | Különböző IP-hálózatok összekapcsolása |

### Default Gateway – Alapértelmezett átjáró

A **default gateway** egy olyan Layer 3 eszköz helyi IP-címe, amelyen keresztül a végberendezések más hálózatokat érhetnek el, ha nincs specifikusabb útvonaluk.

A default gateway szerepét router, Layer 3 switch vagy routing funkcióval rendelkező tűzfal is betöltheti.

### Gyakorlati felhasználás

A routerek többek között vállalati telephelyek összekapcsolására, internetkapcsolat biztosítására és különböző IP-hálózatok közötti forgalom továbbítására használhatók.

> **CCNA vizsgafókusz:** míg a Layer 2 switch MAC-címek alapján továbbít egy Layer 2 hálózaton belül, addig a router IP-címek alapján továbbít különböző hálózatok között.

**Kapcsolódó későbbi tananyag:** Routing Fundamentals, Static Routing, Dynamic Routing.

---

## 8. Firewalls – Tűzfalak

### Definíció

A **tűzfal** (*Firewall*) olyan fizikai vagy virtuális hálózatbiztonsági eszköz, amely előre meghatározott biztonsági szabályok (*Security Policies*) alapján engedélyezi vagy tiltja a hálózati forgalmat.

### Feladata és alapvető működése

A tűzfal ellenőrzi az áthaladó hálózati forgalmat, és meghatározza, hogy az adott kommunikáció megfelel-e a konfigurált biztonsági szabályoknak.

A döntést többek között a forrás és cél IP-cím, portszám, protokoll, kapcsolatállapot vagy alkalmazás alapján hozhatja meg.

### Stateless és Stateful Firewall

| Típus | Működés |
|---|---|
| Stateless Firewall | Az egyes csomagokat önállóan vizsgálja, a kapcsolat állapotának követése nélkül |
| Stateful Firewall | Nyilvántartja az aktív kapcsolatok állapotát, és ezt is figyelembe veszi a forgalom ellenőrzésekor |

### Next-Generation Firewall (NGFW)

A következő generációs tűzfal a hagyományos forgalomszűrés mellett fejlettebb biztonsági funkciókkal rendelkezhet, például alkalmazásfelismeréssel, mélyebb forgalomelemzéssel és integrált támadásmegelőzéssel (IPS).

### IDS és IPS

| Technológia | Feladata |
|---|---|
| IDS – Intrusion Detection System | Gyanús vagy rosszindulatú hálózati tevékenység felismerése és riasztás generálása |
| IPS – Intrusion Prevention System | Rosszindulatú hálózati tevékenység felismerése és aktív blokkolása |

### Gyakorlati felhasználás

A tűzfalak nemcsak a vállalati hálózat és az internet között helyezkedhetnek el, hanem a belső hálózati szegmensek között is. Például megakadályozhatják, hogy a vendéghálózathoz csatlakozó felhasználók hozzáférjenek a vállalat belső szervereihez.

> **CCNA vizsgafókusz:** a router elsődleges feladata az útvonalválasztás, a tűzfalé pedig a hálózati forgalom biztonsági szabályozása.

**Kapcsolódó későbbi tananyag:** Security Fundamentals, ACL, Network Security.

---

## 9. A hálózati eszközök együttes működése

```mermaid
graph TD
  INET((Internet)) --- R[Router]
  R --- FW[Tűzfal]
  FW --- SW[Switch]
  SW --- PC1[Kliens 1]
  SW --- PC2[Kliens 2]
  SW --- SRV[Szerver]
```

*Egyszerűsített vállalati hálózati topológia.*

Ebben a hálózatban a kliensek és a szerver a switchhez csatlakoznak. A switch biztosítja a helyi kommunikációt, a tűzfal szabályozza a rajta áthaladó forgalmat, a router pedig kapcsolatot biztosít a külső hálózatok felé.

A valós vállalati infrastruktúrák ennél összetettebbek lehetnek, és egyetlen hálózati eszköz több különböző funkciót is elláthat.

---

## 10. Összefoglalás – CCNA vizsgafókusz

| Eszköz | Elsődleges feladat | Működési alap |
|---|---|---|
| Client | Szolgáltatás igénybevétele | Request |
| Server | Szolgáltatás biztosítása | Response |
| Layer 2 Switch | Helyi hálózati kommunikáció | MAC Address |
| Layer 3 Switch | Switching és routing | MAC és IP Address |
| Router | Különböző IP-hálózatok összekapcsolása | IP Address |
| Firewall | Hálózati forgalom szabályozása | Security Policies |
| IDS | Támadások felismerése | Detection |
| IPS | Támadások felismerése és blokkolása | Prevention |

### Legfontosabb megjegyzendő ismeretek

- A kliens és a szerver az adott kommunikációban betöltött **szerepet** jelöli.
- A Layer 2 switch Ethernet-kereteket továbbít **MAC-címek** alapján.
- A router IP-csomagokat továbbít a **cél IP-cím** alapján.
- A Layer 3 switch switchingre és routingra egyaránt képes.
- A tűzfal biztonsági szabályok alapján engedélyezi vagy tiltja a forgalmat.
- A Stateful Firewall nyilvántartja a kapcsolatok állapotát.
- Az IDS felismeri a támadásokat, az IPS aktívan blokkolni is képes azokat.

> **Kapcsolódó későbbi tananyag:** Day 2 – Interfaces and Cables · Day 3 – OSI Model & TCP/IP · Ethernet LAN Switching (Day 5–6) · Routing Fundamentals (Day 11).

---

## Quiz – Ellenőrző kérdések

**1.** Melyik eszköz továbbít forgalmat **különböző hálózatok** között, IP-cím alapján?
- A) Switch
- B) Router
- C) Hub
- D) Access point

<details><summary>Megoldás</summary>

**B) Router** – A **router** köti össze a hálózatokat (L3); a switch egy LAN-on belül kapcsol.

</details>

**2.** Melyik eszköz köti össze a végeszközöket **ugyanazon a LAN-on** belül, és jellemzően nagy portszámú?
- A) Router
- B) Firewall
- C) Switch
- D) Szerver

<details><summary>Megoldás</summary>

**C) Switch** – A **switch** sok porttal rendelkezik, és a LAN-on belül továbbít.

</details>

**3.** Mi a **kliens** szerepe a kliens–szerver modellben?
- A) Szolgáltatást nyújt más eszközöknek
- B) Szolgáltatást kér egy másik eszköztől
- C) Hálózatokat köt össze
- D) Forgalmat szűr

<details><summary>Megoldás</summary>

**B) Szolgáltatást kér egy másik eszköztől** – A kliens **kér**, a szerver **kiszolgál** – ugyanaz a gép lehet egyszerre mindkettő.

</details>

**4.** Mi a különbség az IDS és az IPS között?
- A) Nincs különbség
- B) Az IDS csak felismeri és riaszt, az IPS aktívan blokkol is
- C) Az IPS csak riaszt, az IDS blokkol
- D) Az IDS a routeren, az IPS a switchen fut

<details><summary>Megoldás</summary>

**B) Az IDS csak felismeri és riaszt, az IPS aktívan blokkol is** – Az **IDS** (Detection) felismer és jelez, az **IPS** (Prevention) meg is akadályozza a támadást.

</details>

**5.** Mit jelent a **Next-Generation Firewall** (NGFW)?
- A) Csak port és IP alapján szűrő tűzfal
- B) Fejlettebb tűzfal: alkalmazásfelismerés, IPS, mélyebb csomagvizsgálat
- C) Vezeték nélküli tűzfal
- D) Szoftveres router

<details><summary>Megoldás</summary>

**B) Fejlettebb tűzfal: alkalmazásfelismerés, IPS, mélyebb csomagvizsgálat** – Az **NGFW** a hagyományos szűrésen túl alkalmazásszintű felismerést és behatolásvédelmet is végez.

</details>

> 🧪 **Gyakorold:** [Day 1 Lab – Packet Tracer Introduction](lab/LAB.md)

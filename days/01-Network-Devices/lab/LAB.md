# Day 1 Lab – Packet Tracer Introduction (Ismerkedés a Packet Tracerrel)

| | |
|---|---|
| **Kapcsolódó elmélet** | [Day 1 – Network Devices](../README.md) |
| **Lab fájl** | [`Day01_Lab_Packet_Tracer_Introduction.pkt`](Day01_Lab_Packet_Tracer_Introduction.pkt) (Jeremy's IT Lab) |
| **Eszköz** | Cisco Packet Tracer 7.2 vagy újabb |
| **Becsült idő** | 20–30 perc |
| **Cél** | A Packet Tracer kezelőfelületének megismerése: eszközök elhelyezése, elnevezése és összekötése, egy kétirodás vállalati hálózat megépítése. |

---

## Hogyan oldd meg?

1. **Telepítsd a Cisco Packet Tracert.** Ingyenes, csak egy Cisco Networking Academy (NetAcad) fiók kell hozzá: [netacad.com – Packet Tracer](https://www.netacad.com/cisco-packet-tracer). Windowsra, macOS-re és Linuxra is van. Első indításkor a NetAcad-fiókoddal kell bejelentkezni.
2. **Nyisd meg a lab fájlt:** *File → Open* → `Day01_Lab_Packet_Tracer_Introduction.pkt`. A munkaterületen csak egy „The Internet” nevű router és két felirat (*New York Branch*, *Tokyo Branch*) van, a többit neked kell felépítened.
3. **Oldd meg a feladatot önállóan.** A megoldást csak utána nyisd le.
4. **Mentsd el** a saját megoldásodat külön néven (pl. `Day01_Lab_megoldas.pkt`).

### A Packet Tracer felülete dióhéjban

| Terület | Mire való? |
|---|---|
| **Bal alsó eszközsáv** | Eszközkategóriák: *Network Devices* (routerek, switchek, tűzfalak), *End Devices* (PC, laptop, szerver), *Connections* (kábelek) |
| **Munkaterület (Logical)** | Ide húzod az eszközöket |
| **Eszközre kattintás** | Megnyílik az ablaka: *Physical* (modulok), *Config* (grafikus beállítás), *CLI* / *Desktop* |
| **Eszköz neve** | A név alatti feliratra kattintva átnevezhető |
| **Jobb alsó sarok** | *Realtime* és *Simulation* mód váltása (Day 3-ban lesz fontos) |

---

## Feladat

Építsd meg a **Day 1 videó 16:40-es pontján** látható hálózati ábrát.

**Használandó eszközök:**

| Eszköz | Darab | Hol találod? |
|---|---|---|
| Cisco **2911** router | 2 | Network Devices → Routers |
| Cisco **2960** switch | 2 | Network Devices → Switches |
| Cisco **ASA 5505** tűzfal | 2 | Network Devices → Security |
| PC | 2 | End Devices |
| Server | 2 | End Devices |
| Laptop („attacker”) | 1 | End Devices |

**Kábelezés:** most még a Packet Tracer **„Automatically Choose Connection Type”** (villám ikon) funkciójával kösd össze az eszközöket. A kábeltípusok kiválasztását a Day 2 labban gyakorolod.

> **Tipp:** nevezd el az eszközöket értelmesen (pl. `NY-R1`, `NY-FW1`, `NY-SW1`, `NY-PC1`, `NY-SRV1`, `TK-R1` …). Ez már most jó szokás.

---

## Megoldás

<details>
<summary><b>Kattints a megoldás megjelenítéséhez</b> (előbb próbáld meg magad!)</summary>

### Topológia

Mindkét iroda ugyanúgy épül fel: a router köti az irodát az internethez, mögötte a tűzfal védi a belső hálózatot, a switchre pedig a végponti eszközök csatlakoznak. A támadó laptop az internetre csatlakozik.

```mermaid
flowchart TB
    NET(("The Internet"))
    ATT["Laptop<br/>(attacker)"] --- NET

    subgraph NY["New York Branch"]
      NYR["Router 2911"] --- NYFW["Firewall ASA 5505"] --- NYSW["Switch 2960"]
      NYSW --- NYPC["PC"]
      NYSW --- NYSRV["Server"]
    end

    subgraph TK["Tokyo Branch"]
      TKR["Router 2911"] --- TKFW["Firewall ASA 5505"] --- TKSW["Switch 2960"]
      TKSW --- TKPC["PC"]
      TKSW --- TKSRV["Server"]
    end

    NET --- NYR
    NET --- TKR
```

> Ha a videó ábráján valamelyik eszköz máshol áll, a videó a mérvadó. A lényeg az eszközök szerepe: router az internet felé, tűzfal a belső hálózat előtt, switch a végpontoknak.

### Lépések

1. Húzd be az eszközöket a megfelelő irodafelirat alá (a 2911 a *Routers*, a 2960 a *Switches*, az ASA 5505 a *Security* kategóriában van).
2. Nevezd át őket.
3. Válaszd a *Connections* alatt a villám ikont (**Automatically Choose Connection Type**), és kösd össze az eszközöket az ábra szerint: kattints az egyik, majd a másik eszközre.
4. Ellenőrizd, hogy minden eszköz csatlakozik-e.

</details>

---

## Ellenőrzés

- Minden eszköz a helyén van és el van nevezve.
- Minden kapcsolat be van húzva (két irodában 2×5 eszköz, plusz az internet és a támadó).
- A kábelvégek színe: a **switch–PC/szerver** kapcsolatok idővel **zöldre** váltanak. A **router felőli** vég **piros**, mert a router interfészei alapból le vannak tiltva (`shutdown`). Ez most normális, a Day 8 labban kapcsolod be őket.

---

## Mit tanultam?

- Hogyan kell eszközt elhelyezni, átnevezni és összekötni a Packet Tracerben.
- Egy tipikus telephely felépítése: **router → tűzfal → switch → végpontok**.
- A router az irodát a külső hálózattal (internet, WAN) köti össze, a tűzfal szűri a forgalmat, a switch a helyi eszközöket kapcsolja össze.

> **Saját jegyzet:** ide írd, mi volt szokatlan a Packet Tracerben.

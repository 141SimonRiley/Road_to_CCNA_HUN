# Day 60 – JSON, XML & YAML (Adatformátumok)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 60 |
| **Témakör** | Automation and Programmability – adatszerializálás |
| **Forrás** | [Day 60 – JSON, XML & YAML](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az adatszerializálás céljának, valamint a JSON (adattípusok, objektum, tömb, szintaxis), az XML és a YAML formátum felépítésének és felismerésének elsajátítása; JSON példák értelmezése és hibáinak megtalálása. |

> **Videó fejezetei:** Introduction · Things we'll cover · Data Serialization · JSON · XML · YAML · Things we covered · Quiz 1–10

---

## Tartalom

1. [Data Serialization – Adatszerializálás](#1-data-serialization--adatszerializálás)
2. [JSON – JavaScript Object Notation](#2-json--javascript-object-notation)
3. [XML – Extensible Markup Language](#3-xml--extensible-markup-language)
4. [YAML – YAML Ain't Markup Language](#4-yaml--yaml-aint-markup-language)
5. [Összehasonlítás – Ugyanaz az adat háromféleképpen](#5-összehasonlítás--ugyanaz-az-adat-háromféleképpen)
6. [Quiz 1–10 – Gyakorló feladatok (a videó kvízei alapján)](#6-quiz-110--gyakorló-feladatok-a-videó-kvízei-alapján)
7. [Network Engineer szempont – Adatformátumok a gyakorlatban](#7-network-engineer-szempont--adatformátumok-a-gyakorlatban)
8. [Összefoglalás – CCNA vizsgafókusz](#8-összefoglalás--ccna-vizsgafókusz)
9. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. Data Serialization – Adatszerializálás

- **Data serialization:** az adatok (változók, objektumok) **szabványos formátumba** alakítása, hogy **tárolhatók** és **továbbíthatók** legyenek, majd a túloldalon (akár más programozási nyelven) **visszaalakíthatók**.
- Pl. egy Python program egy REST API-n keresztül kér adatot a controllertől: a válasz **JSON**, amit Python **dictionary**-vé alakítunk.

| Formátum | Jellemző használat |
|---|---|
| **JSON** | REST API-k (pl. Catalyst Center), RESTCONF |
| **XML** | NETCONF, régebbi API-k, RESTCONF |
| **YAML** | **Ansible** playbookok, konfigurációs fájlok |

---

## 2. JSON – JavaScript Object Notation

Nyílt szabvány, **ember által is olvasható**. A **whitespace nem számít** (szabadon tördelhető).

**Adattípusok:**

| Típus | Példa | Megjegyzés |
|---|---|---|
| **String** | `"GigabitEthernet1/0/1"` | **Dupla** idézőjel kötelező |
| **Number** | `1500`, `-3.5` | Idézőjel nélkül |
| **Boolean** | `true`, `false` | Kisbetűvel, idézőjel nélkül |
| **Null** | `null` | Kisbetűvel |
| **Object** | `{"key": value, ...}` | Rendezetlen **key:value** párok; a **kulcs mindig string**; `{}` |
| **Array** | `[value1, value2]` | **Rendezett** értéklista; az értékek típusa vegyes lehet; `[]` |

Az **object** és **array** a strukturált típusok, a többi primitív.

```json
{
  "interfaces": [
    {
      "name": "GigabitEthernet1/0/1",
      "enabled": true,
      "ipv4_address": "192.168.1.1",
      "mtu": 1500,
      "description": null
    },
    {
      "name": "GigabitEthernet1/0/2",
      "enabled": false,
      "ipv4_address": "unassigned",
      "mtu": 1500,
      "description": "Uplink to SW2"
    }
  ]
}
```

**Gyakori szintaxishibák:** hiányzó vagy felesleges **vessző** (az utolsó elem után **nincs** vessző), szimpla idézőjel, idézőjel nélküli kulcs, `True` nagybetűvel.

---

## 3. XML – Extensible Markup Language

- Eredetileg dokumentumok/adatok leírására; **kevésbé olvasható**, mint a JSON.
- **Whitespace nem számít.**
- Felépítés: **tagek** – `<key>value</key>`; nyitó és záró tag.

```xml
<interfaces>
  <interface>
    <name>GigabitEthernet1/0/1</name>
    <enabled>true</enabled>
    <ipv4_address>192.168.1.1</ipv4_address>
    <mtu>1500</mtu>
  </interface>
</interfaces>
```

---

## 4. YAML – YAML Ain't Markup Language

- Nagyon **ember által olvasható**; az **Ansible** használja.
- **A whitespace (behúzás) SZÁMÍT!** – a behúzás határozza meg a szerkezetet (mint a Pythonban).
- A fájl gyakran `---` sorral kezdődik.
- Lista elemei: `-` jellel. Kulcs-érték: `key: value`. A stringeknek nem kell idézőjel (de lehet).

```yaml
---
interfaces:
  - name: GigabitEthernet1/0/1
    enabled: true
    ipv4_address: 192.168.1.1
    mtu: 1500
  - name: GigabitEthernet1/0/2
    enabled: false
    ipv4_address: unassigned
    mtu: 1500
```

---

## 5. Összehasonlítás – Ugyanaz az adat háromféleképpen

| | JSON | XML | YAML |
|---|---|---|---|
| Felismerés | `{ }`, `[ ]`, `"key": value` | `<tag>value</tag>` | `key: value`, `- elem`, `---` |
| Whitespace számít? | ❌ | ❌ | ✅ (behúzás) |
| Olvashatóság | Jó | Gyengébb (sok tag) | Legjobb |
| Fő felhasználás | REST API | NETCONF | Ansible |

---

## 6. Quiz 1–10 – Gyakorló feladatok (a videó kvízei alapján)

> A videó 10 kvízéhez hasonló **saját** feladatok.

### Quiz 1

Milyen adattípus: `"true"` és `true`?

<details><summary>Megoldás</summary>

`"true"` = **string**, `true` = **boolean**.

</details>

### Quiz 2

Hány elemű az alábbi array, és milyen típusúak az elemei? `["R1", 15, false, null, {"vlan": 10}]`

<details><summary>Megoldás</summary>

**5 elem:** string, number, boolean, null, object.

</details>

### Quiz 3

Mi a hiba? `{"hostname": "SW1", "vlans": [10, 20, 30],}`

<details><summary>Megoldás</summary>

Az utolsó elem után **felesleges vessző** áll.

</details>

### Quiz 4

Mi a hiba? `{'hostname': 'SW1'}`

<details><summary>Megoldás</summary>

JSON-ban **dupla idézőjel** kötelező a stringekhez (kulcsokhoz is).

</details>

### Quiz 5

Mi a hiba? `{hostname: "SW1", "uptime": 100}`

<details><summary>Megoldás</summary>

A **kulcsnak stringnek** kell lennie: `"hostname"`.

</details>

### Quiz 6

Melyik formátumban számít a behúzás?

<details><summary>Megoldás</summary>

**YAML.**

</details>

### Quiz 7

Melyik formátum ez? `<vlan><id>10</id><name>USERS</name></vlan>`

<details><summary>Megoldás</summary>

**XML.**

</details>

### Quiz 8

Melyik formátum ez?
```text
- id: 10
  name: USERS
```

<details><summary>Megoldás</summary>

**YAML** (lista egy elemmel, amely két key:value párt tartalmaz).

</details>

### Quiz 9

Mi a különbség a JSON object és array között?

<details><summary>Megoldás</summary>

Az **object** rendezetlen key:value párok `{}`-ben; az **array** rendezett értéklista `[]`-ben.

</details>

### Quiz 10

Az alábbi JSON-ban milyen értéke van a második interfész `enabled` kulcsának? `{"interfaces":[{"name":"g0/0","enabled":true},{"name":"g0/1","enabled":false}]}`

<details><summary>Megoldás</summary>

`false` (boolean).

</details>

---

## 7. Network Engineer szempont – Adatformátumok a gyakorlatban

- Sok Cisco IOS parancs kimenete kérhető strukturáltan: pl. NX-OS `show ... | json`; IOS-XE-n a RESTCONF JSON/XML-t ad.
- Pythonban: `import json` → `json.loads()` (string → dict), `json.dumps()` (dict → string); YAML-hoz `pyyaml`.
- JSON ellenőrzéshez használj validátort (pl. `python -m json.tool fajl.json`), YAML-nál figyelj a **szóközökre (tab tilos!)**.

---

## 8. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Data serialization | Adatok szabványos formátumba alakítása tárolásra/továbbításra |
| JSON típusok | string, number, boolean, null (primitív), object, array (strukturált) |
| JSON object | `{}` rendezetlen key:value; kulcs = string |
| JSON array | `[]` rendezett értéklista |
| JSON szintaxis | Dupla idézőjel, vessző az elemek között (utolsó után nem), `true/false/null` kisbetűvel |
| XML | `<tag>value</tag>`, whitespace nem számít, NETCONF |
| YAML | Behúzás számít, `-` lista, `key: value`, `---`, Ansible |

### Legfontosabb megjegyzendő ismeretek

- Ismerd fel a három formátumot ránézésre!
- JSON: **6 adattípus**, és a tipikus szintaxishibák.
- **YAML-ban a whitespace számít**, JSON-ban és XML-ben nem.

> **Kapcsolódó későbbi tananyag:** Day 61 – REST APIs · Day 63 – Ansible (YAML playbookok).

---

## Quiz – Ellenőrző kérdések

**1.** Melyik **nem** érvényes JSON adattípus?
- A) Object
- B) Array
- C) Tuple
- D) Boolean

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik formátumban jelentős a whitespace?
- A) JSON
- B) XML
- C) YAML
- D) Egyikben sem

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** Melyik érvényes JSON?
- A) `{"vlan": 10, "name": "USERS",}`
- B) `{"vlan": 10, "name": "USERS"}`
- C) `{vlan: 10, name: "USERS"}`
- D) `{"vlan": 10 "name": "USERS"}`

<details><summary>Megoldás</summary>

**B)**

</details>

**4.** Melyik eszköz használja a YAML-t a konfigurációs fájljaihoz (playbook)?
- A) Puppet
- B) Ansible
- C) Chef
- D) SNMP

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Milyen zárójel jelöl JSON arrayt?
- A) `{}`
- B) `[]`
- C) `()`
- D) `<>`

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

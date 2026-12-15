# Day 61 – REST APIs (REST API-k)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 61 |
| **Témakör** | Automation and Programmability – REST API, CRUD, HTTP |
| **Forrás** | [Day 61 – REST APIs](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | Az API-k szerepének, a CRUD műveletek és HTTP verbek megfeleltetésének, a HTTP kérés és válasz felépítésének (URI, header, státuszkódok), a REST architektúra jellemzőinek (client-server, stateless, cacheable), valamint a Cisco DevNet és a Catalyst Center (DNAC) API hívásainak megértése. |

> **Videó fejezetei:** Introduction · Things we'll cover · API review · CRUD · HTTP verbs · HTTP Request · HTTP Response · REST APIs · REST: Client-Server · REST: Stateless · Cacheable or Non-Cacheable · Cisco DevNet · API Calls to DNAC · Things we covered · Quiz 1–5

---

## Tartalom

1. [API Review – API áttekintés](#1-api-review--api-áttekintés)
2. [CRUD & HTTP Verbs – Műveletek és HTTP metódusok](#2-crud--http-verbs--műveletek-és-http-metódusok)
3. [HTTP Request – HTTP kérés](#3-http-request--http-kérés)
4. [HTTP Response – HTTP válasz és státuszkódok](#4-http-response--http-válasz-és-státuszkódok)
5. [REST APIs – A REST architektúra jellemzői](#5-rest-apis--a-rest-architektúra-jellemzői)
6. [Cisco DevNet & API Calls to DNAC – Gyakorlat](#6-cisco-devnet--api-calls-to-dnac--gyakorlat)
7. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#7-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)
8. [Network Engineer szempont – API-k a mindennapokban](#8-network-engineer-szempont--api-k-a-mindennapokban)
9. [Összefoglalás – CCNA vizsgafókusz](#9-összefoglalás--ccna-vizsgafókusz)
10. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

## 1. API Review – API áttekintés

- **API** (Application Programming Interface): szoftveres interfész, amely lehetővé teszi, hogy **alkalmazások egymással kommunikáljanak**.
- SDN-ben: **NBI** (controller ↔ alkalmazások, tipikusan **REST**) és **SBI** (controller ↔ eszközök).
- A REST API-k **HTTP**-t (gyakorlatban **HTTPS**-t) használnak, az adat általában **JSON** (vagy XML).

---

## 2. CRUD & HTTP Verbs – Műveletek és HTTP metódusok

**CRUD:** az adatokon végezhető négy alapművelet.

| CRUD művelet | Jelentés | HTTP verb |
|---|---|---|
| **Create** | Új adat létrehozása | **POST** |
| **Read** | Adat lekérdezése | **GET** |
| **Update** | Meglévő adat módosítása | **PUT** (teljes csere), **PATCH** (részleges módosítás) |
| **Delete** | Adat törlése | **DELETE** |

> Vizsgán a CRUD ↔ HTTP verb párosítás nagyon gyakori kérdés!

---

## 3. HTTP Request – HTTP kérés

| Rész | Tartalom |
|---|---|
| **HTTP verb** | GET, POST, PUT, PATCH, DELETE |
| **URI** (Uniform Resource Identifier) | Melyik **erőforrás**: `https://sandboxdnac.cisco.com/dna/intent/api/v1/network-device` |
| **Headers** | Kiegészítő információk: pl. `Accept: application/json` (milyen formátumot kérünk), `Content-Type`, `X-Auth-Token` (hitelesítés) |
| **Body** (opcionális) | A küldött adat – pl. POST/PUT esetén JSON |

**URI felépítése:**

```text
https://sandboxdnac.cisco.com/dna/intent/api/v1/network-device
└scheme┘ └─────authority────┘└────────────path────────────────┘
```

---

## 4. HTTP Response – HTTP válasz és státuszkódok

A válasz tartalmaz egy **status code**-ot, headereket és (gyakran) egy JSON body-t.

| Osztály | Jelentés | Példák |
|---|---|---|
| **1xx** | Informational | **102 Processing** |
| **2xx** | Successful | **200 OK**, **201 Created**, 204 No Content |
| **3xx** | Redirection | **301 Moved Permanently**, 302 Found |
| **4xx** | Client error | **400 Bad Request**, **401 Unauthorized**, **403 Forbidden**, **404 Not Found** |
| **5xx** | Server error | **500 Internal Server Error**, 503 Service Unavailable |

---

## 5. REST APIs – A REST architektúra jellemzői

**REST** = **RE**presentational **S**tate **T**ransfer – nem protokoll, hanem **architektúra-stílus**. A RESTful API 6 kritériuma: uniform interface, **client-server**, **stateless**, **cacheable or non-cacheable**, layered system, code-on-demand (opcionális).

| Jellemző | Magyarázat |
|---|---|
| **Client-server** | A kliens kérést küld, a szerver válaszol; a kettő **egymástól függetlenül** fejleszthető |
| **Stateless** | Minden kérés **önálló** – a szerver nem tárol munkamenet-állapotot a kérések között; minden kérésben benne kell lennie a szükséges infónak (pl. **auth token** minden kérésben) |
| **Cacheable or non-cacheable** | A válaszban jelölni kell, hogy **tárolható-e** (cache) – a cache gyorsít, csökkenti a terhelést |

> Hasonlat: a **TCP stateful** (kapcsolat), a **REST stateless** – bár a REST HTTP-t használ TCP fölött.

---

## 6. Cisco DevNet & API Calls to DNAC – Gyakorlat

- **Cisco DevNet:** a Cisco fejlesztői platformja – dokumentáció, tanulási anyagok, ingyenes **sandboxok** (pl. Always-On Catalyst Center sandbox).
- A hívások kipróbálásához pl. **Postman** (GUI-s API kliens) vagy Python `requests` modul.

**1. lépés – hitelesítés, token kérése:**

```text
POST https://sandboxdnac.cisco.com/dna/system/api/v1/auth/token
Header: Authorization: Basic <base64(username:password)>
Válasz (200 OK):  {"Token": "eyJhbGciOi..."}
```

**2. lépés – eszközlista lekérdezése a tokennel:**

```text
GET https://sandboxdnac.cisco.com/dna/intent/api/v1/network-device
Header: X-Auth-Token: eyJhbGciOi...
        Accept: application/json
Válasz (200 OK): {"response": [{"hostname": "...", "managementIpAddress": "...", ...}], "version": "1.0"}
```

```mermaid
sequenceDiagram
    participant C as Kliens (Postman/Python)
    participant D as Catalyst Center (DNAC)
    C->>D: POST /auth/token (Basic auth)
    D->>C: 200 OK + Token
    C->>D: GET /network-device (X-Auth-Token)
    D->>C: 200 OK + JSON eszközlista
```

---

## 7. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik HTTP verb tartozik a CRUD **Create** műveletéhez?

<details><summary>Megoldás</summary>

**POST.**

</details>

### Quiz 2

Egy API hívásra **401**-es választ kapsz. Mi lehet a gond?

<details><summary>Megoldás</summary>

**Unauthorized** – hiányzik vagy érvénytelen a hitelesítés (pl. lejárt token).

</details>

### Quiz 3

Mit jelent, hogy a REST **stateless**?

<details><summary>Megoldás</summary>

A szerver nem tárolja a kliens állapotát a kérések között – minden kérés önmagában tartalmaz minden szükséges információt (pl. tokent).

</details>

### Quiz 4

Mi a különbség a PUT és a PATCH között?

<details><summary>Megoldás</summary>

A **PUT** a teljes erőforrást lecseréli, a **PATCH** csak részlegesen módosítja.

</details>

### Quiz 5

Melyik státuszkód jelzi, hogy egy POST sikeresen létrehozott egy új erőforrást?

<details><summary>Megoldás</summary>

**201 Created.**

</details>

---

## 8. Network Engineer szempont – API-k a mindennapokban

- Szinte minden modern platform (Catalyst Center, Meraki Dashboard, ISE, tűzfalak, felhő) REST API-t kínál – a GUI is gyakran ezt hívja a háttérben.
- Pythonban: `requests.get(url, headers=headers, verify=True).json()`.
- **Soha ne tárold** a jelszót/tokent a szkriptben – környezeti változó vagy vault.
- Figyelj a **rate limit**-re (429 Too Many Requests) és a lapozásra (pagination).

---

## 9. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| CRUD ↔ HTTP | Create = POST, Read = GET, Update = PUT/PATCH, Delete = DELETE |
| HTTP kérés | Verb + URI + headers + (body) |
| URI | scheme + authority + path |
| Státuszkódok | 1xx info, **2xx siker** (200, 201), 3xx átirányítás, **4xx kliens hiba** (400, 401, 403, 404), **5xx szerver hiba** (500) |
| REST | Client-server, **stateless**, cacheable/non-cacheable (+ uniform interface, layered, code-on-demand) |
| DNAC API | Token (POST auth) → `X-Auth-Token` headerrel GET |
| DevNet | Cisco fejlesztői platform, sandboxok |

### Legfontosabb megjegyzendő ismeretek

- **CRUD ↔ HTTP verb** párosítás.
- **Státuszkód-osztályok** és a gyakori kódok.
- REST: **client-server, stateless, cacheable**.

> **Kapcsolódó későbbi tananyag:** Day 62 – SDN (Catalyst Center) · Day 63 – Ansible, Puppet, Chef.

---

## Quiz – Ellenőrző kérdések

**1.** Melyik HTTP verb felel meg a CRUD **Read** műveletnek?
- A) POST
- B) GET
- C) PUT
- D) PATCH

<details><summary>Megoldás</summary>

**B)**

</details>

**2.** Melyik státuszkód-osztály jelzi a **kliens** hibáját?
- A) 2xx
- B) 3xx
- C) 4xx
- D) 5xx

<details><summary>Megoldás</summary>

**C)**

</details>

**3.** Melyik **nem** REST jellemző?
- A) Client-server
- B) Stateless
- C) Stateful munkamenet a szerveren
- D) Cacheable or non-cacheable

<details><summary>Megoldás</summary>

**C)**

</details>

**4.** Melyik HTTP verb módosít **részlegesen** egy erőforrást?
- A) PUT
- B) PATCH
- C) POST
- D) GET

<details><summary>Megoldás</summary>

**B)**

</details>

**5.** Mit jelent a **404** státuszkód?
- A) Unauthorized
- B) Forbidden
- C) Not Found
- D) Internal Server Error

<details><summary>Megoldás</summary>

**C)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

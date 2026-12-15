# Day 63 – Ansible, Puppet & Chef + Infrastructure as Code (Konfigurációkezelés, IaC)

| | |
|---|---|
| **Tananyag** | Jeremy's IT Lab – CCNA Day 63 (2 videó) |
| **Témakör** | Automation and Programmability – konfigurációkezelő eszközök, Infrastructure as Code, Terraform |
| **Forrás** | [Day 63 – Ansible, Puppet & Chef / Infrastructure as Code](https://www.youtube.com/playlist?list=PLxbwE86jKRgMpuZuLBivzlM8s2Dk5lXBQ) |
| **Tanulási cél** | A configuration drift és a configuration provisioning fogalmának, az Ansible, Puppet és Chef működésének és összehasonlításának (agent/agentless, push/pull, nyelv, fájltípusok, portok), valamint az Infrastructure as Code (provisioning vs management, mutable vs immutable, procedural vs declarative) és a Terraform szerepének megértése. |

> **Part 1 fejezetei:** Introduction · Things we'll cover · Configuration drift · Configuration provisioning · Configuration management tools · Ansible · Puppet · Chef · Ansible, Puppet, Chef comparison · Things we covered · Quiz 1–5
>
> **Part 2 fejezetei:** Introduction · Infrastructure as Code · Provisioning vs management · Mutable vs immutable infrastructure · Procedural vs declarative · Terraform · Summary · Quiz 1–3 · Outro

---

## Tartalom

**1. rész – Ansible, Puppet & Chef**

1. [Configuration Drift – Konfigurációs eltérés](#1-configuration-drift--konfigurációs-eltérés)
2. [Configuration Provisioning – Konfiguráció kiosztása](#2-configuration-provisioning--konfiguráció-kiosztása)
3. [Configuration Management Tools – Konfigurációkezelő eszközök](#3-configuration-management-tools--konfigurációkezelő-eszközök)
4. [Ansible](#4-ansible)
5. [Puppet](#5-puppet)
6. [Chef](#6-chef)
7. [Ansible, Puppet, Chef Comparison – Összehasonlítás](#7-ansible-puppet-chef-comparison--összehasonlítás)
8. [Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)](#8-quiz-15--gyakorló-feladatok-a-videó-kvízei-alapján)

**2. rész – Infrastructure as Code**

9. [Infrastructure as Code – Az infrastruktúra kódként](#9-infrastructure-as-code--az-infrastruktúra-kódként)
10. [Provisioning vs Management – Kiépítés vs kezelés](#10-provisioning-vs-management--kiépítés-vs-kezelés)
11. [Mutable vs Immutable Infrastructure – Módosítható vs megváltoztathatatlan](#11-mutable-vs-immutable-infrastructure--módosítható-vs-megváltoztathatatlan)
12. [Procedural vs Declarative – Procedurális vs deklaratív](#12-procedural-vs-declarative--procedurális-vs-deklaratív)
13. [Terraform](#13-terraform)
14. [Quiz 1–3 – Gyakorló feladatok (a 2. videó kvízei alapján)](#14-quiz-13--gyakorló-feladatok-a-2-videó-kvízei-alapján)

**Lezárás**

15. [Network Engineer szempont – Melyiket válasszam?](#15-network-engineer-szempont--melyiket-válasszam)
16. [Összefoglalás – CCNA vizsgafókusz](#16-összefoglalás--ccna-vizsgafókusz)
17. [Quiz – Ellenőrző kérdések](#quiz--ellenőrző-kérdések)

---

# 1. rész – Ansible, Puppet & Chef

## 1. Configuration Drift – Konfigurációs eltérés

- **Configuration drift:** az egyes eszközök konfigurációja idővel **eltér** a szabványtól/egymástól – egyedi, kézi módosítások, hibajavítások, dokumentálatlan változtatások miatt.
- Megoldás: **szabványos konfigurációs sablonok**, a konfigurációk **központi tárolása** és **verziókezelése** (pl. **Git**), automatikus eltérés-ellenőrzés és javítás.
- Kézzel ez nehéz – a konfigurációkezelő eszközök automatizálják.

---

## 2. Configuration Provisioning – Konfiguráció kiosztása

- **Configuration provisioning:** a konfiguráció **eszközökre juttatása** (új eszköz telepítése vagy módosítás).
- Hagyományosan: CLI, kézzel, eszközönként.
- Automatizálva: **sablon** (template, pl. **Jinja2**) + **változók** (eszközönként: hostname, IP-k) → eszközenkénti konfiguráció → automatikus telepítés.

```mermaid
flowchart LR
    T["Sablon (Jinja2)"] --> G["Konfiguráció-generálás"]
    V["Változók (YAML)<br/>hostname, IP, VLAN"] --> G
    G --> R1["R1 config"]
    G --> R2["R2 config"]
    G --> SW1["SW1 config"]
```

---

## 3. Configuration Management Tools – Konfigurációkezelő eszközök

A **configuration management tools** feladatai:
- **Provisioning** – konfiguráció telepítése
- **Drift detection & correction** – eltérések felderítése és javítása
- **Compliance** – szabályoknak való megfelelés ellenőrzése
- **Change tracking** – a változások nyomon követése, visszaállíthatóság

A három, CCNA-n tanult eszköz: **Ansible**, **Puppet**, **Chef** – eredetileg szerverekhez készültek, de hálózati eszközökhöz is használhatók.

---

## 4. Ansible

- Gyártó: **Red Hat**. Nyelv: **Python**.
- **Agentless** – a kezelt eszközökre **nem kell** agent; **SSH**-n (vagy NETCONF, API) csatlakozik.
- **Push** modell – a control node **kiküldi** a konfigurációt az eszközöknek.

| Fájl | Formátum | Szerep |
|---|---|---|
| **Playbook** | **YAML** | A „terv”: milyen feladatokat (task) hajtson végre, mely eszközökön |
| **Inventory** | INI, YAML… | A kezelt eszközök listája (és csoportjai) |
| **Templates** | **Jinja2** | Konfigurációs sablonok |
| **Variables** | **YAML** | Eszközönkénti változók |

```yaml
---
- name: VLAN-ok konfigurálása
  hosts: access_switches
  gather_facts: no
  tasks:
    - name: VLAN 10 létrehozása
      cisco.ios.ios_vlans:
        config:
          - vlan_id: 10
            name: USERS
        state: merged
```

---

## 5. Puppet

- Nyelv: **Ruby**.
- Tipikusan **agent-based** – a kezelt eszközökön **Puppet agent** fut (de agentless módban, proxy agenttel is működhet, ha az eszköz nem támogat agentet).
- **Pull** modell – az agent **lekéri** a konfigurációt a **Puppet master** szervertől. Port: **TCP 8140**.
- Saját **DSL** (Domain-Specific Language) a fájlokhoz.

| Fájl | Szerep |
|---|---|
| **Manifest** | Az eszköz kívánt konfigurációs állapota |
| **Template** | Sablon a manifestek generálásához |

---

## 6. Chef

- Nyelv: **Ruby**.
- **Agent-based** – a kezelt eszközökön **Chef client** fut.
- **Pull** modell – a client lekéri a konfigurációt a **Chef server**-től. Port: **TCP 10002**.
- A fájlok **Ruby-alapú DSL**-ben.

| Fájl | Szerep |
|---|---|
| **Resource** | Egy konfigurálandó elem („összetevő”) |
| **Recipe** | „Recept” – resource-ok sorozata, a kívánt állapot |
| **Cookbook** | Összetartozó recipe-k csoportja |
| **Run-list** | Rendezett lista: mely recipe-ket kell futtatni egy node-on |

---

## 7. Ansible, Puppet, Chef Comparison – Összehasonlítás

| | **Ansible** | **Puppet** | **Chef** |
|---|---|---|---|
| Írták | **Python** | **Ruby** | **Ruby** |
| Agent? | **Agentless** | Agent-based (vagy agentless) | Agent-based |
| Push/Pull | **Push** | **Pull** | **Pull** |
| Fő fájlok | **Playbook** (YAML), inventory | **Manifest** | **Recipe**, **cookbook** |
| Fájl nyelve | **YAML** | Saját DSL | **Ruby DSL** |
| Kommunikáció | **SSH** | **TCP 8140** | **TCP 10002** |

> Hálózati eszközökön az **Ansible** a legelterjedtebb, mert nem kell agentet telepíteni a routerekre/switchekre.

---

## 8. Quiz 1–5 – Gyakorló feladatok (a videó kvízei alapján)

> A videó kvízeihez hasonló **saját** feladatok.

### Quiz 1

Melyik eszköz agentless és push modellű?

<details><summary>Megoldás</summary>

**Ansible.**

</details>

### Quiz 2

Hogy hívják a Chef „receptjeinek” gyűjteményét?

<details><summary>Megoldás</summary>

**Cookbook.**

</details>

### Quiz 3

Milyen porton kommunikál a Puppet agent a masterrel?

<details><summary>Megoldás</summary>

**TCP 8140.**

</details>

### Quiz 4

Mi a configuration drift?

<details><summary>Megoldás</summary>

Az eszközök konfigurációjának fokozatos eltérése a szabványtól (kézi, dokumentálatlan változtatások miatt).

</details>

### Quiz 5

Milyen nyelven írják az Ansible playbookokat, és milyen nyelven a sablonokat?

<details><summary>Megoldás</summary>

Playbook: **YAML**; sablonok: **Jinja2**.

</details>

---

# 2. rész – Infrastructure as Code

## 9. Infrastructure as Code – Az infrastruktúra kódként

- **IaC (Infrastructure as Code):** az infrastruktúra (szerverek, hálózat, felhő-erőforrások) **kódként** – fájlokban – leírva, amely alapján automatikusan kiépül és kezelhető.
- Előnyei: **verziókezelés** (Git), ismételhetőség, konzisztencia, review, gyors kiépítés, kevesebb hiba, „dokumentáció” maga a kód.

---

## 10. Provisioning vs Management – Kiépítés vs kezelés

| | **Provisioning** (kiépítés) | **Configuration management** (kezelés) |
|---|---|---|
| Kérdés | **Létrehozni** az infrastruktúrát | A **meglévő** infrastruktúra konfigurációjának kezelése |
| Példa | VM-ek, virtuális hálózatok, felhő-erőforrások létrehozása | Szoftver telepítése, konfiguráció módosítása, drift javítása |
| Tipikus eszköz | **Terraform** | **Ansible**, Puppet, Chef |

> A kettő gyakran együtt: Terraform létrehozza a VM-et, Ansible bekonfigurálja.

---

## 11. Mutable vs Immutable Infrastructure – Módosítható vs megváltoztathatatlan

| | **Mutable** | **Immutable** |
|---|---|---|
| Változtatás | A meglévő erőforrást **helyben módosítjuk** | Nem módosítjuk – **újat építünk** az új konfigurációval, és a régit **lecseréljük/töröljük** |
| Előny | Gyors, kevés erőforrás | **Nincs drift**, konzisztens, könnyű visszaállás |
| Hátrány | Configuration drift kialakulhat | Több erőforrás, hosszabb kiépítés |
| Példa eszköz | Ansible, Puppet, Chef | Terraform (felhő), konténerek |

---

## 12. Procedural vs Declarative – Procedurális vs deklaratív

| | **Procedural** (imperatív) | **Declarative** (deklaratív) |
|---|---|---|
| Mit írunk le? | **Hogyan** – a lépések sorrendjét | **Mit** – a kívánt **végállapotot** |
| Ki dönti el a lépéseket? | Mi | Az eszköz |
| Példa | Python szkript, Chef (részben), Ansible (részben) | **Terraform**, Puppet, Ansible modulok `state:` paraméterrel |

> Hasonlat: procedurális = „fordulj jobbra, menj 200 m-t…”; deklaratív = „vigyél el a Keleti pályaudvarra”.

---

## 13. Terraform

- Gyártó: **HashiCorp**. **Provisioning** eszköz, elsősorban **felhő**-infrastruktúrához (AWS, Azure, GCP), de hálózati eszközökhöz is vannak **provider**-ek.
- **Deklaratív**, és jellemzően **immutable** megközelítés.
- **Agentless**, a platformok **API**-jait hívja.
- Nyelv: **HCL** (HashiCorp Configuration Language), fájlok: `.tf`.
- **State file** – nyilvántartja a kiépített erőforrások aktuális állapotát.

Munkafolyamat:

| Parancs | Feladat |
|---|---|
| `terraform init` | Inicializálás, providerek letöltése |
| `terraform plan` | Megmutatja, **mi változna** (kívánt vs aktuális állapot) |
| `terraform apply` | Végrehajtja a változásokat |
| `terraform destroy` | Lebontja az erőforrásokat |

```text
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}
```

---

## 14. Quiz 1–3 – Gyakorló feladatok (a 2. videó kvízei alapján)

### Quiz 1

Egy eszköz csak a kívánt végállapotot írja le, a lépéseket maga határozza meg. Procedural vs declarative?

<details><summary>Megoldás</summary>

**Declarative.**

</details>

### Quiz 2

Egy szerver frissítésekor a régit nem módosítjuk, hanem újat építünk és lecseréljük. Milyen infrastruktúra-modell?

<details><summary>Megoldás</summary>

**Immutable.**

</details>

### Quiz 3

Melyik eszköz elsősorban **provisioning** célú: Terraform vagy Ansible?

<details><summary>Megoldás</summary>

**Terraform.**

</details>

---

# Lezárás

## 15. Network Engineer szempont – Melyiket válasszam?

- Hálózati automatizáláshoz kezdd az **Ansible**-lel (agentless, YAML, rengeteg Cisco modul: `cisco.ios`, `cisco.nxos`).
- A konfigurációkat és playbookokat tárold **Gitben** (ahogy ezt a jegyzet-repót is) – így van verziókövetés, review és visszaállás.
- Felhős hálózat (VPC, security group, VPN) → **Terraform**.
- A CCNA után a **DevNet Associate / CCNA Automation** a következő lépés ebben az irányban.

---

## 16. Összefoglalás – CCNA vizsgafókusz

| Fogalom | Megjegyzendő |
|---|---|
| Configuration drift | Eltérés a szabványtól – sablonokkal, Gittel, automatizálással kezelhető |
| Ansible | Python, **agentless**, **push**, SSH, playbook (YAML), Jinja2 |
| Puppet | Ruby, agent-based, **pull**, **TCP 8140**, manifest |
| Chef | Ruby, agent-based, **pull**, **TCP 10002**, recipe, cookbook, run-list |
| IaC | Infrastruktúra kódként, verziókezelve |
| Provisioning vs management | Létrehozás (Terraform) vs konfiguráció kezelése (Ansible) |
| Mutable vs immutable | Helyben módosít vs újat épít és lecserél |
| Procedural vs declarative | Hogyan (lépések) vs mit (végállapot) |
| Terraform | HashiCorp, HCL, deklaratív, provisioning, init/plan/apply |

### Legfontosabb megjegyzendő ismeretek

- **Ansible = agentless + push + YAML playbook.**
- **Puppet/Chef = agent + pull + Ruby** (8140 / 10002).
- **Terraform = deklaratív provisioning** (HCL).

> **Kapcsolódó tananyag:** Day 59 – Network Automation · Day 60 – JSON, XML, YAML · Day 61 – REST APIs · Day 62 – SDN. 🎉 Ezzel a CCNA tananyag végére értél!

---

## Quiz – Ellenőrző kérdések

**1.** Melyik eszköz **agentless**?
- A) Puppet
- B) Chef
- C) Ansible
- D) Mindhárom

<details><summary>Megoldás</summary>

**C)**

</details>

**2.** Melyik fájltípus tartozik a **Puppet**-hez?
- A) Playbook
- B) Manifest
- C) Cookbook
- D) Recipe

<details><summary>Megoldás</summary>

**B)**

</details>

**3.** Melyik eszköz használ **push** modellt?
- A) Ansible
- B) Puppet
- C) Chef
- D) Egyik sem

<details><summary>Megoldás</summary>

**A)**

</details>

**4.** Melyik TCP porton kommunikál a Chef client a serverrel?
- A) 22
- B) 8140
- C) 10002
- D) 443

<details><summary>Megoldás</summary>

**C)**

</details>

**5.** Melyik állítás igaz a Terraformra?
- A) Procedurális, Ruby nyelvű konfigurációkezelő eszköz
- B) Deklaratív, HCL nyelvű provisioning eszköz
- C) Agent-based, pull modellű eszköz
- D) Csak Cisco eszközöket kezel

<details><summary>Megoldás</summary>

**B)**

</details>

[← Vissza a tartalomjegyzékhez](../../README.md)

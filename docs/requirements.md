# Categories, classes and operator requirements

> Source: [Reg. (EU) 2019/947](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019R0947) · [Reg. (EU) 2019/945](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019R0945) · [ENAC — Open category](https://www.enac.gov.it/sicurezza-aerea/droni/categoria-aperta-open-category/requisiti-generali-per-operare-nella).

## Three operational categories

| Category | Risk level | Typical use |
|---|---|---|
| **Open** | Low | Hobby, simple photography, flights within standard limits |
| **Specific** | Medium | Beyond Open limits (BVLOS, heavier aircraft, special environments) |
| **Certified** | High | Operations comparable to manned aviation (e.g. transport of people) |

Most private and light professional use sits in **Open**.

## Open subcategories

| Subcategory | Idea | Distance from uninvolved people |
|---|---|---|
| **A1** | Fly over people is limited / allowed only under strict conditions for the lightest classes | Closest allowed profile, with class-dependent limits |
| **A2** | Fly close to people | Reduced horizontal distances with a C2 aircraft and A2 pilot certificate |
| **A3** | Fly far from people | Keep a large safety distance from residential, commercial, industrial and recreational areas |

Exact metric distances and overflight rules depend on the **aircraft class** and the current ENAC / EASA tables — always read the product class and the official subcategory page together.

## Aircraft classes C0–C6 (product side)

Regulation (EU) 2019/945 defines **class identification labels**. In short:

| Class | Rough profile | Remote ID |
|---|---|---|
| **C0** | Very light, toy-like profile | Not required as for higher classes |
| **C1** | Light, limited energy / speed | Direct Remote ID |
| **C2** | Suitable for A2 operations | Direct Remote ID |
| **C3** | Larger Open aircraft, A3-oriented | Direct Remote ID |
| **C4** | No automatic modes / limited assistance | Not the same RID profile as C1–C3 |
| **C5 / C6** | Oriented to standard scenarios in Specific | Direct Remote ID |

A drone **without a class label** (legacy / privately built) can still be flown in Open only under the residual rules for unmarked aircraft (weight thresholds and stricter operational limits). See [hardware.md](hardware.md).

## Mapping aircraft → subcategory → pilot competence

| Aircraft | Typical Open subcategory | Pilot competence |
|---|---|---|
| C0 / under 250 g with limited features | A1 | Read the user manual; A1/A3 often still useful/required depending on mass and sensors |
| C1 | A1 | **A1/A3 certificate** |
| C2 | A2 (or A3) | **A2 certificate** for A2 operations; A1/A3 for A3 |
| C3 / C4 | A3 | **A1/A3 certificate** |
| Legacy under 500 g | A1 residual rules | **A1/A3** in practice for almost all non-toy use |
| Legacy under 25 kg | A3 residual rules | **A1/A3** |

This table is a **navigation aid**, not a substitute for the ENAC class/subcategory pages.

## Operator obligations (Open)

Regardless of who holds the stick:

- register on D-Flight when required and mark every aircraft with the operator code / QR;
- ensure the remote pilot is competent for the subcategory;
- ensure the operation stays inside Open limits (VLOS, height, areas, distances);
- carry adequate **third-party liability insurance**;
- respect privacy and geographical zones (see [flying.md](flying.md) and [map.md](map.md)).

## Specific category — short note

If the intended flight does **not** fit Open, do not invent a workaround. You need one of:

- an operational authorisation from ENAC, or
- a valid EU standard scenario (STS) declaration, or
- a Light UAS Operator Certificate (LUC) with the relevant privileges.

Italian **IT-STS01 / IT-STS02** ceased to be valid on **1 January 2026**. Plan on the current EU instruments only.

## Links

- [ENAC — Open category general requirements](https://www.enac.gov.it/sicurezza-aerea/droni/categoria-aperta-open-category/requisiti-generali-per-operare-nella)
- [ENAC — subcategories A1, A2, A3](https://www.enac.gov.it/sicurezza-aerea/droni/categoria-aperta-open-category/sottocategorie-a1-a2-a3)
- [ENAC — Specific category](https://www.enac.gov.it/sicurezza-aerea/droni/categoria-specifica-specific-category/)
- [EASA — Open category](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/open-category-low-risk-civil-drones)
- [EASA — class labels C0–C6 FAQ](https://www.easa.europa.eu/en/the-agency/faqs/drones-class-identification-label-c0-c6)

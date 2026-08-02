# Hardware, classes and Direct Remote ID

> Source: [Reg. (EU) 2019/945](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32019R0945) · [EASA — Remote identification](https://www.easa.europa.eu/en/document-library/general-publications/remote-identification-will-become-mandatory-drones-across) · ASD-STAN EN 4709-002 / ASTM F3411.

## Class marking on the product

Look for the **class identification label** (C0–C6) on the aircraft or packaging. That label, together with the manufacturer’s instructions, decides:

- which Open subcategory you may use;
- whether Direct Remote ID is built in;
- which operational limitations apply by design.

No label → treat the aircraft as **unmarked / legacy** and apply the residual Open rules (weight-based, more restrictive).

## Direct Remote ID — what it is

**Direct Remote ID** is a local broadcast from the aircraft (not a phone app alone) that lets nearby receivers read, in clear text:

- the operator registration number (or a session identifier, depending on the implementation);
- the aircraft position, altitude and velocity;
- the take-off position or the pilot/control station position;
- a timestamp and emergency status when applicable.

It is a **broadcast**, not a command-and-control link. Receiving it does not give control of the drone.

### When it is mandatory

Across the EU, Direct Remote ID is mandatory for the relevant classes and for Specific-category operations from **1 January 2024** (EASA communication and the amended product rules). In practice:

- **C1, C2, C3, C5, C6** — Remote ID by design (or equivalent means of compliance);
- **Specific category** — Remote ID required for the operation;
- **C0 / C4 / some legacy** — not the same obligation; absence of RID does **not** prove absence of a drone.

## Built-in vs add-on modules

| Option | When |
|---|---|
| **Factory Remote ID** | Preferred: already certified with the aircraft class |
| **Add-on Remote ID module** | For legacy aircraft that must enter a regime requiring RID, or as a retrofit where allowed |

Examples of commercial add-on ecosystems (non-endorsement, for orientation only): Aerobits, BlueMark, Dronetag and similar modules implementing ASTM F3411 / ASD-STAN EN 4709-002.

Before buying a retrofit, check:

1. the exact **means of compliance** claimed (EU Open / Specific);
2. installation constraints (power, GNSS view, mounting);
3. that the operator number is correctly configured and broadcast.

## Technical standards

| Standard | Role |
|---|---|
| **ASD-STAN EN 4709-002:2023** | European means of compliance for Direct Remote Identification |
| **ASTM F3411** | Remote ID and Tracking (message formats, Bluetooth / Wi-Fi transport) |

Open-source encode/decode and receiver stacks are collected under [OpenDroneID](https://github.com/opendroneid). See [detection.md](detection.md) for a passive reception architecture.

## What to check before buying a drone in Italy

1. **Class label** C0–C6 and the manufacturer’s Open subcategory statement.
2. Whether **Direct Remote ID** is integrated if you plan C1+ or Specific use.
3. Maximum take-off mass and whether a camera is present → drives **registration**.
4. Real sound level / geo-awareness features if advertised (class-dependent).
5. Spare parts and battery transport rules (IATA / carrier), separate from aviation law but operationally critical.

## Links

- [EASA — Remote identification becomes mandatory](https://www.easa.europa.eu/en/document-library/general-publications/remote-identification-will-become-mandatory-drones-across)
- [EASA — class labels C0–C6 FAQ](https://www.easa.europa.eu/en/the-agency/faqs/drones-class-identification-label-c0-c6)
- [OpenDroneID](https://github.com/opendroneid)
- [ENAC — Specific category / Remote ID notes](https://www.enac.gov.it/sicurezza-aerea/droni/categoria-specifica-specific-category/)

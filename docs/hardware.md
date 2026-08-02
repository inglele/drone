# Hardware: classi, marcature e Remote ID

> Fonte: [EASA — Drones with class identification label C0–C6](https://www.easa.europa.eu/en/the-agency/faqs/drones-class-identification-label-c0-c6) · [EASA — Placing a drone on the market](https://www.easa.europa.eu/en/document-library/general-publications/placing-drone-market-class-identification-label) · Reg. delegato (UE) 2019/945.

## Classi di identificazione (C0–C6)

Il Regolamento (UE) 2019/945 definisce i requisiti di prodotto e le marcature di classe. Il mezzo deve mostrare **sul corpo** l'etichetta di classe e avere la **Dichiarazione di Conformità UE**.

| Classe | Massa indicativa | Uso tipico | Remote ID integrato |
|---|---|---|---|
| **C0** | < 250 g | Open A1 | No (non richiesto) |
| **C1** | < 900 g | Open A1 | **Sì** |
| **C2** | < 4 kg | Open A2 | **Sì** |
| **C3** | < 25 kg | Open A3 | **Sì** |
| **C4** | < 25 kg | Open A3, no automazioni avanzate | No |
| **C5** | derivato per Specific (STS-01) | Specific | **Sì** |
| **C6** | derivato per Specific (STS-02) | Specific | **Sì** |

I droni con classe già in commercio sono elencati nella pagina EASA [Approved Drones for EU Operations](https://www.easa.europa.eu/en/domains/drones-air-mobility/drones-evtol-designs/approved-drones-eu-operations). Dello stesso modello possono esistere versioni con e senza marcatura: verificare prima dell'acquisto.

## Mezzi senza classe

- ammessi in Open solo se immessi sul mercato UE **prima del 31 dicembre 2023** (→ A1 se < 250 g, A3 se < 25 kg);
- **autocostruiti** per uso personale ammessi (non kit pronto all'uso).

## Direct Remote ID: cosa deve avere il mezzo

Dal **1 gennaio 2024** il sistema di identificazione remota diretta deve essere **attivo e aggiornato** per:

- tutti gli UAS in **categoria Specific** (inclusi gli scenari standard nazionali finché validi);
- i droni di **classe** che lo prevedono (**C1, C2, C3, C5, C6** lo integrano di serie).

Il sistema trasmette in broadcast locale, tipicamente:

- codice/numero di registrazione **operatore** (o identificativo del mezzo);
- **posizione**, **quota**, rotta e velocità del drone;
- posizione del **pilota remoto** o, se non disponibile, **punto di decollo**;
- stato di emergenza e marcatura temporale (secondo standard/implementazione).

Responsabilità operatore: caricare il proprio **codice operatore** (ricevuto su D-Flight) nel modulo Remote ID; se possiede più droni, lo stesso codice va su tutti.

## Moduli Remote ID aggiuntivi (add-on)

Per mezzi privi di Remote ID conforme esistono **moduli aggiuntivi** con Dichiarazione di Conformità UE. EASA pubblica un elenco (conformità dichiarata dal produttore, non verificata da EASA). Esempi presenti nell'elenco EASA:

- Aerobits **idME / idME+ / idME PRO**
- BlueMark **DroneBeacon** (db120/121/150…)
- Dronetag **BS / Beacon / Mini / Mini 4G**
- Dronavia **Fly ID**
- FLARM **Atom UAV / Aurora**
- TopView **Pollicino**, Zing **Z-RID LITE**, PrimeCor Tracker, AirPlate, ecc.

> L'elenco cambia: consultare la [pagina EASA aggiornata](https://www.easa.europa.eu/en/domains/drones-air-mobility/operating-drone/open-category-low-risk-civil-drones) prima di acquistare.

## Standard tecnici di riferimento

- **ASD-STAN EN 4709-002:2023** — Direct Remote Identification, means of compliance per il Reg. (UE) 2019/945 (classi C1/C2/C3; broadcast Bluetooth LE e Wi-Fi NAN).
- **ASTM F3411** — Remote ID and Tracking (broadcast e network), base tecnica condivisa.

Questi due standard definiscono i metodi radio (Bluetooth Legacy/LR, Wi-Fi NAN, Wi-Fi Beacon) che un ricevitore locale deve saper decodificare — vedi [detection.md](detection.md).

## Nota d'acquisto

Per uso ricreativo/perimetrale domestico, la scelta più semplice e conforme è un mezzo **con marcatura di classe C0 o C1**: C0 < 250 g minimizza gli obblighi, C1 aggiunge Remote ID integrato ma richiede attestato A1/A3 e registrazione.

## Link

- [EASA — Classi C0–C6 (FAQ)](https://www.easa.europa.eu/en/the-agency/faqs/drones-class-identification-label-c0-c6)
- [EASA — Vigilanza del mercato (ENAC)](https://www.enac.gov.it/sicurezza-aerea/droni/classi-di-uas/vigilanza-del-mercato-per-prodotti-uas)
- [EUR-Lex — Reg. delegato (UE) 2019/945](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=CELEX:32019R0945)

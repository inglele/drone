# Rilevamento locale di droni

> Fonte: [OpenDroneID](https://github.com/opendroneid) · ASD-STAN EN 4709-002 / ASTM F3411 · [MIMIT — controllo emissioni radio](https://www.mimit.gov.it/it/digitale/gestione-spettro-radio/controllo-emissioni-radioelettriche). Solo tecniche **passive e difensive**.

## Obiettivo realistico

Rilevare e notificare in locale, **senza trasmettere né interferire**:

1. messaggi **Direct Remote ID** validi (Bluetooth LE, Wi-Fi Beacon, Wi-Fi NAN);
2. opzionalmente, segnali Wi-Fi compatibili con alcuni droni consumer, sempre come indizio a **bassa confidenza**;
3. correlazione con altri sensori (es. una telecamera) solo come **conferma**, non identificazione automatica certa.

## Perché Remote ID è la sorgente primaria

- È uno **standard**: i droni C1/C2/C3/C5/C6 e tutti quelli in Specific lo trasmettono in chiaro in broadcast locale.
- Esistono **ricevitori open-source** già pronti (Bluetooth + Wi-Fi).
- Contiene già posizione, quota e identificativo → dati utili e strutturati.

**Limite decisivo:** l'assenza di Remote ID **non** prova l'assenza di un drone. C0, C4, alcuni legacy/autocostruiti, mezzi non conformi o con apparato guasto possono non trasmetterlo. Inoltre il Remote ID è un **broadcast informativo**, non la rete di comando e controllo.

## Architettura di riferimento (stable first)

```text
Direct Remote ID (BLE / Wi-Fi Beacon / Wi-Fi NAN)
                 ↓ ricezione passiva
ricevitore locale dedicato (vicino a finestra / esterno coperto)
                 ↓ eventi normalizzati, rete IoT
            MQTT locale
                 ↓
Home Assistant (o altra domotica): sensori, mappa "Droni", storico breve, notifica
```

### Fase 0 — prova senza infrastruttura

Usare per qualche giorno un **telefono Android compatibile** con l'app open-source [OpenDroneID Receiver](https://github.com/opendroneid/receiver-android): supporta Bluetooth, Wi-Fi NAN e Wi-Fi Beacon secondo ASTM F3411 e ASD-STAN EN 4709-002. Serve a misurare copertura e traffico reale **prima** di comprare hardware.

- La compatibilità dipende molto da telefono/driver (Samsung Galaxy S10 e Huawei Mate 20 Pro tra i più affidabili nei test del progetto per Bluetooth Long Range).
- Su Android 8+ lo scan Wi-Fi Beacon è **throttled**: per test intensivi serve Developer Mode + disattivazione throttling.
- L'app stessa avverte: verificare **visivamente** che il segnale corrisponda a un drone reale.

### Fase 1 — ricevitore permanente

Nodo dedicato a basso consumo:

- mini-PC / Raspberry Pi o Android dedicato;
- **Bluetooth 5** con supporto agli advertising usati (Legacy + Long Range/Extended);
- adattatore **Wi-Fi separato** compatibile con monitor mode se si vogliono i metodi Wi-Fi;
- decoder basato su [OpenDroneID Core C](https://github.com/opendroneid/opendroneid-core-c) (encode/decode messaggi ODID) o ricevitore compatibile;
- opzione scanner Wi-Fi NAN/Beacon + BT: [unix_rid_capture](https://github.com/sxjack/unix_rid_capture);
- bridge locale → **MQTT**, nessun cloud.

### Entità proposte (esempio Home Assistant)

- `binary_sensor.drone_remote_id_detected`
- `sensor.drone_remote_id_count`
- `sensor.drone_nearest_distance`
- `sensor.drone_last_seen`
- evento `drone_remote_id` con coordinate, quota, velocità, tipo ID, RSSI
- mappa dedicata **"Droni"**, separata da eventuali radar ADS-B degli aeromobili

**Regola di allerta:** notificare solo un messaggio RID **decodificato e recente** entro una geofence locale. Deduplicare per identificativo temporaneo, applicare cooldown. Tutto ciò che è solo radio/RSSI resta "da verificare".

## Scansione delle reti di comando Wi-Fi

Si possono osservare **passivamente** beacon e frame di gestione Wi-Fi, senza associarsi. È però **sorgente secondaria**:

- alcuni droni economici creano un normale access point Wi-Fi riconoscibile (SSID/OUI);
- SSID, MAC/OUI e pattern radio sono **euristiche facilmente modificabili**;
- molti droni moderni usano link **proprietari** (OFDM/frequency hopping) che non appaiono come normale Wi-Fi;
- un **SDR / analizzatore di spettro** mostra energia radio (2.4/5.8 GHz) ma **da solo non prova** che sia un drone;
- la distanza da **RSSI** è molto approssimativa, non dà posizione affidabile.

### Livelli di confidenza (obbligatori)

| Livello | Condizione |
|---|---|
| **Alta** | Remote ID valido + posizione coerente e recente |
| **Media** | Più indicatori indipendenti (radio + conferma ottica) |
| **Bassa** | Solo SSID/OUI, picco RF o classificazione video |

## Privacy e conservazione

- elaborazione **locale**, nessun upload cloud di default;
- conservare solo i campi necessari e per poco (proposta: eventi dettagliati 24 h, aggregati 30 gg);
- **non** risalire all'identità dell'operatore, **non** pubblicare codice operatore o posizione del pilota;
- accesso limitato a dashboard e log;
- per conferma video: mascherare strada e proprietà dei vicini, clip solo per evento concreto;
- documentare scopo, retention e cancellazione prima di attivare registrazioni sistematiche.

## Cosa NON fare (vincolo assoluto)

- **Niente jammer, GPS spoofing, deauth, injection o interferenze**: mettono in pericolo il volo e disturbano servizi radio. Il controllo/rimozione delle interferenze spetta al **MIMIT/CNCER** e alle autorità; le iniziative private sono illecite.
- Niente tentativi di **takeover** o atterraggio forzato del drone.
- Niente **intercettazione** del payload o delle immagini trasmesse.
- Niente denuncia automatica basata sul solo RSSI/SSID/mancato Remote ID.

In caso di pericolo o condotta intrusiva ripetuta: conservare solo evidenze lecite e proporzionate (ora, direzione, video dalla propria proprietà, dati RID ricevuti), **non** agire sul collegamento radio, rivolgersi alle **forze dell'ordine**. Solo le autorità collegano il codice operatore all'identità registrata.

## Piano consigliato

1. validare la ricezione **Direct Remote ID** con uno smartphone Android;
2. misurare copertura e falsi negativi nella posizione reale;
3. solo se utile, realizzare il **ricevitore locale dedicato** con MQTT;
4. aggiungere Wi-Fi generico / SDR / visione come sensori ausiliari, **mai** come prova autonoma.

## Link

- [OpenDroneID — organizzazione](https://github.com/opendroneid)
- [OpenDroneID Receiver Android](https://github.com/opendroneid/receiver-android)
- [OpenDroneID Core C](https://github.com/opendroneid/opendroneid-core-c)
- [MIMIT — CNCER controllo emissioni](https://www.mimit.gov.it/it/digitale/gestione-spettro-radio/controllo-emissioni-radioelettriche)

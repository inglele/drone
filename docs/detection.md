# Local drone detection

> Source: [OpenDroneID](https://github.com/opendroneid) · ASD-STAN EN 4709-002 / ASTM F3411 · [MIMIT — radio emission control](https://www.mimit.gov.it/it/digitale/gestione-spettro-radio/controllo-emissioni-radioelettriche). **Passive and defensive techniques only.**

## Realistic goal

Detect and notify locally, **without transmitting or interfering**:

1. valid **Direct Remote ID** messages (Bluetooth LE, Wi-Fi Beacon, Wi-Fi NAN);
2. optionally, Wi-Fi signals compatible with some consumer drones, always as a **low-confidence** hint;
3. correlation with other sensors (e.g. a camera) only as **confirmation**, never as automatic certain identification.

## Why Remote ID is the primary source

- It is a **standard**: C1/C2/C3/C5/C6 drones and Specific-category aircraft broadcast it in the clear locally.
- Ready **open-source receivers** already exist (Bluetooth + Wi-Fi).
- It already carries position, altitude and an identifier → structured, useful data.

**Decisive limit:** absence of Remote ID does **not** prove absence of a drone. C0, C4, some legacy/home-built aircraft, non-compliant aircraft or a failed RID unit may not broadcast. Remote ID is also an **informational broadcast**, not the command-and-control link.

## Reference architecture (stable first)

```text
Direct Remote ID (BLE / Wi-Fi Beacon / Wi-Fi NAN)
                 ↓ passive reception
dedicated local receiver (near a window / covered outdoor spot)
                 ↓ normalised events, IoT network
            local MQTT
                 ↓
home automation (e.g. Home Assistant): sensors, "Drones" map, short history, notification
```

### Step 1 — phone app first (no hardware)

Start here. Do **not** buy a fixed receiver until a phone proves that Remote ID is useful at your location.

1. Install **OpenDroneID Receiver** on a compatible **Android** phone:
   - Google Play (OpenStreetMap build): [OpenDroneID OSM](https://play.google.com/store/apps/details?id=org.opendroneid.android_osm)
   - Source / docs: [opendroneid/receiver-android](https://github.com/opendroneid/receiver-android)
2. Allow Bluetooth and location permissions (needed for scanning/map).
3. Leave it scanning outdoors or at a window for real sessions, not only a 30-second indoor check.
4. Note what you get: drone on map, pilot/take-off point if present, RSSI/range feel, misses.

The app listens for Direct Remote ID over **Bluetooth LE / Bluetooth Long Range**, **Wi-Fi NAN** and **Wi-Fi Beacon** (ASTM F3411 / ASD-STAN EN 4709-002).

Practical limits:

- **Android only** for this reference app; iPhone is not a good Phase-0 receiver today.
- Compatibility depends heavily on phone/drivers (Samsung Galaxy S10 and Huawei Mate 20 Pro are among the more reliable devices in the project’s Bluetooth Long Range tests).
- On Android 8+ Wi-Fi Beacon scanning is **throttled**: intensive tests need Developer Mode + Wi-Fi scan throttling disabled.
- The app itself warns you: **visually verify** that the signal matches a real drone.
- No Remote ID on screen still does **not** prove the sky is empty.

### Phase 1 — permanent receiver

Low-power dedicated node:

- mini-PC / Raspberry Pi or a dedicated Android device;
- **Bluetooth 5** with support for the relevant advertising modes (Legacy + Long Range/Extended);
- a **separate Wi-Fi adapter** with monitor mode if you want the Wi-Fi methods;
- decoder based on [OpenDroneID Core C](https://github.com/opendroneid/opendroneid-core-c) or a compatible receiver;
- optional Wi-Fi NAN/Beacon + BT scanner: [unix_rid_capture](https://github.com/sxjack/unix_rid_capture);
- local bridge → **MQTT**, no cloud.

### Example entities (Home Assistant)

- `binary_sensor.drone_remote_id_detected`
- `sensor.drone_remote_id_count`
- `sensor.drone_nearest_distance`
- `sensor.drone_last_seen`
- `drone_remote_id` event with coordinates, altitude, speed, ID type, RSSI
- a dedicated **"Drones"** map, separate from any manned-aircraft ADS-B radar

**Alerting rule:** notify only on a **decoded, recent** RID message inside a local geofence. Deduplicate by temporary identifier and apply a cooldown. Anything that is only radio/RSSI stays "to be verified".

## Scanning command-and-control Wi-Fi

You may **passively** observe Wi-Fi beacons and management frames without associating. This remains a **secondary** source:

- some cheap drones create a normal Wi-Fi access point (SSID/OUI);
- SSID, MAC/OUI and radio patterns are **heuristics that are easy to change**;
- many modern drones use **proprietary** links (OFDM / frequency hopping) that never appear as normal Wi-Fi;
- an **SDR / spectrum analyser** shows RF energy (2.4/5.8 GHz) but **alone does not prove** a drone;
- distance from **RSSI** is very approximate and does not give a reliable position.

### Confidence levels (mandatory)

| Level | Condition |
|---|---|
| **High** | Valid Remote ID + coherent, recent position |
| **Medium** | Several independent indicators (radio + optical confirmation) |
| **Low** | SSID/OUI only, RF peak or video classification alone |

## Privacy and retention

- **local** processing, no cloud upload by default;
- keep only necessary fields and only briefly (proposal: detailed events 24 h, aggregates 30 days);
- do **not** try to identify the operator, do **not** publish operator codes or pilot position;
- restrict access to dashboards and logs;
- for video confirmation: mask the street and neighbours’ property; keep clips only for a concrete event;
- document purpose, retention and deletion **before** enabling systematic recordings.

## What NOT to do (hard limit)

- **No jammers, GPS spoofing, deauth, injection or interference**: they endanger flight and disturb radio services. Control and removal of interference belong to **MIMIT/CNCER** and the authorities; private initiatives are unlawful.
- No attempts to **take over** or force-land the drone.
- No **interception** of the payload or of images being transmitted.
- No automatic report based only on RSSI/SSID/missing Remote ID.

If there is danger or repeated intrusive behaviour: keep only lawful, proportionate evidence (time, direction, video from your own property, RID data received), **do not** act on the radio link, contact **law enforcement**. Only the authorities can bind an operator code to a registered identity.

## Recommended plan

1. **Step 1 — phone app:** install [OpenDroneID OSM](https://play.google.com/store/apps/details?id=org.opendroneid.android_osm) and validate Direct Remote ID reception;
2. measure coverage and false negatives at the real location for a few days;
3. only if useful, build a **dedicated local receiver** with MQTT;
4. add generic Wi-Fi / SDR / vision as auxiliary sensors, **never** as stand-alone proof.

## Links

- [OpenDroneID Receiver on Google Play (OSM)](https://play.google.com/store/apps/details?id=org.opendroneid.android_osm)
- [OpenDroneID Receiver Android source](https://github.com/opendroneid/receiver-android)
- [OpenDroneID organisation](https://github.com/opendroneid)
- [OpenDroneID Core C](https://github.com/opendroneid/opendroneid-core-c)
- [MIMIT — CNCER emission control](https://www.mimit.gov.it/it/digitale/gestione-spettro-radio/controllo-emissioni-radioelettriche)

# Changelog

## 0.2.0

- **Keine `configuration.yaml` mehr noetig:** Neues `homeassistant_api: true` pusht `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) alle 30 Sekunden automatisch direkt in Home Assistant.
- Grafische Add-on-Konfiguration (100 % Tablet-/iPad-tauglich) fuer Schaltmodus (`daily_hours` / `below_limit`), Stunden pro Tag, Mindest-Zeitfenster (`0`/`30`/`60`/`120`/`180`/`240` Min), Preislimit und mehrere Shelly-Schalter (`switch.*`).
- Taktschutz je einzelnem Shelly-Schalter (resistent gegen WLAN-Reconnects), Fail-Safe `unavailable` bei fehlenden/abgelaufenen Preisen oder Add-on-Stopp sowie kompakter Heartbeat ohne Recorder-Aufblaehung.
- Web-UI erweitert um Multi-Shelly-Eingabe, waehlbaren Offline-Fallback (`AUS` / `EIN`) und Heartbeat-Ueberwachung.

## 0.1.0

- Initiales Home Assistant Add-on Release fuer `aarch64`, `armv7` und `amd64`.
- Lokaler DE-LU EPEX Day-Ahead-Preisserver (15-Min-Takt) mit 7-Tage-Prognose, Ladeplaner und WP/Home-Assistant-Signal-API (`GET /api/web/signal`).
- Persistenter Offline-Cache unter `/data/prices-cache.json` (bis zu 48 h Puffer) und Home Assistant Ingress inkl. Nabu Casa.

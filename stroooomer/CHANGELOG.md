# Changelog

## 0.3.0

- **Home Assistant Switch-Picklist direkt im UI:** Im Tab **WP / Home Assistant** listet `stroooomer` alle vorhandenen `switch.*`-Schalter aus Home Assistant mit Friendly Name, aktuellem Live-Status (`EIN` / `AUS` / `Offline`) und Suchfilter auf (ausgewaehlte und Shelly-/Waermepumpen-Schalter stehen ganz oben). Kein Abtippen von Entity-IDs mehr noetig.
- **Letzte Werte serverseitig merken & live aktivieren:** Aenderungen an Schaltmodus, Stunden, Mindest-Zeitfenster, Preislimit, ausgewaehlten Schaltern und Offline-Fallback lassen sich direkt im UI per **Fuer Home Assistant aktivieren & speichern** dauerhaft in `/data/ha-ui-prefs.json` speichern und werden sofort ohne Add-on-Neustart an Home Assistant gepusht (automatisch synchron auf Tablet, Smartphone und Desktop).
- **Ladeplaner-Einstellungen merken:** Energiemenge, Ladeleistung, Mindest-Zeitfenster, Frist-Preset, Preislimit und Strategie im Ladeplaner werden im Add-on ebenfalls persistent gespeichert.
- **Sicherheit:** Die Picklist- und Speicher-Endpunkte akzeptieren ausschliesslich Home Assistant Supervisor Ingress (`172.30.32.2` + `X-Ingress-Path`) sowie gepruefte Write-Header.

## 0.2.0

- **Keine `configuration.yaml` mehr noetig:** Neues `homeassistant_api: true` pusht `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) alle 30 Sekunden automatisch direkt in Home Assistant.
- Grafische Add-on-Konfiguration (100 % Tablet-/iPad-tauglich) fuer Schaltmodus (`daily_hours` / `below_limit`), Stunden pro Tag, Mindest-Zeitfenster (`0`/`30`/`60`/`120`/`180`/`240` Min), Preislimit und mehrere Shelly-Schalter (`switch.*`).
- Taktschutz je einzelnem Shelly-Schalter (resistent gegen WLAN-Reconnects), Fail-Safe `unavailable` bei fehlenden/abgelaufenen Preisen oder Add-on-Stopp sowie kompakter Heartbeat ohne Recorder-Aufblaehung.
- Web-UI erweitert um Multi-Shelly-Eingabe, waehlbaren Offline-Fallback (`AUS` / `EIN`) und Heartbeat-Ueberwachung.

## 0.1.0

- Initiales Home Assistant Add-on Release fuer `aarch64`, `armv7` und `amd64`.
- Lokaler DE-LU EPEX Day-Ahead-Preisserver (15-Min-Takt) mit 7-Tage-Prognose, Ladeplaner und WP/Home-Assistant-Signal-API (`GET /api/web/signal`).
- Persistenter Offline-Cache unter `/data/prices-cache.json` (bis zu 48 h Puffer) und Home Assistant Ingress inkl. Nabu Casa.

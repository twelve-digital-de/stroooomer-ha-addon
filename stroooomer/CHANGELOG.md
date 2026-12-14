# Changelog

## 0.4.2

- Fix below_limit block optimizer bug where a continuous overnight cheap window could be split by a 15-minute OFF gap around midnight to pull expensive evening/morning boundary slots into exact min-length blocks. All below_limit blocks now strictly start and end on slots below the configured limit while still bridging interior spikes.
- Show an inline timestamp and value pill directly on the clicked/tapped crosshair inside all 6 Cockpit timeline charts (including full planned block window on the WP Plan chart) and in the 7-day forecast chart.
- Keep the Cockpit synchronized cursor bar sticky while scrolling on tablets/iPads and preserve the tapped timestamp across 60s background refreshes.

## 0.4.1

- Fix right-edge overflow of watt values in the Cockpit "Live-Leistung" panel across desktop and tablet widths (balanced 50/50 split, flexible LED bar grid, and card overflow clipping).
- Show concise "WP links" / "WP rechts" labels in Live-Leistung (with full sensor name on hover) and widen the desktop Cockpit shell slightly for crisper charts.

## 0.4.0

- **Neuer Tab „Cockpit“ (72-h-EMS-Visualisierung im Dark-Grafana/EOS-Stil):** 7 synchronisierte SVG-Panels (-12 h Ist bis +60 h Prognose) mit gemeinsamem Crosshair, oranger Jetzt-Linie und violetter Day-Ahead-Grenze:
  1. **Entscheidungen & Waermepumpen** (Gantt-Swimlanes fuer WP Ist, WP Plan, Akku-Entladen, HA-AI-Entscheidungen und Go-Shadow-AC).
  2. **Verbraucher · Letzte 5 Tage** (gestapeltes kWh-Balkendiagramm mit Mitternachts-Split & 5-Tage-Mittel) + **Live-Leistung** (12-Segment-LED-Watt-Meter).
  3. **Strompreis · 72 h** (Brutto-Endpreis oder Boerse netto, Farbflaeche aus Day-Ahead + 7-Tage-Prognose, Einspeiseverguetung & WP-Limit).
  4. **Last & PV-Prognose · 72 h** (echte Hauslast/PV-History + mehrtaegige Solcast-PV-Prognose + geplante WP-Last).
  5. **Batterie SoC & Leistung · 72 h** (echter SoC/Leistung + rein lesende Go-Shadow-SoC-Prognose inkl. PV-Ueberschuss & Verschleissfilter).
  6. **Temperatur · 72 h** (lokale HA-Temperatursensoren + 72-h-Open-Meteo-Prognose, HA-Standort nur per Opt-in).
  7. **Waermepumpen: Ist & Plan · 72 h** (echte 15-Min-WP-Leistungsbalken vs. geplante `stroooomer`-Bloecke).
- **Brutto-Endpreis-Umrechnung & Auto-Discovery:** Erkennt lokale Home-Assistant-Sensoren (dynamische Preissensoren mit `grid_costs`/`vat_rate`, Batteriespeicher, PV, Solcast `detailedForecast`, Shelly-Verbraucher, Temperaturen) automatisch ueber Supervisor Ingress - komplett ohne zusaetzliche Konfiguration.

## 0.3.1

- **Frei editierbares Mindest-Zeitfenster (0 bis 24 Stunden):** Im Tab **WP / Home Assistant** und im **Ladeplaner** laesst sich das Mindest-Zeitfenster jetzt frei in 0,25-h-Schritten eingeben (inkl. Schnell-Chips wie `2 h`, `4 h`, `6 h`, `7 h`, `8 h`), statt auf 4 Stunden begrenzt zu sein. Auch das Add-on-Konfigurationsschema akzeptiert beliebige Minutenzahlen (`0` bis `1440`).
- **Klarere Schaltmodus-Wahl:** Zwei direkte Modus-Buttons (**Guenstige Fenster (< Limit)** ohne feste Betriebsdauer vs. **Feste Laufzeit / Tag**) machen sofort sichtbar, wann das Feld „Laufzeit pro Tag“ gar nicht noetig ist.
- **Saubere Automations-Anzeige in Home Assistant:** Das generierte Automation-YAML prueft jetzt ueber Top-Level-`conditions:`, ob wirklich ein Shelly geschaltet werden muss - der periodische 5-Minuten-Heartbeat-Check markiert die Automation dadurch nicht mehr faelschlich als „Ausgefuehrt“.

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

# stroooomer Home Assistant Add-on (v0.2.0)

`stroooomer` laeuft komplett lokal auf deinem Home Assistant Host (Raspberry Pi, HA Green/Yellow, NUC oder Proxmox) und funktioniert **ohne `configuration.yaml` und ohne SSH** komplett vom Tablet oder Browser aus:

- **Automatische Sensoren in Home Assistant:** Das Add-on legt `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) automatisch alle 30 Sekunden direkt in Home Assistant an.
- **Live-Charts in der Seitenleiste (Ingress & Nabu Casa):** Marktpreise (15-Min-Takt), 7-Tage-Prognose mit Monte-Carlo-Pfaden, Ladeplaner und WP/Home-Assistant-Tab direkt in der Seitenleiste ohne Portfreigaben.
- **Offline-Puffer (`/data/prices-cache.json`):** Preise werden alle 10 Minuten lokal aktualisiert und bis zu 48 Stunden persistent zwischengespeichert. Fehlen gueltige Preise fuer die aktuelle Viertelstunde oder wird das Add-on gestoppt, setzt es `binary_sensor.stroooomer_wp_freigabe` sofort auf `unavailable`.

## Einrichtung in 3 Schritten (100 % ueber das Home Assistant UI / Tablet)

1. Unter **Einstellungen -> Add-ons -> stroooomer -> Konfiguration** deine Regel einstellen:
   - **Schaltmodus:** `daily_hours` (guenstigste X Stunden pro Tag) oder `below_limit` (immer an unter Preislimit).
   - **Laufzeit pro Tag / Preislimit / Mindest-Zeitfenster** (z. B. `120` Min fuer Waermepumpen).
   - **Shelly Switch-Entity-IDs:** Ein oder mehrere Schalter im Format `switch.name` (z. B. `switch.keller_shelly_warmepumpe_links`, `switch.ecoflowplugsg3_e4b063d7f344`) fuer den Taktschutz.
   - **Speichern** und das Add-on **Starten** (sowie **In Seitenleiste anzeigen** aktivieren).
2. In der Seitenleiste **stroooomer -> WP / Home Assistant** oeffnen: deine konfigurierten Regeln und Shelly-IDs sind bereits vorausgefuellt. Bei Bedarf den **Offline-Fallback** waehlen (`AUS` fuer SG-Ready Boost / Normalbetrieb oder `EIN` fuer direkte Stromversorgung).
3. Auf **Automation-YAML kopieren** tippen und unter **Einstellungen -> Automatisierungen -> Neue Automatisierung -> 3 Punkte -> Als YAML bearbeiten** einfuegen und speichern.

## Upgrade von v0.1.0 auf v0.2.0

Falls du in `v0.1.0` bereits einen manuellen `rest:`-Block fuer `binary_sensor.stroooomer_wp_freigabe` in `configuration.yaml` eingetragen hast, entferne diesen `rest:`-Block (und ersetze die v0.1-Automation durch die v0.2-Automation), bevor du den Direkt-Push (`push_to_ha: true`) nutzt. Wenn du bewusst weiter per `rest:` pollen moechtest, setze in der Add-on-Konfiguration `push_to_ha: false` und waehle im Web-UI **Add-on (REST)**.

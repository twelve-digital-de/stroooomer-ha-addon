# stroooomer Home Assistant Add-on (v0.4.0)

`stroooomer` laeuft komplett lokal auf deinem Home Assistant Host (Raspberry Pi, HA Green/Yellow, NUC oder Proxmox) und funktioniert **ohne `configuration.yaml` und ohne SSH** komplett vom Tablet oder Browser aus:

- **Automatische Sensoren in Home Assistant:** Das Add-on legt `binary_sensor.stroooomer_wp_freigabe`, `sensor.stroooomer_wp_status` und `sensor.stroooomer_boersenpreis` (ct/kWh) automatisch alle 30 Sekunden direkt in Home Assistant an.
- **Home Assistant Switch-Picklist & Live-Speichern (neu in v0.3.0):** Im Tab **WP / Home Assistant** kannst du deine `switch.*`-Schalter (z. B. Shelly Plugs) direkt aus einer durchsuchbaren Picklist ankreuzen und deine Regel per Knopfdruck sofort live aktivieren und dauerhaft in `/data/ha-ui-prefs.json` speichern (kein Add-on-Neustart, synchron auf Tablet, Handy und Desktop). Auch die letzten Ladeplaner-Werte werden dort gemerkt.
- **Live-Charts & 72-h-EMS-Cockpit in der Seitenleiste (Ingress & Nabu Casa):** Marktpreise (15-Min-Takt), neues **7-Panel-Cockpit** (Entscheidungen, 5-Tage-kWh & Live-LED-Watt-Meter, Brutto-/Netto-Strompreis, Last & Solcast-PV-Prognose, Batterie-SoC & Shadow-Vorschau, Temperaturen, WP Ist vs. Plan), 7-Tage-Prognose mit Monte-Carlo-Pfaden, Ladeplaner und WP/Home-Assistant-Tab direkt in der Seitenleiste ohne Portfreigaben.
- **Offline-Puffer (`/data/prices-cache.json`):** Preise werden alle 10 Minuten lokal aktualisiert und bis zu 48 Stunden persistent zwischengespeichert. Fehlen gueltige Preise fuer die aktuelle Viertelstunde oder wird das Add-on gestoppt, setzt es `binary_sensor.stroooomer_wp_freigabe` sofort auf `unavailable`.

## Einrichtung in 3 Schritten (100 % ueber das Home Assistant UI / Tablet)

1. Das Add-on **Starten** und **In Seitenleiste anzeigen** aktivieren (Standard-Konfiguration unter **Einstellungen -> Add-ons -> stroooomer -> Konfiguration** ist sofort startklar).
2. In der Seitenleiste **stroooomer -> WP / Home Assistant** oeffnen:
   - **Schaltmodus** (**Guenstige Fenster (< Limit)** ohne feste Betriebsdauer oder **Feste Laufzeit / Tag**), **Preislimit** und **Mindest-Zeitfenster** (frei editierbar von 0 bis 24 Stunden, z. B. `2 h`, `4 h` oder `7 h`) waehlen.
   - Deine Shelly-Schalter direkt in der **Picklist** ankreuzen (z. B. `switch.wp_shelly_links`, `switch.wp_shelly_rechts`) und bei Bedarf den **Offline-Fallback** waehlen (`AUS` fuer SG-Ready Boost / Normalbetrieb oder `EIN` fuer direkte Stromversorgung).
   - Auf **Fuer Home Assistant aktivieren & speichern** tippen: die Regel wird dauerhaft gespeichert und sofort an Home Assistant gepusht.
3. Auf **Automation-YAML kopieren** tippen und unter **Einstellungen -> Automatisierungen -> Neue Automatisierung -> 3 Punkte -> Als YAML bearbeiten** einfuegen und speichern. (Wenn du spaeter in der Picklist andere Schalter oder den Offline-Fallback aenderst, das aktualisierte Automation-YAML einmal neu einfuegen; reine Regel-Aenderungen an Modus, Stunden, Blocklaenge oder Limit wirken sofort ohne Aenderung an der Automation.)

## Hinweis zur Add-on-Konfiguration vs. UI-Speichern

- Solange du deine Regel direkt im `stroooomer`-UI speicherst, bleibt sie geraeteuebergreifend aktiv (auch ueber Neustarts hinweg).
- Aenderst du spaeter bewusst etwas unter **Einstellungen -> Add-ons -> stroooomer -> Konfiguration**, uebernimmt das Add-on diese neue Add-on-Konfiguration automatisch als Vorrang.

## Upgrade von v0.1.0 auf v0.2.0 / v0.3.0

Falls du in `v0.1.0` bereits einen manuellen `rest:`-Block fuer `binary_sensor.stroooomer_wp_freigabe` in `configuration.yaml` eingetragen hast, entferne diesen `rest:`-Block (und ersetze die v0.1-Automation durch die aktuelle Automation), bevor du den Direkt-Push (`push_to_ha: true`) nutzt. Wenn du bewusst weiter per `rest:` pollen moechtest, setze in der Add-on-Konfiguration `push_to_ha: false` und waehle im Web-UI **Add-on (REST)**.
